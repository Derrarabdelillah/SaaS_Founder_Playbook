# SaaS Market Sizing Framework

Use this framework for every SaaS opportunity before committing to a build. Market sizing is a structured estimate, not proof of demand.

## 1. Define the buyer and unit

Write down:
- Buyer / decision-maker
- End user
- What counts as one customer: individual professional, office, clinic, company, branch, or seat
- Geography and business segment
- Explicit exclusions
- Pricing unit and billing period

Never mix customer units. If pricing is per doctor, count doctors. If pricing is per clinic, count clinics. If one clinic can have multiple paid seats, model both separately.

## 2. Required market metrics

| Metric | Definition | Calculation |
|---|---|---|
| Potential buyers | Total eligible entities in the chosen broad market | Source-based count or transparent range |
| TAM | Total theoretical market within the stated scope | Eligible buyers × annual price |
| SAM | Portion the current product and delivery model can serve | Serviceable buyers × annual price |
| SOM | Realistic share obtainable within a stated period | Obtainable customers × annual price |
| Total market value | Annual value of the defined market | TAM in DA/year; optionally SAM and SOM |
| Revenue potential | Scenario-based sales, not market size | Customers × realized annual revenue/customer |

## 3. TAM / SAM / SOM workflow

### TAM
Use the broadest defensible count of buyers who could use the product if geography, product scope, and delivery constraints were removed.

Formula:
`TAM = total eligible buyers × annual contract value`

### SAM
Narrow TAM to customers the current product can actually serve, considering:
- Geography
- Customer type and size
- Product functionality
- Language and regulatory constraints
- Payment and onboarding availability
- Sales and support capacity

Formula:
`SAM = serviceable buyers × annual contract value`

### SOM
Estimate customers the company could realistically win over a defined horizon, normally 3–5 years. Base this on founder sales capacity, warm distribution, conversion, competition, implementation capacity, and retention—not an arbitrary percentage alone.

Formula:
`SOM = obtainable customers within horizon × annual contract value`

If using percentage scenarios, label them assumptions and convert them into customer counts. A percentage does not make the estimate evidence-based.

## 4. Required scenarios

Show low, base, and high cases for:
- Buyer count / eligible share
- Price or annual contract value
- Reachable share / customers won
- Annual revenue potential

Show arithmetic and rounding. Keep factual counts separate from assumptions.

## 5. Revenue calculations

For annual prepaid plans:
- Annual contract value (ACV) = annual subscription price
- Annualized revenue potential = paying customers × ACV
- Cash collected in a year may differ from recognized revenue when service periods cross year-end

For monthly plans:
- MRR = paying customers × monthly subscription price
- ARR = MRR × 12 (annualized run-rate, not necessarily cash collected or recognized revenue)

For annual pricing, do not describe annual prepaid revenue as MRR unless clearly labelled as an equivalent monthly average. Exclude taxes, discounts, refunds, payment fees, churn, acquisition costs, infrastructure and support costs unless explicitly modelled.

## 6. Evidence and confidence rules

For every input, record:
- Value or range
- Definition and unit
- Geography
- Reference year
- Source URL and publication date
- Fact / estimate / assumption / unknown
- Confidence and limitations

Preferred evidence:
1. Official statistics and registries
2. Government or professional association reports
3. Peer-reviewed research with clear sourcing
4. First-party industry data
5. Direct, structured customer research
6. Directories and scraped listings as a verified floor only

Do not treat a partial directory as the national total. Do not multiply a sample by the whole country without a defensible sampling method. If sources disagree, show the discrepancy.

## 7. Required output table

| Metric | Count | Annual price | Annual value | Status / source |
|---|---:|---:|---:|---|
| Potential buyers | | | | |
| TAM | | | | |
| SAM | | | | |
| SOM (low) | | | | |
| SOM (base) | | | | |
| SOM (high) | | | | |

Also report:
- Customer unit and scope
- Time horizon for SOM
- Price basis
- Key assumptions
- What is excluded
- Confidence level
- What evidence would materially change the estimate

## 8. Decision rule

Market size is a screening tool. A large TAM does not validate the problem, willingness to pay, retention, or acquisition economics. Continue only when market estimates are paired with direct customer evidence and a credible path to reach buyers.
