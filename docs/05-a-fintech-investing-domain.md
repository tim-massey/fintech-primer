# 05-a — Fintech / Investing Domain Knowledge

> **Your highest-ROI file.** Your CV is regulated SaaS, compliance, security, M&A — adjacent and
> credible, but *not* brokerage mechanics. An interviewer will quickly tell whether you understand
> **how a trade actually works.** You don't need to be a markets expert; you need to **speak the
> domain confidently and connect it to engineering.** Learn this until you can teach it on a
> whiteboard.

---

## 1. The life of a trade (memorise this end to end)

A customer taps "Buy 10 NAB." What actually happens:

1. **Pre-trade checks** — auth, account status, **buying power** (do they have available/cleared
   cash or settled stock to sell?), compliance/eligibility, instrument tradeable. **Reserve** the
   cash (move from *available* → *reserved*). Reject if insufficient.
2. **Order capture** — create an order with a type (below), persist it, assign an internal id +
   **idempotency key**, emit `OrderPlaced`.
3. **Routing to market** — FinCom routes to the partner: **FinClear** (ASX) or **DriveWealth**
   (US). The partner is the **market participant** that actually touches the exchange.
4. **Execution / fill** — the exchange matches the order against a counterparty. May be **fully
   filled, partially filled, or unfilled**. Partner sends back **fills** (price, quantity, time).
   Emit `OrderFilled` / `OrderPartiallyFilled`.
5. **Confirmation** — customer sees the fill; positions update (as *pending settlement*).
6. **Clearing** — the clearing house steps in between buyer and seller, nets obligations, manages
   counterparty risk. (ASX: via **CHESS/ASX Clear**, handled by FinClear. US: DriveWealth's
   clearing.)
7. **Settlement** — actual exchange of **cash for securities**. **ASX = T+2** (two business days
   after trade). **US = T+1** (since May 2024). On settlement, cash moves *reserved → settled-out*,
   shares register to the customer's holding.
8. **Custody / registration** — **ASX:** shares sit under the customer's **own HIN** in CHESS
   (CHESS-sponsored = legal ownership in their name). **US:** held in custody by DriveWealth
   (beneficial ownership; typically street name / custodial model).
9. **Reconciliation** — FinCom's ledger is checked against partner records each cycle (file 02).

> The single most important domain insight for engineering: **trade time ≠ settlement time.**
> Between them, cash and stock are in an *in-between, reserved/pending* state. Your data model
> **must** represent this; treating a trade as instantaneous is the classic naïve-engineer error.

**Say "state machine" out loud.** Steps 1–9 aren't just a narrative, they're an **explicit finite
state machine**: `NEW → PENDING → ROUTED → PARTIALLY_FILLED/FILLED → SETTLED`, plus terminal/
exception states `CANCELLED`, `REJECTED`, `IN_DOUBT`. Naming it as a state machine (not "a status
field") signals you model **valid transitions** and reject illegal ones (no jumping SETTLED back
to PENDING, no filling a CANCELLED order) rather than trusting an ad-hoc enum anyone can mutate.
Worked in full in file 10, Prompt 1.

**Nuance worth having ready:** the order and the cash arguably need **two coupled but separate**
state machines, not one. An order can move to `CANCELLED` while its reserved cash is still
mid-unwind back to `available`; a fill can be `PARTIALLY_FILLED` while only part of the reserved
cash has converted to `pending settlement`. Modelling them as one combined enum is a subtle trap —
it undercounts states and invites illegal combinations (e.g. "SETTLED order, still-reserved cash").

## 2. Order types (know the common ones cold)

- **Market order** — execute now at best available price. Fast, price uncertain.
- **Limit order** — execute only at a specified price or better. Price certain, execution
  uncertain (may never fill). Rests on the book until filled/expired/cancelled.
- **Stop / stop-loss** — becomes a market order when price crosses a trigger (risk management).
- **GTC vs Day** — time-in-force: Good-Til-Cancelled vs expires end of day.
- **Fractional shares** — buy a *portion* of a share (US, via DriveWealth). Engineering wrinkle:
  fractional quantities, aggregation of fractional orders, and dividend handling on fractions.
- **Market hours** — orders placed out of hours **queue** for the next session; your system must
  hold and release them. (Why "queue + scheduled release" appears in file 02.)

## 3. The ledger & money concepts (ties directly to file 01)

- **Double-entry bookkeeping** — every movement = balanced debit + credit; the books always
  balance. Append-only, immutable, auditable. (Full treatment in file 01.)
- **Cash states:** **available** (spendable now), **reserved** (committed to an open order),
  **pending settlement** (sold but not yet settled), **settled/cleared.** "Balance" is several
  numbers, not one — and the transitions between them (`available → reserved → pending →
  settled`, with `reserved → available` on cancel/reject) are themselves a **state machine**, the
  cash-side counterpart to the order state machine in §1.
- **Settled vs unsettled funds** — you generally can't withdraw or (depending on rules) re-trade
  cash that hasn't settled. **Free-riding / good-faith violations** are real regulatory concepts
  about trading on unsettled funds — you don't need depth, but know the term exists.
- **Corporate actions** — dividends, stock splits, mergers, rights issues, ticker changes.
  These **mutate holdings and cash outside of any trade** and are a notorious source of ledger
  bugs and reconciliation breaks. Mentioning corporate actions unprompted is a strong domain
  signal — most engineers forget them.
- **FX** — every US trade/funding crosses **AUD↔USD**. FX is an explicit, rate-stamped ledger
  event (a revenue line via the spread — file 00). Two-currency accounting is part of the model.

## 4. Market data

- **Real-time vs delayed quotes** — real-time exchange data is **licensed and expensive**;
  platforms often show **delayed** (e.g. 20-min) data on free tiers and real-time on paid. There
  are **exchange data-licensing/entitlement** obligations — who's entitled to see what.
- **High-volume, fan-out, latency-sensitive read path** — prices fan out to many clients; this is
  a **caching / streaming / pub-sub** problem, and importantly a **different consistency regime**
  from the ledger (eventual is fine; stale-by-seconds is acceptable; it must *never* be confused
  with the authoritative cash/position state).
- Sources: exchange feeds via partners / market-data vendors. Reference data (the instrument
  universe, ~2,500 ASX + ~9,500 US per FinCom) needs its own pipeline and is a good `GLOBAL`-style
  read-mostly dataset (file 01).

## 5. Regulation (engineer-level fluency, not lawyer-level)

- **ASIC** — conduct regulator; FinCom holds an **AFSL**. Engineering decisions can have licence
  implications.
- **AUSTRAC / AML-CTF** — anti-money-laundering & counter-terrorism-financing; drives **KYC**
  (Trulioo/Sumsub/Onfido), transaction monitoring, **SMRs/threshold reporting.**
- **Client money rules** — customer cash must be handled/segregated per strict rules; a ledger
  discrepancy can be a **client-money breach** (reportable). This is *why reconciliation is
  existential*, not just tidy.
- **Best execution** — obligation to get customers a fair deal on execution.
- **DDO (Design & Distribution Obligations)** — products must target appropriate customers.
- **Breach reporting** — licensees must report significant breaches to ASIC within set timeframes
  → incidents can be **reportable events**, so Engineering must loop Risk/Compliance in early
  (files 03, 08).
- **CHESS / HIN / CHESS replacement** — covered in file 00; know HIN = per-investor ASX holder id,
  and that ASX's CHESS-replacement programme is a long-running industry saga.
- **US side:** **SEC / FINRA** regulate DriveWealth; **SIPC** protects US custody to a limit;
  **T+1** settlement; **W-8BEN** (tax form for non-US investors avoiding/ reducing US withholding)
  — a nice specific detail to know exists for a cross-border platform.

## 6. Why this domain shapes engineering (the synthesis — say this)

> *"In a broker, the domain dictates the architecture. Trade-time ≠ settlement-time forces a
> multi-state ledger. Partner-based execution forces async + reconciliation instead of synchronous
> calls. Client-money rules make reconciliation a compliance control, not a nicety. Corporate
> actions and FX mean the ledger mutates outside of trades. And market data is a totally different
> consistency regime from the money. Get the domain model right and the system design falls out of
> it; get it wrong and you ship subtle money bugs that become regulatory problems."*

That paragraph, delivered confidently, closes your biggest gap and turns it into a strength.

## 7. Fastest way to actually *get* it

- **Use the product.** Open a FinCom account, place a tiny ASX trade and a tiny US trade. Watch:
  buying-power reservation, order status transitions, the **pending vs settled** distinction, FX
  on the US funding, settlement timing, your HIN. One hour in the app > ten hours reading.
- Read FinCom's own academy posts ("What is CHESS?", settlement, market hours) — they're written
  for customers and are exactly the right altitude.

---

## Likely questions & crisp answers

- *"Walk me through what happens when a customer buys a share."* → The 9 steps in §1, hitting
  reserve-cash → route to partner → fill → clear → T+2 settle → custody (HIN) → reconcile. Land
  "trade time ≠ settlement time."
- *"What's tricky about a brokerage ledger vs a normal app's?"* → Multi-state cash, T+2, FX,
  corporate actions, partner reconciliation, immutability/audit for regulators.
- *"How is market data different from the order system?"* → Different consistency regime — high
  fan-out, eventual/stale-tolerant, licensed/entitled; must never be conflated with authoritative
  money state.
- *"What regulatory concepts affect your engineering choices?"* → Client-money rules (→ recon as a
  control), breach reporting (→ incidents can be reportable), AML/KYC (→ onboarding orchestration),
  best execution, AFSL. Engineering serves the licence.

## Brush-up checklist
- [ ] Can narrate the life of a trade end-to-end, in order, on a whiteboard.
- [ ] "Trade time ≠ settlement time"; T+2 (ASX) / T+1 (US); available/reserved/pending/settled.
- [ ] Order types: market, limit, stop, GTC/day, fractional + out-of-hours queueing.
- [ ] Corporate actions & FX mutate the ledger outside trades (mention unprompted).
- [ ] CHESS/HIN/CHESS-sponsored; ASIC/AFSL/AUSTRAC/client-money/breach-reporting; SEC/FINRA/T+1.
- [ ] Have actually placed a trade in the FinCom app.
