# 07 — Delivery & Engineering Process

> JD: *"Created predictable delivery practices that balance quality, speed and operational
> excellence."* The interviewer wants to know you can make a team **ship reliably and fast in a
> regulated context** — not pick speed *or* safety, but engineer a system that delivers both.
> Your TDD/CI-CD/IaC work at hardtofind and delivery practices at Red Marker are the evidence.

---

## 1. The core tension, reframed (don't accept the false choice)

> *"'Quality vs speed' is usually a false binary. Slow teams are slow because of poor quality —
> bugs, rework, fragile deploys, fear. The way you go fast **sustainably** is to invest in the
> things that remove fear: tests, CI/CD, observability, small batches. In a broker you can't trade
> safety for speed on the money path — so you make the safe path the fast path."*

That reframe is the whole answer to most delivery questions. Speed is an *output* of quality and
flow, not a trade against them.

## 2. DORA metrics (the shared language of delivery performance)

Know the four cold — they're the standard way to *measure* "predictable delivery":
- **Deployment Frequency** — how often you ship (higher = smaller batches = lower risk).
- **Lead Time for Changes** — commit → production (shorter = faster feedback).
- **Change Failure Rate** — % of deploys causing a problem (quality of flow).
- **MTTR** — time to restore after a failure (resilience; ties to file 03).

The insight to voice: **the top two (throughput) and bottom two (stability) move *together* in
elite teams** — that's the proof that speed and quality aren't opposed. Use DORA to make delivery
health *visible and improvable*, and to have an objective conversation with Product about
trade-offs. (Pair with **SPACE** if asked about developer *productivity/wellbeing* — it warns
against over-indexing on a single metric and gaming.)

> Caveat to add unprompted: *"Metrics inform, they don't rule. I use DORA to find friction, not to
> rank people — the moment a metric becomes a target for individuals it gets gamed."* (Goodhart.)

## 3. Predictable delivery — the practices

- **Small batches / continuous delivery** — small, frequent, reversible changes are the single
  biggest lever for both speed and safety. Big-bang releases are where risk concentrates.
- **Trunk-based or short-lived branches + feature flags** — decouple **deploy** from **release**;
  ship code dark, release with a flag, ramp gradually, roll back instantly. Essential when you
  can't take downtime in market hours (file 03).
- **CI/CD with quality gates** — automated tests, linting, security scans **in the pipeline**;
  green pipeline = deployable. (You built this at hardtofind from nothing.)
- **Test strategy** — the **pyramid** (lots of fast unit tests, fewer integration, fewest E2E);
  for a broker, **heavy investment in testing the ledger/order/reconciliation invariants**
  (property-based tests on money math; contract tests against partner APIs; idempotency tests).
  TDD where it earns its keep — your introduced-TDD story lands here.
- **Definition of Done** that includes tests, observability, docs/runbook, and (in regulated land)
  any compliance/audit considerations.
- **Estimation & forecasting** — predictability comes more from **small, consistent slices + flow
  metrics (cycle time, WIP limits)** than from heroic estimation accuracy. Manage **WIP**; stop
  starting, start finishing. If asked about estimates: ranges + confidence, slice work down,
  re-forecast from actual throughput, communicate early when reality diverges.

## 4. Agile, pragmatically

- **Don't be dogmatic** — Scrum/Kanban/Shape-Up are tools; pick for the team and work. Outcome
  (predictable flow of value to customers) > ceremony adherence.
- **Kanban + WIP limits** often suits a platform/ops-heavy team better than rigid sprints because
  of interrupt-driven work (incidents, partner issues). Have a view but hold it loosely — ask what
  *they* run and why before prescribing.
- **Retros that change something** — the loop that makes a team improve itself; tie to blameless
  culture (file 03/06). A retro with no owned actions is theatre.

## 5. Balancing delivery with operational excellence (the regulated wrinkle)

- **Error budgets** (file 03) are your objective speed/safety throttle: budget healthy → ship;
  budget burnt → slow down and harden. This is *the* mechanism the JD's "balance quality, speed and
  operational excellence" is describing, even if they don't use the term.
- **Tech-debt as a managed investment** — explicit, sized, and budgeted (e.g. a standing % of
  capacity), not "we'll get to it." Frame debt in business terms (it's slowing delivery / raising
  risk), which is how you win the argument with Product.
- **Change management in a regulated env** — some changes (to money movement, client data) warrant
  more review/audit trail (ADRs, file 04). The skill is **right-sizing process to risk** — heavy
  for the ledger, light for a UI tweak — so governance protects without smothering.
- **"Make the safe path the fast path"** — paved roads (file 04): standard pipeline, built-in
  tests/observability, money-type and idempotency libraries. Engineers go fast *because* the guard
  rails are built in, not in spite of them.

## 6. Where YOUR experience maps

- **hardtofind:** "Introduced TDD, CI/CD, and IaC (Puppet) into a team that had none — that's the
  foundation of predictable delivery, and the architecture held through Black Friday without
  drama." Plus the A/B framework: "engineers could run experiments without asking anyone" =
  decouple deploy from release + ownership.
- **Red Marker:** "Established delivery practices and on-call as sole eng leader, in a SOC2/ISO
  27001 context — so I've had to make 'fast' and 'auditable' coexist, which is exactly the
  regulated-broker problem."

---

## Likely questions & crisp answers

- *"How do you balance speed and quality?"* → §1 reframe — they're not opposed; you go fast by
  removing fear (tests, CI/CD, small batches, observability); on the money path, safe *is* fast.
- *"How do you make delivery predictable?"* → small reversible batches, flow metrics + WIP limits
  over estimate-accuracy, CI/CD gates, DORA to find friction, communicate early when forecasts
  shift.
- *"How do you handle tech debt?"* → managed investment with a standing capacity allocation, framed
  in business/risk terms, paid down continuously not in big-bang "cleanup sprints."
- *"What's your stance on process in a regulated company?"* → right-size process to risk; heavy
  review + ADRs for money/data, light for low-risk; paved roads so safe = fast.
- *"What delivery metrics do you watch?"* → DORA four + cycle time + WIP; inform not rule; never
  individual targets.

## Brush-up checklist
- [ ] DORA four metrics + the "throughput and stability move together" insight + Goodhart caveat.
- [ ] Decouple deploy from release (flags) — and why it's essential with no market-hours downtime.
- [ ] Test pyramid + the broker-specific testing emphasis (ledger/idempotency/contract tests).
- [ ] Error budget as the speed/safety throttle.
- [ ] "Right-size process to risk" + paved roads = make safe path the fast path.
- [ ] hardtofind TDD/CI-CD/IaC story trimmed.
