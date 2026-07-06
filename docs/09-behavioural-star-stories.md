# 09 — Behavioural / STAR Story Bank

> Your **evidence bank.** The behavioural round is where the role is won or lost for a leadership
> hire. The good news: FinCom's 2-year success criteria read like your CV (file 06). The work here
> is to pre-build **8–10 tight STAR stories** so you're never groping for an example, and each one
> maps to multiple JD themes.
>
> **STAR = Situation, Task, Action, Result.** Keep it ~2 minutes: 15s situation, 15s task, 60–75s
> *your* actions (use "I", not "we"), 20s quantified result + reflection. Most candidates ramble
> the situation and rush the result — do the opposite.

---

## The coverage matrix (which story for which prompt)

| JD theme | Primary story | Backup |
|---|---|---|
| Built/led a team from scratch | Red Marker eng function from zero | hardtofind 5x growth |
| Developed engineers into leaders | *(pick a real person — prepare the arc)* | offshore unit lead |
| Reliability / scaling a customer system | hardtofind Black Friday | Red Marker multi-region |
| Incident management | *(a real prod incident you ran)* | SOC2/uptime obligations |
| Architecture / technical direction | Red Marker API-first re-platform | IntelligenceBank K8s unify |
| Third-party integrations / resilience | Red Marker (Seismic/Adobe/MS) | AI Gateway |
| Cross-functional / Risk & Compliance | ISMS → ISO 27001/SOC2 + audits | enterprise RFPs |
| Hard trade-off / imperfect info | M&A technical due diligence | re-platform sequencing |
| Conflict / influencing without authority | *(prepare one)* | compliance vs product |
| Leading through change/ambiguity | IntelligenceBank acquisition integration | founder exit at Red Marker |
| Failure / what you'd do differently | *(prepare one honest one)* | — |

> Gaps to fill with a *real* memory before the interview: the **specific person you grew**, a
> **specific incident you commanded**, a **conflict you navigated**, and an **honest failure.**
> These four are the most commonly asked and the most powerful when concrete. Don't wing them.

---

## Core stories (drafted — tighten in your own voice)

### 1. Built an engineering function from nothing → acquisition (Red Marker)
- **S:** Joined Red Marker as sole engineering leader after the founding team departed; early-stage
  product, shaky codebase, no engineering culture, no process.
- **T:** Stabilise it, build a real team and engineering function, and get the platform to a state
  that could scale and survive due diligence.
- **A:** Took over technical leadership end-to-end; stabilised the codebase; rebuilt as a
  multi-tenant API-first platform; established incident management, on-call, delivery practices;
  built the ISMS and got ISO 27001 certified; hired and grew engineers into domain owners; ran the
  technical due diligence myself.
- **R:** Platform scaled into FinTech/LegalTech with enterprise integrations (Seismic, Adobe,
  Atlassian, MS); ISO 27001 unlocked GHCo/Kaplan deals; **acquired by IntelligenceBank in 2024.**
- **Maps to:** team-building, ownership culture, architecture, compliance, the *entire* 2-year plan.

### 2. Reliability through peak (hardtofind Black Friday)
- **S:** Brought an ecommerce marketplace in-house from an agency; no DevOps practice, no
  observability, peak season looming.
- **T:** Make the platform survive Black Friday/Christmas peak without incident, with a team I was
  still building.
- **A:** Built a real-time observability stack (StatsD/Graphite/Grafana) for live health;
  introduced TDD, CI/CD, Puppet IaC; capacity-planned for peak; rebuilt the checkout and replaced
  the product-search backend (the two bottlenecks).
- **R:** Held through Black Friday and Christmas **without incident**; conversion improved via the
  A/B framework engineers could use self-serve.
- **Maps to:** reliability/observability (file 03), delivery practices (file 07), scaling (file 04).
- **Bridge to FinCom:** "Predictable peak load = market open. Same discipline, higher stakes."

### 3. Architecture re-platform without a big bang (Red Marker)
- **S:** Founder-built prototype; monolithic, single-tenant, couldn't support the integrations or
  regions the business needed to grow.
- **T:** Modernise to a scalable, multi-tenant, API-first, multi-region platform — *without*
  stopping delivery or a risky rewrite.
- **A:** Incremental strangler-fig approach; carved bounded contexts; API-first so partners could
  integrate; re-engineered for multi-region (US/EMEA); sequenced the migration to keep shipping.
- **R:** Unlocked enterprise integrations and international expansion that "weren't possible
  before"; clean foundation that survived acquisition due diligence.
- **Maps to:** architecture & standards (file 04), migrations (file 01).

### 4. Cross-functional / compliance as enabler (ISMS → ISO 27001 + SOC2)
- **S:** Enterprise deals (GHCo, Kaplan) blocked on security certification Red Marker didn't have.
- **T:** Stand up a security/compliance programme from nothing and pass audit, while still shipping.
- **A:** Built the ISMS — wrote policies, built controls *into* the systems, ran the audits,
  partnered directly with customers' risk teams; later merged two programmes (ISO 27001 + SOC2)
  into one audited ISMS post-acquisition.
- **R:** Certified; **certification was the threshold that unlocked the GHCo/Kaplan deals** —
  compliance as a revenue enabler, not a tax.
- **Maps to:** Risk/Compliance partnership (file 08) — your differentiator for a regulated fintech.

### 5. Leading through change & ambiguity (IntelligenceBank M&A integration)
- **S:** Post-acquisition: two orgs, two K8s environments, multiple AWS accounts, two security
  programmes, anxious people, imperfect information.
- **T:** Integrate the technology and teams, keep shipping, and **keep the key people.**
- **A:** Unified onto one K8s environment, consolidated AWS, merged the security programmes into
  one audited ISMS, cut SaaS sprawl/licensing; communicated transparently through the uncertainty;
  protected and grew the engineers who mattered.
- **R:** **Zero attrition of key people** ("harder than it sounds"); lower infra + licensing cost;
  faster, more consistent deploys; merged ISMS passed audit.
- **Maps to:** change leadership, retention (file 06), platform consolidation (file 04), the JD's
  "fast-moving environments… imperfect information."

### 6. Hard technical trade-off under imperfect information (M&A due diligence)
- **S:** Running technical due diligence for the IntelligenceBank acquisition — limited time,
  incomplete information, high stakes.
- **T:** Assess technical/security risk honestly and make a defensible recommendation.
- **A:** *(Fill with specifics:)* prioritised the risks that actually mattered (security, scaling,
  key-person, debt), separated fatal from fixable, documented assumptions, gave a clear
  recommendation with caveats.
- **R:** Deal closed in 2024; integration proceeded on the basis of that assessment.
- **Maps to:** technical judgement, "imperfect information," decision-making.

---

## Stories to PREPARE (don't improvise these — write them before the interview)

- **7. Grew a specific IC into a leader** — name, starting point, what you delegated/coached/
  sponsored, where they are now. (JD's loudest ask.)
- **8. An incident you personally commanded** — the SEV, your role as IC, mitigate-first, comms,
  postmortem, what systemically changed. (Shows file 03 is lived, not theory.)
- **9. A conflict / influencing without authority** — disagreed with a peer/exec, how you found
  alignment (data, customer outcome, disagree-and-commit). (JD: "alignment across stakeholders.")
- **10. A genuine failure** — something that went wrong, *your* part in it (own it, don't deflect),
  what you changed. Interviewers trust candidates who can do this; they distrust the "my weakness is
  perfectionism" dodge.

---

## Delivery tips
- **"I" not "we"** — they're assessing *you*. Credit the team in the result, own the actions.
- **Quantify** — headcount, scale, % cost, uptime, "zero attrition," "without incident," deal value.
- **Land the result + reflection** — what happened *and* what you learned/would do differently.
- **Pre-map, don't memorise** — know the beats; speaking them fresh beats reciting.
- **Pause and pick** — when asked, take a beat and choose the *best-fitting* story from the matrix
  rather than launching into the first one that comes to mind.
- **Bridge to FinCom** — end the big ones with one sentence connecting it to FinCom's context.

## Brush-up checklist
- [ ] 6 core stories tight to ~2 min, in "I" voice, quantified.
- [ ] 4 prepared stories written (person grown, incident, conflict, failure).
- [ ] Coverage matrix internalised — can pick the right story per prompt instantly.
- [ ] Each big story has a one-line FinCom bridge.
