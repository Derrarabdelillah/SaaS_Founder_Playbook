# Market Value — Algeria

**Scope:** Algerian independent trainers and small academies selling their own courses online, managing learner operations themselves, and **not already using a dedicated course or learning-community platform**.  
**Last updated:** 2026-11-07  
**FX assumption:** **$1 = 239 DA**, using the user's requested parallel-market conversion rate. This is a calculation assumption, not an official bank exchange rate.

## Executive estimate

There is not currently a reliable public count of Algerian independent online trainers and small academies that meet every ICP condition. Therefore, a precise nationwide TAM cannot honestly be stated yet.

The most usable public count found is **754 accredited private vocational-training centres** in a dataset sourced from the Ministry of Vocational Training and Education's Takwin data. This is a proxy population, not a count of online course sellers and not a count of ICP-qualified buyers. It excludes independent trainers who are not registered as accredited centres, while many of the 754 centres may not sell online courses or may already use a dedicated platform.

For a first numerical planning model, this report applies explicit **10% / 20% / 30% qualification scenarios** to those 754 private centres, then applies assumed SaaS subscription prices. These percentages are assumptions to test, not observed adoption rates.

**Institutional-centre scenario range:** approximately **75–226 potentially eligible centres**.  
**Base planning case:** approximately **151 centres**.  
This is a scenario for the accredited-centre subset only. The total market including independent trainers remains unknown and could be larger.

## 1. Public market-count evidence

| Evidence | Count | How to interpret it |
|---|---:|---|
| Accredited private vocational-training centres | **754** | Public dataset sourced from MFEP / Takwin; useful as an institutional proxy, not all are online sellers or ICP-qualified |
| All vocational-training establishments in the same dataset | **1,963** | Includes public and private establishment types; do not use as the private-centre ICP denominator |
| Training institutions shown on the Ministry website | **1,613** | Official ministry headline statistic; definition/date is not sufficiently detailed on the page to reconcile directly with the 1,963 dataset count |

Sources:
- GeoAlgeria dataset documentation, which states 1,963 establishments and breaks out 754 accredited private centres, sourced from MFEP via Takwin: https://www.npmjs.com/package/@geoalgeria/formation-professionnelle
- GeoAlgeria dataset overview: https://geoalgeria.com/ar/data/docs/formation-professionnelle
- Ministry of Vocational Training and Education statistics page: https://mvet.gov.dz/en/ministry-of-vocational-training-and-education/

**Important:** These are vocational-training establishment counts. They are not a verified count of independent online course sellers. The official ministry page's 1,613 headline and the dataset's 1,963 total have different/unclear definitions or snapshots; they should not be silently combined.

## 2. Addressable-centre scenarios

Starting denominator: **754 accredited private centres**.

| Scenario | Assumed share meeting online-sales + no-dedicated-platform ICP | Estimated eligible centres |
|---|---:|---:|
| Low | 10% | **75** |
| Base | 20% | **151** |
| High | 30% | **226** |

Formula: 754 × assumed qualification share, rounded to the nearest whole centre.

The qualification shares are **assumptions only**. We do not yet have a representative survey proving that 10%, 20% or 30% of private centres sell courses online without an existing dedicated platform.

Independent solo trainers and unaccredited course creators are not included because no reliable national register/count was found. Do not treat 75–226 as the total ICP count.

## 3. Estimated SaaS market value

The product's market value here means potential **SaaS subscription revenue**, not the value of all courses sold by Algerian educators and not the wider online-education industry.

Monthly subscription price assumptions:
- Low: **3,000 DA/month** = **$12.55/month**
- Base: **5,000 DA/month** = **$20.92/month**
- High: **8,000 DA/month** = **$33.47/month**

These are pricing scenarios for modelling only. They are not validated competitor prices or confirmed willingness-to-pay. The interviews must test whether buyers would pay and at what price.

| Scenario | Eligible centres (assumed) | Monthly price (assumed) | Potential MRR (DA) | Potential MRR (USD) | Annual value (DA) | Annual value (USD) |
|---|---:|---:|---:|---:|---:|---:|
| Low | 75 | 3,000 DA | **225,000 DA** | **$941** | **2,700,000 DA** | **$11,297** |
| Base | 151 | 5,000 DA | **755,000 DA** | **$3,159** | **9,060,000 DA** | **$37,908** |
| High | 226 | 8,000 DA | **1,808,000 DA** | **$7,565** | **21,696,000 DA** | **$90,778** |

Formula:
- Potential MRR = eligible centres × assumed monthly subscription.
- Annual value = potential MRR × 12.
- USD value = DA value ÷ 239.

**Interpretation:** The base planning scenario is about **755,000 DA/month ($3,159/month)** or **9.06M DA/year ($37,908/year)** across the assumed 151-centre subset. This is not a forecast, current market revenue, or proof that 151 buyers exist. It is a sensitivity model built from an imperfect public proxy.

## 4. Initial obtainable revenue scenarios

These are founder execution targets, not estimates of current market share.

At the base assumed price of **5,000 DA/month ($20.92)**:

| Paying customers | MRR (DA) | MRR (USD) | Annual recurring revenue (DA) | Annual recurring revenue (USD) |
|---:|---:|---:|---:|---:|
| 10 | **50,000 DA** | **$209** | **600,000 DA** | **$2,510** |
| 25 | **125,000 DA** | **$523** | **1,500,000 DA** | **$6,276** |
| 50 | **250,000 DA** | **$1,046** | **3,000,000 DA** | **$12,552** |

These figures assume every customer remains subscribed for 12 months and exclude churn, discounts, taxes, payment fees, hosting, support and acquisition costs.

## 5. What is not included

Do **not** use broad online-education market reports as this SaaS's TAM. For example, third-party reports estimate Algeria's broad online-education market at hundreds of millions of USD, but their scope includes consumer course purchases, university education, certificates or other B2C activity. That is a different market from subscription software sold to independent trainers.

References for scope comparison:
- Statista, Algeria Online Education market definition and methodology: https://www.statista.com/outlook/emo/online-education/algeria/
- 6Wresearch, Algeria Online Education market estimate: https://www.6wresearch.com/industry-report/algeria-online-education-market

Those broad figures are **not used** in the calculations above.

## 6. Confidence and what must be validated

| Item | Current status |
|---|---|
| 754 accredited private training-centre proxy | Public dataset count; medium confidence as a proxy, not as ICP count |
| Number of those centres selling courses online | Unknown |
| Number without a dedicated platform | Unknown |
| Number of independent solo trainers selling online without a dedicated platform | Unknown |
| 10% / 20% / 30% qualification shares | Assumptions for sensitivity analysis |
| 3,000 / 5,000 / 8,000 DA monthly price | Assumptions; willingness-to-pay unvalidated |
| Total national ICP TAM | **Unknown** |
| Commercial demand / paid adoption | **Not validated** |

## 7. Next evidence needed

During the next 10–15 qualified customer conversations, record:
1. Whether the business sells its own courses online.
2. Whether it already uses a dedicated course/community platform (if yes, exclude it from this ICP).
3. Whether it is a solo trainer, small academy or accredited private centre.
4. Approximate number of active learners and courses.
5. Current tools and operational workflow.
6. The monthly amount it already spends on tools or administration, if any.
7. Its response to concrete price ranges only after a real problem and consequence have been established.

After building a verified sample, replace the assumed 10% / 20% / 30% qualification shares with observed evidence and estimate the independent-trainer segment separately.
