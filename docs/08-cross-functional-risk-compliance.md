# 08 — Cross-Functional: Product, Design, Operations, Risk & Compliance

> The JD names this **four times**: "partnering closely with Product, Design, Operations, Risk and
> Compliance," "create alignment across technical and non-technical stakeholders," "built trusted
> partnerships across Product, Operations, Risk and Compliance." In a regulated fintech, **the
> Risk/Compliance relationship is a differentiator** — and it's a real strength of yours
> (ISO 27001/SOC2 ISMS, audits with Graham Holdings & Kaplan, enterprise RFPs). Most engineering
> leads are *weak* here; you're strong. Lean in.

---

## 1. The mindset: stakeholders are partners, not obstacles

> *"In a regulated business, Risk and Compliance aren't a gate you get past — they're co-owners of
> the outcome. My job is to bring them in early so constraints shape the design instead of
> ambushing it at the end. The worst pattern is engineering treating compliance as a blocker and
> compliance treating engineering as a risk — both are signs of a broken relationship I'd fix
> fast."*

The senior signal across this whole topic: you **translate**. You turn engineering reality into
business/risk/customer language and vice versa, so groups that don't share vocabulary still make
aligned decisions.

## 2. Partnering with each function

### Product
- Shared ownership of **outcomes** (customer + business metrics), not a feature-factory
  relationship. Engineering brings *technical optionality* — "here are three ways, with different
  cost/risk/time; here's what I'd pick and why."
- Bring **feasibility and sequencing** early; protect a **platform/reliability investment** slice
  alongside features (error budgets, file 03, make this objective).
- Push back *with* alternatives, never just "no."

### Design
- Performance, edge cases, error/empty/degraded states, and **honest failure UX** are design ×
  engineering decisions (e.g. "US market down" messaging, file 02). Loop design into resilience,
  not just happy-path screens.

### Operations (customer ops / trading ops)
- Ops feels reliability and reconciliation pain **first** — they field the tickets when a trade
  looks wrong or money's "missing." Treat them as your **early-warning system** and design the
  **internal tooling / exception workflows** (reconciliation breaks, file 02) *with* them.
- Build the admin/back-office tools that let ops self-serve instead of escalating to engineering —
  scales both teams.

### Risk
- Risk owns the framework for what could hurt customers/the business/the licence. Engineering
  surfaces **technical and operational risk** in their language (likelihood × impact), and bakes
  **controls** into systems (segregation, limits, monitoring, reconciliation as a control).
- Incidents have a **risk dimension** — you inform Risk early (file 03).

### Compliance
- Compliance owns regulatory obligations (ASIC/AFSL, AML/CTF, client money, DDO, breach reporting —
  file 05-a). Engineering's job: **build compliance into the product** (KYC orchestration, audit
  trails, immutable ledger, monitoring) so it's *systemic*, not manual heroics — and flag when a
  change might have a regulatory implication **before** building it.
- **Breach reporting** is the sharp edge: an engineering incident can be a **reportable event**.
  Engineering doesn't decide reportability alone — you give Compliance accurate, timely facts and
  let them make the call. Knowing this boundary is a strong senior signal.

## 3. Creating alignment (the "non-technical stakeholders" skill)

- **Translate, don't jargon-dump.** Frame technical decisions in terms of **customer outcome,
  risk, cost, and time** — the currencies non-technical stakeholders actually trade in.
- **Make trade-offs explicit and shared.** Don't make the trade-off silently inside engineering;
  surface options so the *business* owns the decision with full information. (This is also how you
  avoid being blamed later.)
- **Disagree-and-commit** — argue hard, decide, then row together. Model it.
- **Build trust before you need it.** The reconciliation break at 4pm on settlement day is not the
  moment to be meeting your Compliance lead for the first time. Relationships are infrastructure —
  invest before the incident. (You did exactly this running ISO/SOC2 audits and GHCo/Kaplan
  liaison.)
- **Single source of truth + written decisions** (ADRs, file 04) so alignment survives turnover
  and satisfies auditors.

## 4. Where YOUR experience maps (this is a genuine edge — use it hard)

- **ISMS from nothing → ISO 27001 + SOC2, passed audits.** "I've *operationalised* compliance, not
  just complied — written the policies, run the audits, built the controls into the systems. I
  speak the auditor's language and the engineer's." That sentence is gold for this role.
- **GHCo / Kaplan liaison + audit participation** — direct regulator-adjacent stakeholder
  management; ISO 27001 was the *threshold requirement* for those deals, so you've lived
  "compliance as a business enabler, not a tax."
- **Enterprise RFPs with sales** — translating technical capability into stakeholder-winning
  language; cross-functional by definition.
- **M&A integration** — merged two security programmes and two orgs; the ultimate cross-functional,
  align-everyone-or-fail exercise.

## 5. The reframe that wins this whole section

> *"Most engineers see Risk and Compliance as drag. I've spent years on the other side of the
> table — running the audits, owning the ISMS, sitting with enterprise customers' risk teams — so I
> see them as *leverage*. Compliance done well is a moat and a sales asset, not a tax. I'd bring
> that relationship-first, build-it-into-the-system approach to FinCom from day one."*

---

## Likely questions & crisp answers

- *"How do you work with Risk and Compliance?"* → §1 + §5 — partners/co-owners, in early, build
  controls into systems, know the breach-reporting boundary; I've *run* the audit side.
- *"How do you say no to Product?"* → Never bare "no" — alternatives with cost/risk/time; protect
  a reliability slice objectively via error budgets; make the trade-off the business's informed
  call.
- *"A change might breach a regulation but Product wants it shipped — what do you do?"* → Surface it
  to Compliance early with facts, present compliant alternatives, don't let engineering unilaterally
  accept regulatory risk; find the path that gets the customer outcome *within* the constraint.
- *"How do you align technical and non-technical stakeholders?"* → §3 — translate into outcome/
  risk/cost/time, make trade-offs explicit and shared, disagree-and-commit, written decisions,
  trust built before the incident.
- *"Tell me about a hard cross-functional situation."* → ISMS/audit, M&A integration, or an RFP
  (file 09).

## Brush-up checklist
- [ ] "Partners not obstacles" + the translate-into-their-currency skill.
- [ ] The breach-reporting boundary (engineering informs, Compliance decides).
- [ ] Reconciliation/ops tooling as a cross-functional product built *with* ops.
- [ ] "Compliance is a moat, not a tax" — and your ISO/SOC2/audit evidence for it.
- [ ] "Build trust before you need it" framing.
