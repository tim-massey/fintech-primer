# 04 — Architecture & Scalability

> JD: *"Established clear technical direction and architectural standards that support FinCom's
> long-term growth ambitions"* and *"strong technical judgement… architecture, platform and
> operational decisions."* This file is about **how you reason and decide as the technical
> authority** — less about reciting patterns, more about **judgement, trade-offs, and standards.**

---

## 1. The senior frame: architecture is about trade-offs and constraints, not patterns

The trap at this level is reciting buzzwords (microservices! event-driven! CQRS!). The signal is
**reasoning from constraints to a decision and being explicit about what you're trading away.**

> Opening line for any architecture question: *"Before I pick an approach I want to be clear on
> the constraints — for FinCom that's: money correctness is non-negotiable, no downtime in market
> hours, partner systems I don't control, regulatory auditability, and a team I need to be able to
> own this. Those constraints rule a lot of 'clever' out before we start."*

State your **drivers** explicitly, in priority order, for a broker:
1. **Correctness** (ledger, money) — above all.
2. **Reliability/availability** during market hours.
3. **Auditability & compliance** (provable, traceable).
4. **Time-to-market** (it's still a growth company).
5. **Cost / operational simplicity** (small team must run it).
Then show how the design serves them *in that order*.

## 2. Monolith vs services vs "the right size" (have a non-dogmatic position)

- **Don't be a microservices zealot.** The mature position: *"I default to a well-structured
  modular monolith or a small number of well-bounded services, and I extract a service only when
  there's a real reason — independent scaling, independent deploy cadence, team ownership
  boundaries, or a hard isolation requirement. Premature microservices buy you distributed-systems
  pain without the org to pay for it."*
- **Bounded contexts (DDD):** carve the domain along business seams — **onboarding/KYC, cash &
  ledger, order management, market data, reconciliation, reporting, notifications.** The **ledger
  is its own bounded context with the strictest guarantees**; market data is a different context
  with looser ones. *Different consistency needs → natural service boundaries.*
- **Conway's Law (use it as a leadership tool):** architecture mirrors org structure. As a lead
  you shape **both** — team boundaries and service boundaries should be designed together. This is
  a great point to make because it shows you think about architecture *and* people at once (the
  whole job).

## 3. Scaling customer-facing systems — the levers (in order you'd reach for them)

1. **Measure first** — find the actual bottleneck; don't scale on vibes.
2. **Vertical then horizontal** — bigger box buys time; horizontal (stateless services + load
   balancing) is the real answer.
3. **Caching** — for read-heavy, tolerant data (instrument metadata, prices, portfolios view).
   Know **cache invalidation** is the hard part; be explicit about staleness tolerance per data
   type. **Never cache the cash ledger's authoritative state.**
4. **Read replicas / CQRS** — split the **write model** (authoritative, consistent ledger) from
   **read models** (denormalised views: portfolio, history, watchlists) updated via events. This
   is a natural fit for a broker and worth describing: *writes stay strict and narrow, reads scale
   out and stay fast.*
5. **Async everything non-critical** — queues for partner calls, notifications, reporting,
   reconciliation (file 02).
6. **Partition by customer/account** — the natural shard key (file 01).
7. **CDN / edge** for static + app delivery.

## 4. Patterns worth naming (with *when*, not just *what*)

- **Event-driven architecture** — order lifecycle as events; decouples ledger, notifications,
  reporting, reconciliation. Use when you have many independent reactions to one fact.
- **CQRS** — when read and write shapes/scales diverge sharply (broker portfolios = yes).
- **Event sourcing** — store the *events*, derive state. Naturally fits an **append-only ledger**
  (file 01) and gives free audit history. But: more complex, eventual read models — use
  deliberately, for the ledger/audit core, not everywhere.
- **Saga** — multi-step money/onboarding flows with compensating actions instead of distributed
  transactions (file 02).
- **API gateway / BFF (Backend-for-Frontend)** — one entry for mobile + web; per-client shaping.
  (You built an "AI Gateway" at IntelligenceBank — same instinct: a controlled chokepoint.)
- **Anti-corruption layer** — wrap each partner (FinClear, DriveWealth) so their model doesn't
  pollute yours and a future swap is contained (file 02).
- **Strangler fig** — for modernising legacy without a big-bang rewrite: wrap, route slices to the
  new system incrementally, retire the old. *This is exactly your Red Marker "founder-built chaos →
  API-first platform" story — name the pattern.*

## 5. Build vs buy vs partner (a constant FinCom decision)

FinCom is itself a "partner the regulated hard parts, build the experience" bet. So have a crisp
framework:
- **Build** what is **core differentiation** (the experience, the ledger/recon, the data model).
- **Buy/partner** what is **commodity, regulated, or capital-intensive** (clearing, KYC, payments,
  market data). DriveWealth/FinClear/Trulioo/Airwallex are all this call made well.
- The engineering value-add is the **integration, orchestration, and reconciliation layer** that
  makes a stack of partners feel like one coherent, reliable product.

## 6. Setting architectural standards (the "lead" part of the JD)

The JD doesn't just want you to *make* good decisions — it wants you to **establish standards** so
the team makes good decisions without you. Concretely:
- **Architecture Decision Records (ADRs)** — lightweight, versioned docs capturing *decision +
  context + alternatives + consequences*. They scale judgement and create an audit trail
  (regulator-friendly bonus).
- **Paved roads / golden paths** — make the right way the easy way: standard service template,
  observability built in, standard libraries for idempotency, money types, partner adapters. Teams
  go fast *and* consistent.
- **Lightweight design review** — a forum for non-trivial changes; teaches judgement, spreads
  context, catches correctness/compliance issues early. Not a gate that slows everything — a
  coaching surface.
- **Tech radar / sanctioned tools** — bound the sprawl (you literally did SaaS-sprawl cleanup at
  IntelligenceBank — same instinct applied to architecture).
- **Standards are products with adoption curves** — you don't decree them, you make them valuable,
  pilot them, and let them spread. Say this; it's the difference between an architect and a leader.

## 7. Where YOUR experience maps

- **Red Marker → strangler fig + API-first re-platform + multi-region** ("founder-built prototype
  → multi-tenant API platform → US/EMEA regions"). This is a complete architecture-leadership arc;
  it's your strongest architecture story.
- **IntelligenceBank → AI Gateway + unified K8s + AWS consolidation** — platform consolidation and
  a controlled gateway chokepoint; standards-setting across two merged orgs.
- **hardtofind → high-availability ecommerce, proprietary search backend, A/B framework** —
  scaling a customer-facing system under peak; replacing a bottleneck subsystem cleanly.

---

## Likely questions & crisp answers

- *"How would you architect FinCom's order/ledger platform?"* → Start from constraints (correctness
  > availability > auditability > speed > cost); bounded contexts with the ledger as the strict
  core; CQRS for reads; event-driven order lifecycle; async partner integration + reconciliation;
  partition by account. (See file 10 for the full worked version.)
- *"Microservices or monolith?"* → Modular monolith / few well-bounded services by default;
  extract on real need (scaling, deploy cadence, isolation, ownership); don't buy distributed pain
  without the org to pay for it.
- *"How do you set technical direction across a team without becoming the bottleneck?"* → ADRs,
  paved roads, lightweight design review as coaching, standards-as-products. Scale judgement, not
  just decisions.
- *"How do you modernise a legacy system you can't take down?"* → Strangler fig + expand/contract
  migrations (file 01); incremental, reversible, observable. (Red Marker story.)

## Brush-up checklist
- [ ] Can open any architecture answer with constraints/drivers in priority order.
- [ ] Non-dogmatic monolith-vs-services position with extraction criteria.
- [ ] CQRS + event-driven framing for a broker (strict writes, scalable reads).
- [ ] Build/buy/partner framework — and why FinCom's partner model is sound.
- [ ] ADRs + paved roads as the "standards" mechanism (the lead-level answer).
- [ ] Strangler-fig = Red Marker story, named.
