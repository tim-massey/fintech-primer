# 01 — Distributed Systems & Databases

> `topics.md` flags this explicitly: *"deep understanding of horizontal scaling and multi-region
> consistency… zero-downtime database migrations… distributed transaction ledgers on databases
> like CockroachDB."* This file gets you fluent, not certified. You've run distributed systems —
> the job here is **precise vocabulary + ledger-correctness instincts.**

---

## 1. The mental model interviewers test

They want to hear that you reason about **consistency, availability, and latency as trade-offs**,
not absolutes — and that for a **broker/ledger** you bias hard toward **correctness**.

- **CAP**, in plain terms: under a network **partition** you choose **consistency** or
  **availability**. A trading ledger picks **consistency** — you'd rather reject a write than
  double-spend cash. Say that explicitly.
- **PACELC** (the grown-up version): *even when there's no partition*, you trade **latency vs
  consistency**. This is the more honest frame for a global app: synchronous cross-region
  consensus is correct but slow; you place data deliberately to avoid paying that latency on
  every request.
- **Consistency is a spectrum:** strong / linearizable → bounded-staleness → read-your-writes →
  eventual. Different data wants different points: **cash & positions = strong**; **market data &
  feeds = eventual is fine**; **user profile = read-your-writes.**

> Senior line: *"I don't ask 'is the system consistent?' — I ask 'which invariants must never be
> violated, and what's the cheapest placement and consistency level that protects them?' For a
> broker the non-negotiable invariant is the cash/position ledger; almost everything else can be
> eventual."*

## 2. CockroachDB (and the class of "distributed SQL" it represents)

`topics.md` name-drops CockroachDB, so be able to speak to it specifically — and to the
*category* (Spanner, CockroachDB, YugabyteDB, TiDB), because FinCom may use a different one.

**Why a broker likes this class of DB:**
- **Distributed SQL with serializable isolation by default** — strong consistency *and*
  horizontal scale, so you get ledger correctness without hand-rolling consensus.
- **Survives node/zone/region failure** — data is range-partitioned and **Raft-replicated**
  (typically 3 replicas); loss of a node or AZ doesn't lose data or (usually) availability.
- **Multi-region controls:** you pin data with **table localities** — `REGIONAL BY ROW`
  (row lives near its owner — e.g. an AU customer's data in ap-southeast), `REGIONAL BY TABLE`,
  or `GLOBAL` (read-everywhere, write-rarely — good for reference data like the instrument list).

**The thing you must understand about it:**
- Strong consistency across regions has a **latency cost** — a write that needs cross-region
  consensus pays a round-trip. So you **co-locate** a customer's ledger with the customer
  (`REGIONAL BY ROW`) so the common path stays single-region and fast, and reserve cross-region
  consensus for the rare cases.
- **Contention/hotspots:** monotonic keys (sequential IDs, "append to the end") create a single
  hot range. Mitigate with **hash-sharded indexes** or non-sequential keys. A ledger that
  appends every transaction is exactly this risk — name it.

**Honest framing if they push:** *"I've run Postgres and managed datastores at scale rather than
CockroachDB in anger. What I bring is the reasoning — when distributed SQL earns its keep versus
a partitioned Postgres with an outbox, and where the latency and contention traps are. I'd want
to learn your actual datastore-for-ledger choice early."* (This is both honest and senior.)

## 3. Horizontal scaling — the levers

- **Stateless services scale out trivially**; the hard part is **state**. Push state to the
  datastore and keep services replaceable.
- **Partitioning / sharding:** by **customer / account** is the natural shard key for a broker —
  a customer's trades, cash, positions co-locate, and most transactions are single-customer.
- **Read scaling:** replicas + caching for market data, instrument metadata, prices. Keep the
  **write path for cash/positions narrow and authoritative.**
- **Avoid distributed transactions where you can** — design so the money-critical write is a
  **single-shard, single-row-family transaction** (all of a customer's affected rows in one
  region). Cross-shard 2PC is where latency and failure modes explode.

## 4. Zero-downtime database migrations (a likely deep-dive)

This is a favourite because it separates people who've *done* it from people who've read about
it. Have the **expand/contract (parallel change)** pattern cold:

1. **Expand** — add the new column/table/index **additively**. Nothing reads it yet. Backfill
   in **batches** (don't lock the table; throttle to protect prod).
2. **Dual-write** — application writes **both** old and new shapes. Reads still come from old.
3. **Backfill + verify** — migrate historical rows; **reconcile** old vs new until they match.
4. **Switch reads** — flip reads to the new shape behind a **feature flag**, ramped gradually,
   with the ability to roll back instantly.
5. **Contract** — once new is proven, stop writing old and drop it.

**Rules to state out loud:**
- Migrations and the code that depends on them **deploy separately** — schema change ships
  *before* the code that needs it; cleanup ships *after*. Every intermediate state must be valid.
- **Backwards-compatible always** — old and new app versions run simultaneously during rollout.
- Beware **locking DDL** (adding a NOT NULL with a default on a huge table, building indexes
  non-concurrently). Use **online/concurrent** index builds; in Postgres-land, `CREATE INDEX
  CONCURRENTLY`.
- **Big-volume tooling:** gh-ost / pt-online-schema-change (MySQL) as reference; distributed SQL
  does much of this online natively, but the *application* still needs expand/contract.
- For a **ledger you can't take offline during ASX/US market hours**, migrations happen *live* —
  this pattern is the only safe way. Tie it back to: "the trading window is sacred."

## 5. Distributed transaction ledgers (the crown jewel topic)

A broker's ledger is the most interesting correctness problem at FinCom. Be able to design one.

**Core principles:**
- **Double-entry, append-only.** Every movement is **two balanced entries** (debit one account,
  credit another); the ledger is **immutable** — you never UPDATE a balance, you **append
  transactions** and derive balance. Corrections are **reversing entries**, not edits. This gives
  you a provable audit trail (which regulators and reconciliation both demand).
- **Balance = a fold over entries** (optionally with periodic **snapshots/checkpoints** so you
  don't replay all history for every read).
- **Idempotency everywhere.** Every money-moving command carries a **client-supplied idempotency
  key**; replays (retries, at-least-once queues, partner re-sends) must be **no-ops**, not
  double-postings. This is the single most important word in the whole topic — say "idempotency
  key" early and often.
- **Money type discipline:** integer **minor units** (cents) or fixed-point decimals, **never
  floats**. Currency is part of the amount. FX conversions are **explicit ledger events** with a
  recorded rate, not a quiet multiplication.
- **Invariants you enforce:** no account goes negative without authorisation (settlement/credit);
  the sum of all entries in a transaction is zero; cash can't be spent before it's cleared
  (model **pending vs settled / available vs reserved** balances).

**Multi-state balances (the T+2 reality):** a customer's cash has **available, reserved
(pending order), and settling** components. A buy **reserves** cash at order time, **commits** at
execution, and **settles** at T+2. Your ledger models all three; "balance" is a question, not a
number.

**Distributed angle:** keep each customer's ledger **single-region / single-shard** so the
money write is one fast strongly-consistent transaction. Cross-system movement (FinCom ↔ FinClear
↔ DriveWealth) is **asynchronous and reconciled** (see file 02), not a synchronous distributed
transaction. This is the key insight: *you don't do 2PC across a third party you don't control —
you do async + reconciliation + idempotency.*

## 6. Quick-reference distinctions (don't fumble these)

- **Replication vs partitioning:** replication = copies of the same data (availability, read
  scale); partitioning = different data on different nodes (write scale). You use both.
- **Optimistic vs pessimistic concurrency:** optimistic (version/CAS, retry on conflict) suits
  low-contention; a hot account balance may need pessimistic locking or a serialized per-account
  command stream (single-writer per account is a clean pattern).
- **Idempotent vs exactly-once:** there's no true exactly-once delivery — you get **at-least-once
  delivery + idempotent processing = effectively-once**. Say it this way; it's the correct and
  senior phrasing.
- **Saga vs 2PC:** for multi-step money flows across services/partners, use a **saga** (a
  sequence of local transactions with **compensating actions**) rather than a distributed 2PC.

---

## Likely questions & one-line answers

- *"How would you design FinCom's cash ledger?"* → Double-entry, append-only, integer minor units,
  idempotency keys, per-account single-region transactions, multi-state balances (available/
  reserved/settling), reconciled async against partners. (Then go deep — this is your showcase.)
- *"How do you migrate a live schema during market hours?"* → Expand/contract, dual-write,
  batched backfill + reconcile, flag-gated read switch, contract last; schema and code ship
  separately; never a locking DDL on a hot table.
- *"Strong or eventual consistency?"* → "Depends on the invariant. Cash/positions strong;
  market data and feeds eventual. I place data to keep the strong path single-region."
- *"How do you avoid double-charging a customer?"* → Idempotency key on the command + dedupe at
  the ledger; at-least-once + idempotent = effectively-once.

## Brush-up checklist
- [ ] Can sketch a double-entry ledger schema and explain available/reserved/settling.
- [ ] Can recite expand/contract migration in 5 steps with the "ship schema and code separately" rule.
- [ ] Can explain CockroachDB regional-by-row + the cross-region latency trade-off.
- [ ] Can say "at-least-once + idempotent = effectively-once" without hesitating.
- [ ] Have one real story (Red Marker multi-region, or a migration you ran) ready to attach.
