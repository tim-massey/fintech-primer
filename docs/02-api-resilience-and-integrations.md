# 02 — API Resilience & Third-Party Integrations

> `topics.md`: *"FinCom relies on third-party integrations (such as DriveWealth and FinClear) for
> trade clearing and execution… queue-based decoupling (Amazon SQS / GCP Pub/Sub), sliding-window
> circuit breakers, and automated reconciliation systems to find and fix discrepancies across
> ledger databases."* This is arguably **the most important technical file** — it's the literal
> shape of FinCom's hardest engineering problem, and it maps cleanly onto your Red Marker
> integration work (Seismic, Adobe, Atlassian, Microsoft).

---

## The core insight

FinCom doesn't own execution/clearing — **FinClear (AUS)** and **DriveWealth (US)** do. So a huge
share of FinCom's reliability is really **"how do we stay correct and available when a third party
we don't control is slow, down, returns errors, or disagrees with our ledger?"** Everything below
answers that.

> Framing line: *"With partner-dependent money movement, you design for the assumption that the
> partner will fail — not whether, but when. The architecture's job is to keep the customer
> experience and the ledger correct across that failure, and to detect and self-heal divergence."*

---

## 1. Decouple with queues (don't call partners synchronously on the user's thread)

- A user action (place order, fund account) should **not** block on a synchronous call to
  FinClear/DriveWealth. Instead: **accept the intent, persist it, acknowledge to the user,** then
  process the partner interaction **asynchronously** via a queue.
- **SQS / Pub/Sub / Kafka** decouples the **request rate** from the **partner's processing rate**
  and from **partner downtime** — the queue absorbs bursts (market open!) and outages.
- Pattern: **Transactional Outbox** — write the "order intent" and the "to-send message" in the
  **same DB transaction**, then a relay publishes to the queue. This avoids the dual-write problem
  (you never have a committed order with no message, or a message with no order).
- **Ordering & dedupe:** use **FIFO queues / partition keys per account** where order matters
  (you don't want a cancel processed before its order). Consumers must be **idempotent** (see
  ledger file) because queues are **at-least-once**.

```
User → [API: validate + persist intent + outbox] → 200 OK (fast)
                         │
                  outbox relay
                         ▼
                 [queue / topic]  ← absorbs bursts & partner downtime
                         ▼
            [worker] → call FinClear/DriveWealth
                         ├─ success → post to ledger (idempotent)
                         ├─ retryable error → backoff + retry
                         └─ exhausted → DLQ + alert + reconcile
```

## 2. Resilience patterns (the named patterns interviewers want to hear)

- **Timeouts** — every outbound call has an aggressive, explicit timeout. *No unbounded waits.*
  (The #1 cause of cascading failure is a hung dependency holding threads.)
- **Retries with exponential backoff + jitter** — only for **idempotent/retryable** errors;
  jitter prevents a **thundering herd** all retrying in lockstep. Cap attempts.
- **Circuit breaker** — `topics.md` specifically says **sliding-window**. Explain it: track the
  recent error/latency rate over a rolling window; when it crosses a threshold the breaker
  **opens** (stop calling, fail fast), after a cooldown go **half-open** (let a few probes
  through), **close** when healthy. Protects *you* from a sick partner and gives the partner room
  to recover instead of being hammered.
- **Bulkheads** — isolate resources (thread pools / connection pools) per dependency so a
  DriveWealth slowdown can't starve the threads serving FinClear or the rest of the app.
- **Graceful degradation / fallback** — if US execution is down, you can still show portfolios,
  queue orders for when it returns, and **tell the customer clearly** ("US market orders are
  delayed") rather than throwing errors. Decide per-feature what degraded-but-honest looks like.
- **Load shedding & backpressure** — under overload, shed low-priority work to protect the
  money-critical path; let the queue apply backpressure rather than melting down.
- **Idempotency keys on every partner call** — so retries after an ambiguous timeout (did the
  order go through?) don't double-execute. *This is the crux:* a timeout doesn't tell you whether
  the partner acted, so you must be able to **safely retry or query** without duplicating.

## 3. The "did it actually happen?" problem (timeouts & in-doubt transactions)

The hardest real failure: you send an order, the call **times out** — you don't know if it
executed. Never blindly retry a non-idempotent execution. Options:

- **Idempotency key** so a retry is safe (partner dedupes).
- **Query/poll** the partner ("what's the status of order X?") before retrying.
- **Reconciliation** as the backstop (below) — the end-of-cycle truth.
- Model an explicit **`IN_DOUBT` / `PENDING_CONFIRMATION`** state in your order machine; don't
  collapse "unknown" into "success" or "failure."

> This single scenario, answered well, signals real distributed-systems maturity. Practice it.

## 4. Reconciliation (the financial-grade safety net — emphasise this)

Because FinCom's internal ledger is a **mirror** of partner records (CHESS holdings via FinClear,
US custody via DriveWealth), you must **continuously prove they agree** and **auto-heal** when
they don't.

- **What:** periodically (intraday + end-of-day) pull partner statements / positions / cash and
  **compare** against the internal ledger — trade by trade, position by position, cent by cent.
- **Break detection:** any mismatch is a **"break."** Classify: timing (in-flight settlement —
  expected), true discrepancy (needs action), or data error.
- **Auto-remediation where safe; human-in-the-loop where not.** Many breaks self-resolve next
  cycle (T+2 timing); genuine ones generate **exceptions** for ops, never silent fixes to a
  ledger.
- **Idempotent, append-only corrections** — fixes are **reversing/adjusting entries**, fully
  audited. You never edit history.
- **Why it matters:** in a regulated broker, an un-reconciled break can be a **client-money
  breach** and a reportable event. Reconciliation isn't a nice-to-have; it's how you keep the
  licence clean and sleep at night.

> Line: *"In partner-dependent finance, reconciliation is the real source of truth about
> correctness. Happy-path code is easy; the engineering maturity is in the reconciliation engine
> and the exception workflow behind it."*

## 5. Event-driven & contracts

- Prefer **event-driven** internal architecture (order placed → executed → settled as events) so
  components (ledger, notifications, reporting, reconciliation) react independently.
- **API contracts with partners are fixed and external** — you adapt to *their* API shape,
  versioning, rate limits, and quirks. Wrap each partner behind an **anti-corruption layer / 
  adapter** so partner-specific weirdness doesn't leak into your domain model, and so a future
  partner swap is contained.
- **Rate limiting / quotas** — respect partner limits; queue + throttle on your side.
- **Webhooks/callbacks** from partners (fills, settlement) must be **verified, idempotent, and
  ordered-tolerant** (they can arrive out of order or twice).

## 6. Where YOUR experience maps (use these in the room)

- **Red Marker:** "I rebuilt the product as an API-first, multi-tenant platform and ran complex
  integrations with Seismic, Adobe, Atlassian, Aprimo, Microsoft Office. Same discipline —
  adapters per partner, resilient async pipelines, never trusting an external call to be fast or
  up." Then bridge: "FinCom's version is higher-stakes because the payload is money and the
  backstop is reconciliation."
- **hardtofind:** "Real-time observability (StatsD/Graphite/Grafana) and a platform that held
  through Black Friday — that's the burst-absorption and degradation thinking, just on the
  ecommerce peak instead of market open."

---

## Likely questions & crisp answers

- *"How do you handle DriveWealth being down for 20 minutes during US market hours?"* → Queue
  decouples intake from execution; circuit breaker fails fast and protects them; orders persist
  in `PENDING`; customers told honestly; drain the queue on recovery; reconcile after. No data
  loss, degraded-but-honest UX.
- *"You send an order and the call times out — now what?"* → Don't blindly retry; idempotency key
  + status query; explicit `IN_DOUBT` state; reconciliation as backstop. (See §3.)
- *"What's a circuit breaker and why sliding-window?"* → §2. Rolling error-rate window → open/
  half-open/closed; protects you and gives the partner room to recover.
- *"How do you keep your ledger in sync with FinClear/DriveWealth?"* → Continuous + EOD
  reconciliation, break classification, auto-heal-where-safe, exceptions to ops, append-only
  corrections. (See §4.)
- *"Sync or async to partners?"* → Async via queue + outbox; never block the user thread on a
  third party. (See §1.)

## Brush-up checklist
- [ ] Can name and explain: timeout, retry+backoff+jitter, sliding-window circuit breaker,
      bulkhead, graceful degradation, backpressure, idempotency key.
- [ ] Can explain the transactional outbox and why it beats dual-writes.
- [ ] Can talk through the "timeout = in-doubt" scenario without hand-waving.
- [ ] Can describe a reconciliation engine end to end (detect → classify → heal/escalate → audit).
- [ ] Have the Red Marker integration story trimmed to 90 seconds.
