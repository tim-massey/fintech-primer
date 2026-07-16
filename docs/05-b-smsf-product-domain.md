# 05-b — SMSF Product Domain Knowledge (FinCom Super)

> **Your team's product.** File 05-a covers the brokerage (order → settlement → custody). This file
> covers **FinCom Super** — the self-managed super fund (SMSF) establishment + administration +
> investing product you're joining. An SMSF is not "an account with tax perks" — it's a **trust
> with its own legal identity, its own regulator relationship, and its own compliance regime that
> sits on top of the brokerage ledger.** Get the entity model right and everything else — multi-
> member allocation, dual tax phases, contribution caps, annual audit — falls out of it.

---

## 1. What an SMSF actually is (and why it's structurally different from a brokerage account)

- A **self-managed super fund** is a trust, regulated as a superannuation entity, whose **members
  are also its trustees** (or directors of a corporate trustee). Up to **6 members**. Contrast with
  industry/retail super: there, a professional trustee runs a fund for thousands of unrelated
  members; here, the members run it themselves — FinCom Super provides the establishment, admin,
  and investing tooling that makes that feasible for a lay trustee.
- **Individual trustees vs corporate trustee** — each member is a trustee personally, or a company
  (with each member as director) is the trustee. Corporate trustee is the more common/recommended
  structure (asset protection, cleaner member changes, single legal owner of record) and is the
  path most modern SMSF platforms steer customers toward.
- **Trust deed** — the fund's constitution; governs what the trustees can do. Establishing a fund
  means creating the deed, appointing trustees, getting the fund an **ABN and TFN**, registering
  an **Electronic Service Address (ESA)** for SuperStream, and electing to be a **regulated fund**
  with the ATO.
- **This sits on top of the brokerage, it doesn't replace it.** Once established, an SMSF still
  needs to buy/sell ASX and US securities — so FinCom Super is a compliance/administration/tax
  layer wrapped around the same trading engine as FinCom AUS/Wall St, plus a cash/bank account the
  fund holds directly.

## 2. The life of an SMSF (memorise this end to end — it's the SMSF analogue of file 05-a §1)

1. **Establishment** — trust deed executed, trustee structure chosen, ABN/TFN issued, fund elects
   to be regulated, bank account opened, ESA registered for SuperStream.
2. **Rollover in** — the member's existing super (from an industry/retail fund) is consolidated
   into the new SMSF via **SuperStream** (a mandated electronic data-and-payment standard —
   engineering-wise, this is FinCom Super's equivalent of a partner integration like DriveWealth/
   FinClear in file 02: async, third-party, must reconcile).
3. **Contributions** — ongoing employer SG, salary sacrifice, personal contributions flow in, also
   via SuperStream, against annual **caps** (§3).
4. **Investment** — trustees (via the app) invest fund assets per a documented **investment
   strategy** (diversification, liquidity, risk, ability to pay benefits, insurance considerations
   — a written, trustee-owned document the platform should help produce and revisit, not just a
   formality).
5. **Ongoing compliance monitoring** — sole purpose test, in-house asset test, related-party rules
   (§5) apply continuously, not just at audit time.
6. **Pension phase transition** — once a member meets a **condition of release** (retirement,
   age 65, etc.) they can move some/all of their balance into **pension phase**, up to their
   personal **Transfer Balance Cap**. This changes the fund's tax treatment (§4).
7. **Annual independent audit** — every SMSF, every year, without exception, by an
   **ASIC-registered SMSF auditor** independent of the accountant/administrator (§6).
8. **SMSF Annual Return (SAR)** — lodged with the **ATO**; combines income tax return, regulatory
   information, and member contribution reporting in one document.
9. **Benefit payment / death / wind-up** — lump sum or pension payments on retirement; on death,
   paid per **binding death benefit nominations** or trustee discretion, with different tax
   treatment for dependents vs non-dependents; wind-up requires a final audit, final return, full
   distribution/rollover of assets, and deregistration.

> The single most important domain insight for engineering: **an SMSF is one legal/tax entity
> containing multiple members with individually-tracked entitlements, potentially in different tax
> phases at the same time.** Treating it as "one account" the way a brokerage account is one
> account is the classic naïve-engineer error here — the brokerage ledger model from file 01
> needs an extra allocation layer on top.

## 3. Contributions & caps (the trickiest ongoing ledger problem)

- **Concessional (before-tax)** — employer SG, salary sacrifice, personal deductible contributions.
  Taxed at **15%** inside the fund. Annual cap **$30,000** (2024–25/2025–26, periodically indexed
  — verify current figure, don't quote it as gospel in the room).
- **Non-concessional (after-tax)** — cap **$120,000/yr**, with a **bring-forward rule** letting
  under-75s bring forward up to 3 years' cap (**$360,000**) in one hit. Gated by the member's
  **Total Super Balance (TSB)** — above certain TSB thresholds, non-concessional and bring-forward
  eligibility shrinks or disappears entirely.
- **Catch-up concessional contributions** — unused concessional cap can be carried forward 5 years
  if TSB is under $500k, letting members "catch up" in a high-income year.
- **Excess contributions** — breach a cap and the excess is taxed punitively and/or must be
  withdrawn; this is a real failure mode a platform must help members avoid, not just report after
  the fact.
- **Div 293** — an extra 15% tax on concessional contributions for very high income earners — a
  detail worth knowing exists, not depth.
- Engineering wrinkle: caps are **per-member, per-financial-year, across *all* the member's super
  funds** — not just this SMSF. A member could have another fund elsewhere. Cap tracking is
  necessarily imperfect from FinCom Super's view alone and leans on ATO-reported data
  reconciliation, similar in spirit to file 02's reconciliation-against-partner-truth pattern.

## 4. Multi-member fund accounting — the SMSF-specific ledger wrinkle

- The fund is **one trust and one tax entity**, but earnings, tax, and expenses must be allocated
  down to **individual member balances**. This is a sub-ledger-per-member-within-one-fund pattern
  that doesn't exist in the single-owner brokerage account model.
- **Segregated vs unsegregated assets** — segregated: specific assets are earmarked to specific
  members (clean, but operationally heavier at trade time). Unsegregated (pooled): all members
  share the same asset pool, and returns/tax are apportioned by balance — this requires an
  **actuarial certificate** each year if any member is in pension phase, to determine the
  proportion of fund earnings that are tax-exempt.
- **Accumulation phase vs pension phase, in the same fund, simultaneously** — accumulation-phase
  earnings are taxed at 15% (10% effective on longer-held capital gains via the CGT discount);
  pension-phase earnings are **tax-exempt** up to the member's Transfer Balance Cap
  (**Exempt Current Pension Income / ECPI**). Two members in one fund can be in different phases
  at the same time, meaning the *same trade* can have different tax consequences depending on
  whose sub-ledger it's allocated to.
- This is the SMSF analogue of file 05-a's "cash has multiple states" and "FX is a rate-stamped
  ledger event" insights: **tax phase is a first-class, per-member, time-varying ledger dimension**,
  and getting it wrong doesn't just mis-state a balance, it mis-states a *tax return*.

## 5. Compliance rules the platform must actively enforce/monitor

- **Sole purpose test** — the fund must exist solely to provide retirement (or death) benefits to
  members. No personal use of fund assets, no early access dressed up as something else. Breach
  of this is the SMSF equivalent of a client-money breach in file 05-a — existential, not technical.
- **In-house asset test** — investments in, or loans to, related parties of the fund are capped at
  **5% of total fund assets**. A platform handling related-party-adjacent transactions needs to be
  able to compute and flag this ratio continuously, not just at audit time.
- **Related-party / arm's-length rules** — acquiring assets *from* related parties is generally
  **banned**, with narrow exceptions (listed securities at market price, business real property,
  in-house assets within the 5% limit). All dealings with related parties must be on commercial,
  arm's-length terms.
- **Borrowing restrictions / LRBA** — SMSFs generally can't borrow, except via a **Limited
  Recourse Borrowing Arrangement**: a loan to acquire a single asset, held in a separate bare
  trust, where the lender's recourse is limited to that one asset (can't touch the rest of the
  fund). Complex, high-scrutiny, usually property — good to know exists even if FinCom Super's
  scope is securities-only.
- **Residency test** — the fund must have **central management and control in Australia** and
  satisfy an active-member test to remain a complying fund. Members moving overseas long-term is a
  real compliance trigger.
- **Consequence of getting any of this wrong: the fund can be deemed "non-complying."** A
  non-complying fund is taxed at the **top marginal rate (45%) on the fund's entire asset value**,
  not just the breach. That's the SMSF equivalent of file 05-a's "reportable breach" stakes, except
  the financial blast radius lands directly on the customer's retirement savings — a very sharp
  incentive for the compliance-monitoring parts of this product to be right.

## 6. Regulatory & institutional landscape (know who does what)

- **ATO** — the *primary regulator* for SMSFs (unlike APRA, which regulates industry/retail
  funds). Registration, the annual SAR, contravention reports, and compliance enforcement all run
  through the ATO. This is a structural difference from file 05-a's ASIC-centric brokerage
  regulation worth stating explicitly in the room.
- **ASIC** — regulates SMSF *advice* (advisers need an AFSL to recommend setting up or running an
  SMSF) and **registers/oversees SMSF auditors**. ASIC doesn't regulate the fund itself.
- **SIS Act / SIS Regulations** (Superannuation Industry (Supervision) Act 1993) — the legislative
  bedrock for everything in §5, the SMSF equivalent of knowing ASX/CHESS rules exist in file 05-a.
- **Independent SMSF auditor** — mandatory, annual, external, and *independent of whoever prepared
  the fund's financials* (can't be the same firm doing the admin, by law). This is a third-party
  relationship your systems need to produce clean, reconciled, auditable data for every year — a
  recurring, high-stakes "partner integration" even though the auditor isn't a system you call.
- **Transfer Balance Cap (TBC)** — a personal, indexed cap (~$1.9M–$2M depending on the FY;
  indexes over time — verify current figure) tracked **at the individual member level across all
  of their super funds**, not just this one. Engineering wrinkle: FinCom Super can't always know a
  member's true TBC usage from its own data alone if they have pension interests elsewhere — this
  is tracked centrally by the ATO's Transfer Balance Account Report system, and funds report into
  it, they don't own the source of truth.

## 7. Why this domain shapes engineering (the synthesis — say this)

> *"A brokerage account is one owner, one balance, one tax treatment. An SMSF is a trust with up
> to six members, each with their own contribution caps, their own tax phase, and their own
> Transfer Balance Cap tracked partly outside the fund entirely. The ledger needs a per-member
> allocation layer on top of the trade ledger, tax calculations depend on a per-member,
> time-varying phase flag, and several compliance rules — in-house assets, related-party dealing,
> sole purpose — have to be monitored continuously because a breach doesn't just cost a fine, it
> can flip the whole fund to 45% tax. And once a year, everything has to be reconstructable and
> clean enough to survive an independent statutory audit. Get the member/entity model right and
> the rest of the product follows; get it wrong and you've mis-stated someone's retirement tax
> return, not just a balance."*

## 8. Fastest way to actually *get* it

- **Read the ATO's own SMSF guidance** ("Setting up an SMSF," "Investment strategy," "In-house
  assets," "SMSF Annual Return") — written at exactly the right altitude, and it's the source of
  truth your compliance logic ultimately has to match.
- **MoneySmart's SMSF pages** (ASIC's consumer site) — good for the plain-English member-facing
  framing, useful for understanding what FinCom Super's UI is trying to communicate to trustees who
  are not accountants.
- **Ask your new team directly**: which parts of the compliance checks (§5) are automated today vs
  manual/administrator-reviewed, how SuperStream integration is architected, whether assets are
  segregated or pooled by default, and how the annual audit data package gets assembled. These are
  the fastest way to convert this file from theory into "how FinCom Super actually works."

---

## Onboarding questions & talking points

- *"How is an SMSF's ledger different from a brokerage account's?"* → Per-member allocation layer,
  dual tax phase (accumulation vs pension/ECPI) within one fund, segregated vs unsegregated asset
  tracking.
- *"What's the compliance stake if something goes wrong?"* → Non-complying determination → 45% tax
  on the entire fund, not just the breach — far sharper than a typical bug.
- *"Who's the regulator?"* → ATO for the fund (registration, SAR, contraventions); ASIC for advice
  and auditor registration — different from the brokerage's ASIC/AFSL-centric world in file 05-a.
- *"What's the recurring third-party dependency unique to this product?"* → SuperStream (rollovers
  and contributions) and the independent annual SMSF audit — both need clean, reconciled,
  auditable data flowing out of the platform.
- *"What ties this back to the brokerage engine?"* → Trades still execute through the same
  order/settlement/custody pipeline as file 05-a — FinCom Super is the compliance and multi-member
  administration layer wrapped around it, not a separate trading stack.

## Brush-up checklist
- [ ] Can narrate the life of an SMSF end-to-end, in order, on a whiteboard.
- [ ] Individual vs corporate trustee; trust deed; ABN/TFN/ESA at establishment.
- [ ] Concessional vs non-concessional contributions, caps, bring-forward, TSB gating.
- [ ] Segregated vs unsegregated assets; ECPI/actuarial certificate; accumulation vs pension phase
      taxed differently *within the same fund*.
- [ ] Sole purpose test, in-house asset test (5%), related-party/arm's-length rules, LRBA — and
      that breaching them risks non-complying status (45% tax on the whole fund).
- [ ] ATO = primary regulator/SAR; ASIC = advice + auditor registration; independent annual audit
      is mandatory and separate from the fund's administrator.
- [ ] Transfer Balance Cap is tracked per-member across *all* their funds, not just this one.
- [ ] Have read the ATO's SMSF guidance pages and know which compliance checks FinCom Super
      automates today (ask the team — don't assume).
