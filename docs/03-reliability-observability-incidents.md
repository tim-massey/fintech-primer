# 03 — Reliability, Observability & Incident Management

> JD success criteria, verbatim: *"Improved operational health through stronger observability,
> incident management, risk mitigation and engineering processes"* and *"meaningful improvements
> to reliability, scalability and customer experience."* This is **named work**, and it's a
> genuine strength of yours (hardtofind observability stack, Red Marker on-call/incident
> practices). This file makes your instincts **systematic and named.**

---

## 1. Reliability as a managed quantity (SLI / SLO / error budget)

Speak this language fluently — it's the modern senior vocabulary for "how reliable, and who
decides."

- **SLI (Service Level Indicator):** a measured signal of health — e.g. *successful order
  placements / total*, *p99 trade latency*, *login success rate*, *funding success rate*.
- **SLO (Service Level Objective):** the target for an SLI — e.g. "99.9% of order placements
  succeed within 2s during market hours." **SLOs are set with the business, not unilaterally by
  engineering** — that's a cross-functional act (file 08).
- **Error budget:** `100% − SLO`. The allowable unreliability. **This is the killer concept:** it
  turns "are we reliable enough?" from an argument into a number. Budget remaining → ship fast,
  take risks. Budget exhausted → freeze features, spend on reliability. It aligns velocity and
  stability *objectively*, which is exactly the "balance quality, speed and operational
  excellence" the JD asks for.
- **The market-hours nuance:** a broker's SLOs are **time-weighted** — 30s of downtime at US
  market open is not the same as 30s at 3am. Define reliability **windows**. Mentioning this
  signals you understand the domain, not just the framework.

> Line: *"Error budgets are how I stop reliability being a vibe. They give Product and Engineering
> a shared, numeric way to decide when to push and when to pump the brakes — and in a broker I'd
> weight them by market hours."*

## 2. The three pillars of observability (and the maturity ladder)

- **Metrics** — aggregate, cheap, alertable (rates, latencies, saturation). Your hardtofind
  StatsD/Graphite/Grafana stack is exactly this; modern equivalent is Prometheus/Grafana or a
  vendor (Datadog).
- **Logs** — structured (JSON), with **correlation/trace IDs** so you can stitch a request across
  services. "Structured + correlated" is the senior detail.
- **Traces** — distributed tracing (OpenTelemetry) follows one request across service and partner
  boundaries; essential when an order touches API → ledger → queue → FinClear.
- **The distinction that matters:** **monitoring** answers *"is the thing I predicted happening?"*
  (known-unknowns, dashboards/alerts). **Observability** answers *"why is this thing I never
  predicted happening?"* (unknown-unknowns — high-cardinality, ad-hoc queries). A scaling broker
  needs the second, not just the first.
- **Golden signals (Google SRE):** **Latency, Traffic, Errors, Saturation.** Easy framework to
  cite for what to instrument on any service. (USE = Utilisation/Saturation/Errors for resources;
  RED = Rate/Errors/Duration for requests — same idea, name-drop one.)

**Domain-specific observability for a broker (this is where you stand out):** beyond infra
metrics, instrument **business-correctness signals** — reconciliation break counts, order
fill rates, settlement-pending aging, FX conversion success, partner API health per partner,
ledger-balance-invariant checks. *A trading platform can be "green" on CPU and still be quietly
losing orders.* Watch the business invariants, not just the boxes.

## 3. Alerting that doesn't burn the team out

- **Alert on symptoms, not causes** — page on "order success rate dropped below SLO" (customer
  impact), not "CPU 80%" (often benign). Causes go on dashboards; symptoms page.
- **Every page must be actionable and urgent.** Non-urgent → ticket, not a 3am page. **Alert
  fatigue is a reliability risk** — a team that ignores noisy pages misses the real one.
- **Tie alerts to SLOs / error-budget burn rate** (fast-burn → page now; slow-burn → ticket).

## 4. Incident management (run this like an operator)

You've done this (Red Marker on-call + incident management). Systematise it:

- **Severity levels** (SEV1–3) with crisp definitions tied to customer/money impact. "Can't
  trade during market hours" and "ledger discrepancy / money at risk" are top sev.
- **Clear roles:** **Incident Commander** (coordinates, decides — not necessarily the most senior
  engineer), **Comms lead** (stakeholders/customers/regulator-awareness), **Ops/resolvers.**
  Separating "who fixes" from "who coordinates" is the senior move.
- **Mitigate first, fix later** — restore service (roll back, failover, feature-flag off, drain
  queue) *before* diagnosing root cause. Stop the bleeding.
- **Communication** — internal status cadence + honest customer comms. In a regulated broker,
  incidents may have **breach-reporting / regulatory** implications — Engineering's job is to
  inform Risk/Compliance early, not decide reportability alone (file 08).
- **Blameless postmortems** — focus on systemic causes and **action items with owners and dates**,
  not individuals. The output is *changed systems and guardrails*, not a scapegoat. This is also a
  **culture** lever — blameless postmortems build the ownership/psychological-safety culture the
  JD wants.
- **Track the meta-metrics:** MTTD (detect), MTTA (acknowledge), MTTR (resolve), and recurrence.
  Trend them; a falling MTTR and fewer repeats is how you *prove* "improved operational health."

## 5. Building reliability into delivery (not bolted on)

- **Progressive delivery:** feature flags, canary / blue-green, gradual rollout with automated
  rollback on SLO regression. Ship small, observe, expand. (Especially vital with no
  market-hours downtime tolerance.)
- **Production readiness reviews** before a new service goes live — does it have SLOs, alerts,
  dashboards, runbooks, on-call ownership? Make this a **standard** (the JD asks for
  "architectural standards").
- **Chaos / game days** — deliberately exercise failure (kill a partner, fail a region) so the
  team and runbooks are tested before a real incident. Pairs perfectly with the partner-resilience
  story in file 02.
- **Capacity & load planning around market events** — market open, big IPO days, volatility
  spikes are predictable load events; plan and test for them.

## 6. Where YOUR experience maps

- **hardtofind:** "I built a real-time observability stack — StatsD, Graphite, Grafana — that gave
  the team live platform health and carried us through Black Friday and Christmas peaks without
  incident. That's SLI thinking before I'd have called it that, plus capacity planning for
  predictable peak — which maps straight onto market-open load at FinCom."
- **Red Marker:** "I established incident management and on-call from nothing as the sole eng
  leader — severity, runbooks, blameless postmortems — in a SOC2/ISO 27001 context where uptime
  and data integrity were contractual. I'd bring that operating rhythm and make it domain-aware
  for trading."

---

## Likely questions & crisp answers

- *"How do you decide how reliable a service should be?"* → SLIs/SLOs set with the business +
  error budget; weight by market hours for a broker. Reliability is a managed number, not a vibe.
- *"Walk me through how you'd run a SEV1 where customers can't trade at market open."* → Declare,
  assign IC + comms, mitigate first (rollback/failover/flag), honest customer comms, loop in
  Risk/Compliance for reportability, blameless postmortem with owned actions, trend MTTR.
- *"How do you improve operational health on a team that's firefighting?"* → Measure first
  (MTTR, recurrence, alert noise), kill alert fatigue, symptom-based paging tied to SLOs,
  production-readiness standard, postmortem action items that actually ship, error budgets to buy
  time for the fixes.
- *"What would you monitor that a generic web app wouldn't?"* → Business-correctness signals:
  reconciliation breaks, fill rates, settlement aging, FX success, per-partner API health, ledger
  invariants. Green infra ≠ correct platform.

## Brush-up checklist
- [ ] SLI / SLO / error budget — can define and *apply to FinCom* (market-hours weighting).
- [ ] Golden signals + RED/USE.
- [ ] Incident roles (IC vs comms vs resolver) and "mitigate before diagnose."
- [ ] Blameless postmortem as both reliability *and* culture lever.
- [ ] Business-level observability for a broker (not just infra).
- [ ] hardtofind + Red Marker stories trimmed and ready.
