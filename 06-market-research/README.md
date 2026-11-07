# Market Value — Algeria

**Scope:** Algerian independent trainers and small training academies selling their own courses online, managing learner operations themselves, and **not already using a dedicated course or learning-community platform**.  
**Last updated:** 2026-11-07  
**FX assumption:** **$1 = 239 DA**, using the user's requested parallel-market conversion rate. This is a modelling rate, not an official bank rate.

## Executive summary

There is no reliable public national count of Algerian independent online trainers and small academies that meet every ICP condition. We therefore separate:

1. The **broad online-education industry value** (a context benchmark, not our SaaS TAM).
2. A **narrow, provisional SaaS revenue model** using accredited private vocational centres as an imperfect institutional proxy.
3. The independent-trainer segment, whose national count remains unknown.

### Broad online-education market benchmark

6Wresearch estimates Algeria's broad online-education market at **USD 380 million in 2025** and forecasts USD 530 million by 2032. At the requested rate:

- **USD 380M × 239 = 90.82 billion DA** (2025 estimate).
- **USD 530M × 239 = 126.67 billion DA** (2032 forecast).

Source: [6Wresearch — Algeria Online Education Market](https://www.6wresearch.com/industry-report/algeria-online-education-market-outlook).

**Critical scope warning:** This is a third-party estimate of the broad online-education market. It is not revenue earned only by independent Algerian course creators, and it is not the market size for our B2B SaaS. The report's scope includes components/software and learning types. Treat it as background context only; do not present 90.82B DA as our addressable market.

## 1. Public count evidence for a narrower proxy

A public GeoAlgeria dataset sourced from MFEP/Takwin has been indexed with different snapshots/counts:

- **754 accredited private centres** in one dataset listing.
- **723 accredited private centres** in a later/current listing.
- **1,963 total establishments** in one listing, including public and other establishment types.

The count discrepancy (723–754) may reflect dataset revisions or snapshots. Use **723–754** as the visible range until the underlying source snapshot is reconciled.

Sources:
- [GeoAlgeria dataset on npm](https://www.npmjs.com/package/@geoalgeria/formation-professionnelle)
- [GeoAlgeria dataset documentation](https://geoalgeria.com/ar/data/docs/formation-professionnelle)
- [Ministry of Vocational Training and Education statistics page](https://mvet.gov.dz/en/ministry-of-vocational-training-and-education/)

The Ministry website separately displays **1,613 training institutions**, but the page does not provide enough detail to reconcile its definition and date with the GeoAlgeria/Takwin dataset. Do not combine these counts.

**This proxy is not the ICP count:** some private centres may not sell online courses; some may use a dedicated platform and must be excluded; independent trainers are not included in the centre register.

## 2. Provisional addressable-centre scenarios

Starting proxy: **723–754 accredited private centres**.

| Scenario | Assumed share that sells courses online and has no dedicated platform | Potentially eligible centres (scenario) |
|---|---:|---:|
| Low | 10% | **72–75** |
| Base | 20% | **145–151** |
| High | 30% | **217–226** |

The 10% / 20% / 30% qualification rates are **assumptions**, not measured market penetration. They must be replaced with evidence from interviews and a larger lead sample.

Independent solo trainers and unaccredited creators are not counted. The total national ICP remains unknown and could be larger.

## 3. Modelled SaaS subscription market value

This section estimates possible subscription revenue from the proxy-centre subset. It is not current market revenue or a forecast.

Assumed monthly SaaS prices:
- Low: **3,000 DA = USD 12.55**
- Base: **5,000 DA = USD 20.92**
- High: **8,000 DA = USD 33.47**

| Scenario | Eligible centres | Price/month | Potential MRR (DA) | Potential MRR (USD) | Annual value (DA) | Annual value (USD) |
|---|---:|---:|---:|---:|---:|---:|
| Low | 72–75 | 3,000 DA | **216,000–225,000** | **$904–$941** | **2.592M–2.700M** | **$10,845–$11,297** |
| Base | 145–151 | 5,000 DA | **725,000–755,000** | **$3,033–$3,159** | **8.700M–9.060M** | **$36,402–$37,908** |
| High | 217–226 | 8,000 DA | **1.736M–1.808M** | **$7,263–$7,565** | **20.832M–21.696M** | **$87,163–$90,778** |

Formulas:
- MRR = assumed eligible customers × assumed monthly price.
- Annual recurring value = MRR × 12.
- USD = DA ÷ 239.

**Base planning case:** approximately **725,000–755,000 DA MRR ($3,033–$3,159)** or **8.70M–9.06M DA annually ($36,402–$37,908)** across 145–151 assumed eligible accredited centres.

This is only a sensitivity model. It excludes independent trainers and does not prove that these centres fit, need a solution, or will pay.

## 4. Early customer-count revenue scenarios

At the assumed base price of **5,000 DA/month (USD 20.92)**:

| Paying customers | MRR (DA) | MRR (USD) | Annual recurring revenue (DA) | Annual recurring revenue (USD) |
|---:|---:|---:|---:|---:|
| 10 | **50,000** | **$209** | **600,000** | **$2,510** |
| 25 | **125,000** | **$523** | **1,500,000** | **$6,276** |
| 50 | **250,000** | **$1,046** | **3,000,000** | **$12,552** |

Assumes 12 months of subscription per customer; excludes churn, discounts, taxes, payment fees, hosting, support and acquisition costs.

## 5. What remains unknown

| Metric | Status |
|---|---|
| Broad online-education market value | Third-party estimate: USD 380M (2025), converted to 90.82B DA; scope is broader than our ICP |
| Accredited private-centre proxy | 723–754 across public dataset snapshots; count needs reconciliation |
| Centres that sell their own courses online | Unknown |
| Those without a dedicated course/community platform | Unknown |
| Independent trainers selling online without a dedicated platform | Unknown |
| 10% / 20% / 30% qualification shares | Assumptions only |
| 3,000 / 5,000 / 8,000 DA SaaS prices | Assumptions; willingness-to-pay not validated |
| True national ICP TAM / SAM | **Unknown** |
| Paid demand | **Not validated** |

## 6. Evidence required next

For each qualified discovery conversation, record:
1. Whether they sell their own courses online.
2. Whether they already use a dedicated course/community platform (if yes, exclude).
3. Business type: solo trainer, small academy or accredited centre.
4. Active learners and courses.
5. Current tools and the actual learner/payment/access workflow.
6. Time spent, errors, disputes and consequences.
7. Existing spend on tools or administration.
8. Willingness to pay, tested only after a concrete problem is established.

After 10–15 qualified conversations, use the observed segment mix and workflow evidence to revise the model. Do not turn a small convenience sample into a national prevalence estimate.
