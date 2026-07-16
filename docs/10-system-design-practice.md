# 10 — System Design Practice

> For a technical lead at a broker, expect a **live design exercise** — likely on a FinCom-shaped
> problem. This file gives you a **method**, then **worked prompts** with the points an interviewer
> is listening for. Practise at least two of these out loud, on a whiteboard, timed (~40 min).
> They're scoring your *reasoning and judgement*, not a perfect diagram.

---

## The method (use this skeleton every time)

1. **Clarify & scope (don't skip — seniors always do this).** Functional requirements, scale
   (users, RPS, peak = market open), consistency needs, what's in/out of scope. Write assumptions
   down.
2. **State the non-functionals & drivers** in priority order — for FinCom: **correctness >
   availability(market hours) > auditability > latency > cost** (file 04).
3. **Define the core domain model & invariants** *before* boxes — for money problems, name the
   invariants ("no negative cash without authorisation," "every order maps to balanced ledger
   entries," "effectively-once processing").
4. **High-level design** — draw the components & data flow (client → API/BFF → services →
   datastore → queue → partners). Happy path first.
5. **Deep-dive where it's hard** — the interviewer will steer; usually the ledger, the partner
   integration, or consistency. Go deep on one.
6. **Address failure & scale** — what breaks, how you detect/recover (files 02, 03), how it scales
   (file 04), how you reconcile.
7. **Trade-offs & alternatives** — say what you *didn't* do and why. This is the senior signal.

> Talk continuously, check in ("does that scoping match what you had in mind?"), and treat it as
> collaborative. As a *lead*, also occasionally surface the team/ownership dimension ("I'd want one
> team owning the ledger context end-to-end") — it differentiates you from a pure-IC candidate.

---

## Prompt 1 — Design FinCom's order management + ledger system ⭐ (most likely)

**Clarify:** ASX + US? (yes, both). Market + limit orders? Fractional (US)? Scale ~750k users,
spiky at market open. Correctness is paramount; no downtime in market hours.

**Drivers:** correctness > availability > audit > latency > cost.

**Invariants:** balanced double-entry; idempotent/effectively-once; no spend of unsettled/
unavailable cash; trade-time ≠ settlement-time (available/reserved/pending/settled).

**Design beats the interviewer wants:**
- **API/BFF** for mobile+web; **Order Service** modelled explicitly as a **finite state machine**
  (`NEW → PENDING → ROUTED → PARTIALLY_FILLED/FILLED → SETTLED`, plus `IN_DOUBT`, `CANCELLED`,
  `REJECTED`) — say the words "state machine," not "status field": it signals you enforce valid
  transitions and reject illegal ones, rather than trusting an ad-hoc enum. Name that **cash has
  its own coupled-but-separate state machine** (`available → reserved → pending → settled`, file
  05-a §3) — order state and cash state can be transiently out of lockstep (e.g. order `CANCELLED`
  while reserved cash is still unwinding), so collapsing them into one enum is a trap worth
  flagging unprompted.
- **Pre-trade check** reserves cash in the **Ledger Service** (double-entry, append-only,
  integer minor units, idempotency keys — file 01).
- **Async routing** to **FinClear/DriveWealth** via **queue + transactional outbox**; partner
  behind an **anti-corruption adapter**; **circuit breaker + retries + idempotency** (file 02).
- **Fills** arrive via callback/poll → update order + post ledger entries (idempotent).
- **Settlement** (T+2/T+1) moves reserved→settled; **corporate actions & FX** mutate ledger
  outside trades (file 05-a).
- **Reconciliation engine** continuously compares ledger vs partner records; breaks → exceptions
  (file 02).
- **CQRS:** strict narrow write path (ledger) + denormalised read models (portfolio, history) via
  events (file 04).
- **Failure stories:** partner down → queue + degrade honestly; timeout → IN_DOUBT + idempotent
  retry/query + reconcile backstop; market-open burst → queue absorbs, autoscale stateless workers.

**Likely curveballs & answers:**
- *"Order sent, partner times out — avoid double execution?"* → idempotency key + status query +
  IN_DOUBT state + reconciliation (file 02 §3).
- *"Customer double-taps buy?"* → client idempotency key; dedupe at order capture.
- *"Two orders racing the same cash?"* → serialize per-account (single-writer / pessimistic lock on
  the account); reservation makes the second fail cleanly.

## Prompt 2 — Design the reconciliation system

**Clarify:** reconcile FinCom's internal ledger against FinClear (CHESS holdings/cash) and
DriveWealth (US positions/cash); intraday + EOD; cents-accurate.

**Beats:** ingest partner statements (files/API) → normalise via adapters → **compare** trade-by-
trade/position-by-position → classify breaks (timing vs true vs data-error) → **auto-heal where
safe / exception queue for ops** → append-only adjusting entries → metrics & alerts on break
counts/aging (file 03). Emphasise: **idempotent ingestion**, **immutable corrections**, **ops
tooling**, and that **un-reconciled breaks are a client-money/regulatory risk** (file 05-a/08).

## Prompt 3 — Design real-time market data / price distribution

**Clarify:** ~2,500 ASX + ~9,500 US instruments; real-time vs delayed (licensing!); fan-out to
many concurrent mobile/web clients; staleness of seconds acceptable.

**Beats:** ingest from exchange/vendor feeds via partners → normalise → **pub/sub fan-out** →
**WebSocket/SSE** to clients with **per-client subscriptions** (only what's on screen) → **cache**
hot prices → **eventual consistency is fine** (contrast sharply with the ledger). Handle
**entitlements** (who may see real-time), backpressure, reconnection/snapshots-on-connect.
**Key point to make:** this is a *deliberately different consistency regime* from the money system
— conflating them is the mistake.

## Prompt 4 — Design customer onboarding / KYC orchestration

**Beats:** multi-step **saga** across Trulioo/Sumsub/Onfido (file 02) with compensations; each step
idempotent; clear state machine; **AML/CTF** obligations (file 05-a); resilience to provider outage
(retry/fallback provider); audit trail of every check for Compliance; create the account + HIN
request to FinClear on success. Good place to show the build/buy/partner reasoning (file 04).

## Prompt 5 — (Leadership-flavoured design) "Your team owns trading reliability — design the system *and* the team"
Some interviewers blend org + tech. Cover the tech (SLOs, observability, on-call, runbooks,
reconciliation — file 03) **and** the org: one team owning the ledger/order bounded context
end-to-end (Conway, file 04), on-call rotation, production-readiness standards (ADRs/paved roads),
error budgets as the Product conversation. This is your sweet spot — don't treat it as purely
technical.

---

## SMSF prompts (FinCom Super) — most relevant now you're on that team

These map onto file 05-b. If the interview panel includes anyone from SMSF/FinCom Super, or once
you're onboarding, these are the prompts to actually rehearse — the trading-engine ones (1–5) are
still your best *general* broker material, but these are the ones where domain fluency in the
specific team is being tested.

## Prompt 6 — Design the SMSF multi-member ledger & tax-phase allocation system ⭐ (most SMSF-specific)

**Clarify:** up to 6 members per fund; each member individually tracks contributions, caps, and
balance; assets can be **segregated** (earmarked per member) or **unsegregated** (pooled, apportioned
by balance); any member can be in **accumulation** or **pension phase** independently, in the same
fund, at the same time.

**Drivers:** correctness (feeds a *tax return*, not just a balance) > auditability (must survive an
independent annual audit) > availability > latency > cost. Notably different ordering from Prompt 1
— this system is closer to an accounting/tax engine than a trading engine.

**Invariants:** every fund-level transaction (trade, dividend, fee, contribution) must be allocable
to a member sub-ledger; sum of member balances always reconciles to fund total; a member's tax
phase is a **time-varying, effective-dated** attribute — you need "as-of" balance/earnings queries,
not just current state; pension-phase earnings are tax-exempt up to that member's **Transfer Balance
Cap**, tracked partly *outside* this system (file 05-b §6).

**Design beats the interviewer wants:**
- **Fund entity** (one trust) → **member sub-ledgers** (double-entry per member, append-only, same
  ledger primitives as file 01 but keyed by `fund_id + member_id`).
- **Allocation engine**: for segregated assets, direct posting to the owning member; for
  unsegregated/pooled assets, apportion earnings/tax by balance-weighted share, driven by an
  **actuarial certificate input** when any member is in pension phase (ECPI calculation).
- **Effective-dated phase attribute** per member (`accumulation` / `pension`, with start date) so
  tax calculations are correct for *any historical date*, not just today — this is the "as-of" query
  requirement an audit will exercise.
- **Contribution cap tracking service** consuming ATO-sourced data where possible (file 05-b §3) —
  explicitly call out that FinCom Super **cannot be the sole source of truth** for a member's caps
  since they hold super elsewhere too; design for reconciliation against ATO figures, not
  authoritative computation in isolation.
- **Audit export**: a point-in-time, immutable snapshot generator that reconstructs the full
  member-allocation trail for the independent SMSF auditor — this is the acceptance test for the
  whole design ("could this survive an audit, cold, a year later?").

**Likely curveballs & answers:**
- *"Two members, same fund, one retires mid-year — walk me through the ledger."* → phase change is
  effective-dated; earnings before the date apportioned at 15%, after at 0% (ECPI); actuarial
  certificate needed if assets are pooled, not needed if segregated.
- *"How do you know a contribution didn't breach the member's cap if they have another fund?"* →
  you don't, fully, from this system alone — track what you can, surface it to the
  member/administrator, reconcile against ATO reporting; state that honestly rather than claiming
  false completeness.
- *"A related-party asset gets bought into the fund — how does your system catch it?"* → in-house
  asset % computed continuously off current holdings, not just at audit time; flag/hold transactions
  that would push the ratio over 5% or that match a related-party counterparty list.

## Prompt 7 — Design contribution processing (SuperStream integration + cap enforcement)

**Clarify:** contributions arrive from employers (SG, salary sacrifice) and members (personal,
after-tax) via **SuperStream**, a mandated third-party data-and-payment standard; must classify
each contribution (concessional vs non-concessional), post it to the right member sub-ledger, and
check it against that member's cap.

**Beats:** treat SuperStream like DriveWealth/FinClear in file 02 — an **async partner
integration** behind an anti-corruption adapter, with idempotent ingestion (a contribution message
must never double-post) and a **reconciliation job** against the fund's bank account for the actual
cash. Contribution classification is a rules engine (source + timing determine concessional vs
non-concessional). Cap-check is advisory-first (warn/flag) rather than hard-block-first, since caps
are only ever partially knowable from this system alone (Prompt 6's curveball) — a good place to
show judgement about **false confidence vs honest uncertainty** in a compliance system.

**Curveball:** *"A contribution arrives that would breach the concessional cap — what does the
system do?"* → flag it to trustee/administrator with the excess amount, don't silently accept or
silently reject; excess contributions have their own ATO-driven remediation process (withdraw or
pay excess tax) that's a human/compliance decision, not a system-enforced hard stop.

## Prompt 8 — Design the annual SMSF audit data package

**Clarify:** every SMSF must be audited annually by an **independent, ASIC-registered auditor**
separate from whoever administers the fund; the auditor needs a clean, complete, point-in-time
reconstruction of the fund's financials *and* a compliance checklist (sole purpose, in-house
assets, related-party dealings, investment strategy currency).

**Beats:** this is fundamentally a **reporting/read-model problem over an immutable, append-only
ledger** (file 01/04 CQRS pattern) — the audit package should be *derivable*, not hand-assembled,
because the underlying ledger is the system of record. Design: a **snapshot/export service** that,
given a fund + financial year, produces (a) member-allocated financial statements, (b) a
compliance-checklist evidence pack (in-house asset ratio over the year, related-party transaction
list, investment strategy review date), (c) an immutable link back to every source transaction for
drill-down. Emphasise **auditability as a first-class non-functional requirement**, not an
afterthought bolted on once a year — same framing as file 03's "observability designed in, not
retrofitted."

---

## Practice protocol
- Pick a prompt, set a 40-min timer, whiteboard it **out loud**. Record/watch yourself once.
- Self-check: Did I clarify before designing? State invariants before boxes? Go deep on the hard
  part? Name failure modes *and* reconciliation? State trade-offs? Mention the team dimension once?
- Do **Prompt 1 twice** (it's the most likely broker-wide prompt) and **Prompt 6 at least once**
  (it's the most SMSF-specific — the one most likely to come from your actual team).

## Brush-up checklist
- [ ] The 7-step method is automatic.
- [ ] Can design the order+ledger system end-to-end with invariants stated first.
- [ ] Can answer the timeout/double-execution and racing-cash curveballs cleanly.
- [ ] Can articulate why market data ≠ ledger (consistency regimes).
- [ ] Can fold in the team/ownership angle when it's a lead-level prompt.
- [ ] Can design the SMSF member-allocation ledger with effective-dated tax phase and
      segregated-vs-pooled apportionment (Prompt 6).
- [ ] Can explain, out loud, why FinCom Super can never be a fully authoritative source of truth for
      a member's contribution caps or Transfer Balance Cap (external funds exist) — and design for
      that honestly rather than overclaiming.
- [ ] Can frame the annual audit package as a derived read-model over an immutable ledger, not a
      once-a-year manual assembly job.
