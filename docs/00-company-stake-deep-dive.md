
# 00 — FinCom: Company & Product Deep Dive

> Goal: walk in able to describe *what FinCom actually is, how it makes money, how a trade
> physically works, who the partners are, and what keeps the CTO up at night* — without
> reading from notes. This is the foundation every technical answer should be grounded in.

---

## The business in one breath

FinCom is an **Australian retail investing platform** that gives everyday investors access to
both **ASX (Australian)** and **US (Wall St)** equities and ETFs, plus an **SMSF (self-managed
super)** product (FinCom Super) and a premium **FinCom Black** tier. ~**750,000+ customers** and
**A$8B+ under administration**. Sydney HQ, hybrid (3 days in office).

It is a **regulated financial services business**, not just an app. That single fact shapes
everything: money movement, identity, custody, market data, clearing, settlement, audit, and
the regulators sitting behind all of it.

## How it makes money (know this — it frames every prioritisation question)

- **Brokerage fees** on trades (flat fee per trade tiers).
- **FX spread** on AUD↔USD conversions for US trading (a meaningful revenue line — every US
  trade and funding event crosses currency).
- **Subscriptions** — FinCom Black (premium tier) and **FinCom Super** SMSF annual fees
  (~$990/yr standard, ~$2,490 "Plus").
- **Interest** on uninvested cash balances (typical broker economics).

> Why an engineer cares: revenue is **per-transaction and per-FX-event**, so *reliability of the
> trade and money-movement path is directly revenue and trust*. Downtime during market hours, a
> mispriced FX conversion, or a ledger discrepancy isn't a UX bug — it's lost money and a
> potential regulatory/reportable event.

## The product surface

- **FinCom AUS** — ASX shares & ETFs, **CHESS-sponsored** (you own shares under your own HIN).
- **FinCom Wall St** — US shares & ETFs (incl. fractional), via a US broker-dealer.
- **FinCom Super** — SMSF establishment + admin + investing wrapper.
- **FinCom Black** — premium tier (lower fees, extras).
- Apps: iOS, Android, web. So you're reasoning about **mobile + web clients over a shared API**.

---

## The partner / regulatory architecture (memorise this — it's the system diagram)

FinCom is largely an **orchestration + experience layer** on top of regulated execution
partners. This is the most important technical context in the whole interview, and it's the
source of the "API resilience / reconciliation" theme in `topics.md`.

### Australian equities (FinCom AUS)
- **Execution:** **FinClear Execution Ltd** (ASX Market Participant, AFSL 246842).
- **Clearing & settlement:** **FinClear Pty Ltd** (AFSL 481017).
- **Model:** **CHESS-sponsored** — each customer gets their **own HIN (Holder Identification
  Number)** and legally owns the shares in their own name. FinClear's **API broking platform**
  provides account establishment, order management, market/company data, and **CHESS access**.
- Contrast: many competitors (Pearler, Raiz, Stockspot, SixPark) use **OpenMarkets**;
  FinCom chose **FinClear**.

### US equities (FinCom Wall St)
- **Execution, clearing, settlement, custody, cashiering:** **DriveWealth LLC** — a US
  broker-dealer regulated by the **SEC** and **FINRA**.
- Supports **fractional shares** (DriveWealth's core capability).

### Money movement & identity
- **Airwallex** — non-cash payment / FX-related facilities.
- **KYC / AML / identity verification:** **Trulioo, Sumsub, Onfido**.

### What this means architecturally
- FinCom's own systems handle: **client apps, the API/BFF layer, the user ledger / cash &
  position bookkeeping, FX, onboarding/KYC orchestration, order routing to partners, and
  reconciliation against partner systems.**
- The **hard correctness problem** is keeping FinCom's internal ledger **in agreement with**
  FinClear (CHESS) and DriveWealth, across two markets, two currencies, async settlement, and
  partner outages. *This is the system you should be itching to talk about.*

```
                ┌────────────────────────────┐
 iOS / Android  │  FinCom clients             │
  / Web ───────▶│  (mobile + web)            │
                └──────────────┬─────────────┘
                               │ API / BFF
                ┌──────────────▼─────────────┐
                │  FinCom core services       │
                │  • onboarding / KYC orch.  │──▶ Trulioo / Sumsub / Onfido
                │  • cash & FX               │──▶ Airwallex
                │  • internal ledger         │
                │  • order management        │
                │  • reconciliation engine   │
                └───────┬───────────┬────────┘
                        │           │
              AUS route │           │ US route
                        ▼           ▼
                 FinClear        DriveWealth
              (CHESS / ASX)    (SEC/FINRA, US mkt)
                        │           │
                        ▼           ▼
                  Settlement /   Settlement /
                  custody (HIN)  custody (US)
```

---

## Regulatory frame (enough to speak the language)

- **ASIC** — Australian Securities and Investments Commission, the conduct regulator. FinCom
  operates under an **AFSL (Australian Financial Services Licence)**.
- **CHESS** — ASX's Clearing House Electronic Subregister System; the registry/settlement
  system for ASX holdings. **HIN** = the per-investor holder ID under CHESS sponsorship.
- **T+2 settlement** — ASX equities settle **two business days** after trade (US also T+1 since
  2024). So *trade time ≠ settlement time*; your ledger must model "pending settlement".
- **Best execution**, **client money handling rules**, **AML/CTF (AUSTRAC)**, **design &
  distribution obligations (DDO)**, **breach reporting** — you don't need depth, but knowing
  these terms exist and that engineering decisions can trigger them is the senior signal.
- **CHESS replacement** — ASX has a long-running, much-delayed programme to replace the legacy
  CHESS system. Worth a sentence: integration partners insulate FinCom somewhat, but it's a
  systemic change worth being aware of.

> Senior framing line: *"In a regulated broker, a lot of what looks like a product decision is
> actually a licensing or client-money decision. The engineering value isn't just shipping — it's
> shipping in a way that keeps the licence clean and the ledger provable."*

---

## Competitive landscape (one line each)

- **CommSec / CMC / nabtrade** — incumbent bank-backed brokers; trusted, clunkier UX.
- **Superhero** — direct FinCom competitor (low-cost AUS + US).
- **Betashares Direct, Pearler, Raiz, Spaceship** — various low-cost / micro-investing angles.
- **FinCom's edge:** UX, CHESS-sponsored ownership, dual-market (ASX + US) in one app, SMSF.

## Known unknowns (turn these into questions — see file 11)

- **FinCom's internal tech stack is not public.** Don't pretend to know it. *Ask.* (Language(s),
  cloud, datastore-for-ledger, monolith vs services, mobile native vs cross-platform.)
- Team size / squad structure / who this lead reports to (the JD title vs scope mismatch —
  see `requirements-analysis.md` red flag).
- Build-vs-partner philosophy going forward (will they ever bring clearing in-house? unlikely,
  but the *integration strategy* is a real topic).

## Credibility one-liners to drop naturally

- "Because you're CHESS-sponsored via FinClear, customers hold under their own HIN — so your
  internal ledger is really a *mirror* you have to keep reconciled against the registry, not the
  source of truth for ownership."
- "Two markets, two settlement regimes, an FX leg in the middle — the interesting correctness
  surface is reconciliation, not the happy-path trade."
- "Revenue is per-trade and per-FX-event, so reliability during market hours is a P&L metric."

## Sources
- [FinCom's Partners | FinCom Support](https://hellofincom.com/au/support/about-fincom/regulatory-and-partners/26007222219033)
- [FinCom Taps FinClear for Trading Execution & Clearing](https://finclear.com.au/fincom-taps-finclear-for-trading-execution-and-clearing/)
- [CHESS-sponsored brokerage for ASX investing | FinCom](https://hellofincom.com/au/invest/aus/chess)
- [What is CHESS? | FinCom](https://hellofincom.com/au/blog/fincom-academy/what-is-chess)
- [Financial Services Guide | FinCom](https://hellofincom.com/au/legal/financial-services-guide)
- [FinCom (platform) — Wikipedia](https://en.wikipedia.org/wiki/FinCom_(platform))
