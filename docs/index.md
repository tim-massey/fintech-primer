# Interview Prep — Engineering Technical Lead @ FinCom

A comprehensive, modular study plan for the FinCom Engineering Technical Lead role.
Built around **two facts**: (1) this is a **player-coach** role — technical judgement
*and* people leadership weighted roughly equally; (2) FinCom is a **regulated, customer-facing
investing platform at real scale** (750k+ customers, A$8B AUA), so reliability, ledger
correctness, and third-party integration resilience dominate the technical conversation.

The plan plays to your strengths (M&A integration, regulated SaaS, security programmes,
team-building, AI/ML) and deliberately closes the gaps an interviewer will probe:
**trading/investing domain mechanics, distributed ledger/database design, and the specific
integration partners (DriveWealth, FinClear).**

---

## How to use this

Each file is self-contained: **key concepts → how it maps to your experience → likely
questions → crisp talking points → what to brush up.** Read actively — for every concept,
say out loud the sentence you'd use in the room. The goal is not to learn distributed
systems from scratch (you've run them); it's to have **fluent, specific, FinCom-flavoured
answers ready.**

Priority order if time is short: **00 → 05-a → 02 → 01 → 09 → 11**, then the rest.

## Files

| # | File | Theme | Why it matters here |
|---|------|-------|--------------------|
| 00 | [00-company-fincom-deep-dive.md](00-company-fincom-deep-dive.md) | Company, product, partners, regulatory | Earns credibility in minute one; sources the domain |
| 01 | [01-distributed-systems-and-databases.md](01-distributed-systems-and-databases.md) | Distributed DBs, consistency, migrations, ledgers | Flagged explicitly in topics.md |
| 02 | [02-api-resilience-and-integrations.md](02-api-resilience-and-integrations.md) | Third-party resilience, queues, circuit breakers, reconciliation | Flagged explicitly in topics.md |
| 03 | [03-reliability-observability-incidents.md](03-reliability-observability-incidents.md) | SLOs, observability, incident management | Named in the JD success criteria |
| 04 | [04-architecture-and-scalability.md](04-architecture-and-scalability.md) | Scaling customer-facing systems, trade-offs | "Architectural standards for long-term growth" |
| 05-a | [05-a-fintech-investing-domain.md](05-a-fintech-investing-domain.md) | Order lifecycle, ledgers, settlement, market data, regs | Your biggest learnable gap; highest ROI |
| 05-b | [05-b-smsf-product-domain.md](05-b-smsf-product-domain.md) | SMSF entity model, contributions, multi-member ledger, compliance | Onboarding — the specific product on your team |
| 06 | [06-people-leadership-and-coaching.md](06-people-leadership-and-coaching.md) | Building teams, coaching, performance, hiring | Half the role |
| 07 | [07-delivery-and-engineering-process.md](07-delivery-and-engineering-process.md) | Predictable delivery, DORA, quality vs speed | "Predictable delivery practices" |
| 08 | [08-cross-functional-risk-compliance.md](08-cross-functional-risk-compliance.md) | Partnering Product, Risk, Compliance, Ops | Repeated explicitly in JD |
| 09 | [09-behavioural-star-stories.md](09-behavioural-star-stories.md) | STAR stories mapped to JD success criteria | Your evidence bank |
| 10 | [10-system-design-practice.md](10-system-design-practice.md) | Practice prompts + worked sketches | Likely a live exercise |
| 11 | [11-questions-to-ask-them.md](11-questions-to-ask-them.md) | Questions for each interviewer type | Signals seniority; de-risks the role |
| — | [topics.md](topics.md) | Original raw notes | Source material (kept as-is) |

---

## Suggested schedule (compressible to ~4 days, expandable to 2 weeks)

This is written as a **2-week plan at ~1–1.5 hrs/day**. If your interview is sooner,
collapse the weeks — the day groupings stay in priority order.

### Week 1 — Substance (close the gaps, build the evidence)
- **Day 1 — Company + domain framing.** Read `00` and `05-a`. Open a FinCom account if you
  don't have one; place a tiny ASX + a tiny US trade and *watch the order lifecycle and
  settlement in the app*. Nothing beats having touched the product.
- **Day 2 — Fintech domain depth.** Re-read `05-a`. Be able to explain on a whiteboard:
  order → execution → clearing → settlement (T+2 / CHESS / HIN), and double-entry ledger
  basics. Write the explanations in your own words.
- **Day 3 — Distributed systems + databases.** Read `01`. Refresh CockroachDB / multi-region
  consistency, zero-downtime migration patterns, and idempotent ledger writes.
- **Day 4 — API resilience + integrations.** Read `02`. Rehearse the DriveWealth/FinClear
  resilience story end to end (queue decoupling, circuit breakers, reconciliation).
- **Day 5 — Reliability + architecture.** Read `03` and `04`. Map your hardtofind
  observability stack and Red Marker multi-region work onto FinCom's context.
- **Weekend — Behavioural bank.** Read `09`. Draft and tighten your top 8 STAR stories.
  Say each out loud once. They should run 2 minutes, not 5.

### Week 2 — Performance (make it fluent)
- **Day 8 — Leadership + coaching.** Read `06`. Prepare your "how I develop engineers into
  leaders" narrative (the JD's 2-year success criteria are literally your CV).
- **Day 9 — Delivery + process.** Read `07`. Have a crisp position on balancing speed vs
  quality in a regulated context, plus DORA metrics and how you'd use them.
- **Day 10 — Cross-functional.** Read `08`. Rehearse partnering with Risk/Compliance without
  being either a blocker or a rubber stamp.
- **Day 11 — System design dry run.** Do two prompts from `10` on a whiteboard, timed,
  out loud. Record yourself if you can.
- **Day 12 — Questions + logistics.** Finalise `11`. Pick 3–4 questions per interviewer.
  Confirm format, panel, and any take-home.
- **Day 13–14 — Full rehearsal + rest.** One mock per track (technical, leadership,
  behavioural). Then stop cramming — show up rested.

---

## The throughline (your one-paragraph thesis)

> "I've spent a decade making regulated, customer-facing software both *reliable* and *fast to
> ship* — and building the teams that keep it that way after I move on. At Red Marker I turned
> founder-built chaos into an API-first, multi-region compliance platform that passed ISO 27001
> and SOC2 and survived an acquisition; at hardtofind I built the observability and delivery
> practices that carried an ecommerce platform through peak without incident. FinCom is the same
> shape of problem with higher stakes — money movement, ledger correctness, third-party clearing —
> and a team that needs to grow into owners. That's the work I want."

Lead with this energy. Everything in these files is evidence for that sentence.
