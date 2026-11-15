<div align="center">

# Medicare Claims Payment Integrity Analytics

**Ten rule-based prepayment edits, tested against the payer's actual decisions, decided 96% of claims without a reviewer and lowered the modeled review cost by 72%.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

[Findings](#findings) · [Recommendations](#recommendations) · [How it was built](#how-it-was-built) · [Power BI report](medicare_payment_integrity.pbix)

</div>

CMS estimated that **8.44% of Medicare Part B payments ($9.62B) were improper in FY2025** ([CMS CERT](https://www.cms.gov/CERT/CR/list.asp)). This project designs a fix and tests it before rollout: **prepayment edits** (billing-rule checks that run before a claim is paid), measured against the payer's final decisions, to decide which claims can be handled automatically and which still need a reviewer.

![Power BI report summary page](assets/report%20summary.png)

## Key Results

| **$425K → $120K** | **96%** | **82%** | **63%** |
|:---:|:---:|:---:|:---:|
| modeled review cost, 72% lower | of claims decided without a reviewer | of improper claims caught before payment, at 93.3% precision | of flagged claims come from the top 30 providers |

## Project Overview

| | |
|---|---|
| **Objective** | Prevent improper payments before they are paid while reducing the manual review workload |
| **Data** | 23,980 synthetic Medicare Part B claims (23,631 decided), 120 providers, 2,200 beneficiaries and the payer's 835 remittance (its electronic record of how each claim was paid or denied), Jan 2025 to Jun 2026, calibrated to CMS data |
| **Tools** | Python (pandas, SQLAlchemy), PostgreSQL, SQL, Jupyter, Power BI (DAX, Power Query) |
| **Output** | 10 tested prepayment edits, an auto-deny vs. review routing plan, a recovery worklist, a provider outreach list, and a 4-page Power BI report |
| **Audience** | Payment integrity, claims operations, provider relations, and finance leadership |

---

## Business Problem

A health plan can lose money on claims in two ways:

| Pay a bad claim | Review every claim |
|---|---|
| The money is gone. Recovering it means records requests, letters and appeals, which costs far more than stopping it up front. | Review costs rise and the queue slows every claim, including the clean ones. |

The operation in this project took the second path. It reviewed **all 23,631 claims** by hand at **$18 each ($425K)**, even though 93% were paid in the end, and **99 claims that broke billing rules were still paid**.

The root cause was a lack of evidence. There was no way to tell which billing rules were reliable enough to act on automatically, which providers caused most errors, or why denials were rising. So every claim went to a reviewer.

**The goal:** replace "review everything" with evidence. Find which claims can be decided safely without a reviewer, which still need one, and where automation stops paying off.

**The routing this project tests:** a **hard edit** denies a claim automatically, a **soft edit** sends it to a reviewer, and a claim that passes every edit is paid without review.

## Business Questions

Each question supports a decision a payment integrity, claims operations, provider relations or finance team needs to make.

| # | Question | Answer | Details |
|:---:|---|---|:---:|
| 1 | **Understand:** Are denials rising, and which services and reasons are driving the increase? | Yes. The rate rose from 5.8% to 6.8% in 2025 to **8.2%** in 2026, led by therapeutic exercise (97110) and by missing information and medical necessity denials | [Finding 1](#1-denials-are-rising-led-by-physical-therapy) |
| 2 | **Prevent:** How many improper claims can billing-rule checks catch before payment, using only what is on the claim when it arrives? | **82%** (1,386 of 1,682), and 93.3% of flagged claims were also refused by the payer | [Finding 2](#2-ten-edits-catch-82-of-improper-claims-before-payment) |
| 3 | **Route:** Which rules are reliable enough to deny automatically, and which should send claims to a reviewer? | **6 rules** (98%+ precision) can auto-deny 631 claims. **4 rules** route 854 claims to review. Manual reviews drop from 23,631 to **854** | [Finding 2](#2-ten-edits-catch-82-of-improper-claims-before-payment) |
| 4 | **Limits:** Which improper claims can billing rules not catch? | **296 claims**, almost all medical necessity or missing information. They need medical records, so they stay with reviewers | [Finding 2](#2-ten-edits-catch-82-of-improper-claims-before-payment) |
| 5 | **Recover:** Which already-paid claims should be reviewed first for recovery? | **99 paid claims ($7,088)** that fail at least one rule, ranked by dollars, starting with over-unit claims | [Finding 3](#3-a-small-group-of-providers-drives-most-errors) |
| 6 | **Educate:** Which providers and specialties should be contacted first? | The **top 30 providers** account for 63% of flagged claims. Physical therapy has the highest flag rate (10.6%) | [Finding 3](#3-a-small-group-of-providers-drives-most-errors) |
| 7 | **Justify:** Does rule-based routing cost less than reviewing every claim, and when does it stop paying off? | Yes. Modeled cost falls from $425K to **$120K** (72% lower). It stays cheaper until a missed claim costs more than **$1,281** | [Finding 4](#4-routing-costs-72-less-until-a-missed-claim-costs-over-1281) |

---

## Findings

### 1. Denials are rising, led by physical therapy

![Denial Overview page](assets/Denial%20Overview.png)

* Denial rate rose from **5.8% to 6.8%** in 2025 to **8.2%** in both 2026 quarters ($138,140 denied overall).
* **97110 Therapeutic exercise** is denied at **11.6%**, more than twice the rate of office visits (4.8% to 4.9%).
* **Missing information and medical necessity** make up half of all denials, and **7 of 8 denial reasons** increased in 2026.

### 2. Ten edits catch 82% of improper claims before payment

![Prepayment Edits page](assets/Payment%20Integrity%20Model.png)

| | Payer refused | Payer paid |
|---|---:|---:|
| **Flagged by edits** | 1,386 | 99 |
| **Not flagged** | 296 | 21,850 |

* **93.3% precision** and **82% recall** against the payer's decisions, with 98.3% overall agreement.
* Edits with **98%+ precision** become hard edits (6 edits). The other 4 become soft edits. That routes the claims as follows:

![Claim routing: 631 auto-denied, 854 to manual review, 22,146 paid without review](assets/Claim%20Routing.png)

* The **296 missed claims** are almost all medical necessity or missing information, which need medical records. More edits will not close this gap.

### 3. A small group of providers drives most errors

![Provider Focus page](assets/Provider%20Focused%20View.png)

* The **top 30 providers (top 25%)** account for **63%** of flagged claims. The bottom 25% account for 6.8%.
* **Physical therapists** have the highest flag rate at **10.6%**, 1.9 times Internal Medicine.
* **99 paid claims ($7,088)** fail at least one edit and form the recovery worklist, ranked by dollars at risk.

### 4. Routing costs 72% less, until a missed claim costs over $1,281

| Approach | Manual reviews | Modeled cost |
|---|---:|---:|
| Review every claim | 23,631 | $425,358 |
| Rule-based routing | 854 | **$120,274** |

Routing stays cheaper until a missed improper claim costs more than **$1,281** in rework and recovery, about five times the assumed $250.

> [!NOTE]
> Dollar figures are a **modeled scenario**, not a measured outcome. They assume $18 per review, $0.35 per automated claim, and the amount paid plus $250 per missed improper claim. All three can be changed in the Power BI report.

---

## Recommendations

| # | Action | Owner | Impact |
|---|---|---|---|
| 1 | Route claims by rule: hard edits auto-deny, soft edits go to review, the rest pass | Payment integrity | Reviews drop from 23,631 to 854 |
| 2 | Keep medical-record review for medical necessity and missing information | Payment integrity | Covers the 296 denials edits cannot detect |
| 3 | Tighten the screening diagnosis code list before production | Payment integrity | Removes the weakest edit's 49 false flags |
| 4 | Work the recovery worklist in dollar order, starting with over-unit claims | Payment integrity | Up to $7,088 to review |
| 5 | Start provider education (CMS's Targeted Probe and Educate, or TPE, model) with the top 30 providers and physical therapy | Provider relations | Reaches 63% of flagged claims |
| 6 | Add a provider enrollment date check at claim intake | Claims operations | Targets the fastest-growing denial reason |

---

## How It Was Built

![Data pipeline: raw extracts to staging, core and mart schemas in PostgreSQL, then Power BI](assets/Data%20Pipeline.png)

Python standardizes formats, SQL applies all business logic, and Power BI serves as the semantic layer and report.

| File | What it does |
|---|---|
| [`01_data_cleaning.ipynb`](01_data_cleaning.ipynb) | Cleans 10 messy extracts (mixed date formats, renamed columns, overlapping files, duplicate 835 batches, NPI check-digit validation) and loads 6 staging tables to PostgreSQL |
| [`02_core_tables.ipynb`](02_core_tables.ipynb) | Builds trusted `core` tables, repairs broken patient IDs, NPIs and dates from the 835, flags every repair, and adds keys, constraints and indexes |
| [`03_payment_integrity.ipynb`](03_payment_integrity.ipynb) | Answers the business questions in SQL: denial trends, 10 edits, confusion matrix, hard vs. soft disposition, recovery worklist, provider risk, cost model with sensitivity analysis |
| [`medicare_payment_integrity.pbix`](medicare_payment_integrity.pbix) | 4-page Power BI report: Summary, Denial Overview, Prepayment Edits, Provider Focus, with drill-through, field parameters and what-if inputs |

| Data model (star schema) | Power Query |
|---|---|
| ![Power BI data model](assets/Power%20BI%20Data%20Model.png) | ![Power Query editor](assets/Power%20Query.png) |

<details>
<summary><b>Methodology: edit definitions, benchmark and cost model</b></summary>

<br>

**Prepayment edits.** Each edit is based on a published Medicare billing rule and mapped to the denial reason code it mirrors (CARC, the standard Claim Adjustment Reason Code payers use on the 835). A claim is flagged when at least one edit fires.

| Edit | Rule | CARC |
|---|---|---|
| No Part B coverage | Service date outside the patient's Part B coverage | 24, 26, 27 |
| Service after death | Service date after the patient's date of death | 27 |
| Provider not enrolled | Service date outside the provider's Medicare enrollment | B7 |
| Late filing | Claim received more than 1 year after service | 29 |
| Units over daily limit | Units above the fee schedule's daily maximum (MUE style) | 151 |
| Missing referring provider | Lab or therapy claim with no referring NPI | 16 |
| Missing diagnosis | No ICD-10-CM code | 16 |
| Wrong modifier | Therapy without GP, or GP/59 on a non-therapy code | 4 |
| Screening dx on diagnostic | Screening diagnosis (Z00, Z13), or a diagnosis that does not support therapy | 50 |
| Duplicate claim | Same patient, provider, code, date, units and modifier already billed | 18 |

**Benchmark.** The payer's final decision from the 835 remittance, rolled up to one status per claim. Denied or reversed claims count as refused.

**Hard vs. soft edits.** Edits with 98% or higher precision can auto-deny. Edits below 98% route to a reviewer. The threshold is a business assumption.

**Cost model.** Full review = every decided claim × review cost. Rule-based routing = soft-edit reviews + automated processing + missed improper claims (amount paid + rework). A sensitivity table varies review and rework cost to find the break-even point.

**Data cleaning.** Six overlapping quarterly files deduplicated, 41 broken NPIs and broken patient IDs repaired from the remittance, one duplicate 835 batch removed, every repair flagged for traceability.

</details>

<details>
<summary><b>How to run</b></summary>

<br>

1. Install PostgreSQL and Python 3.10+, then `pip install pandas sqlalchemy psycopg2-binary jupysql jupyter`
2. Place the source extracts in `raw/` and `reference/` (not stored in this repository)
3. Set the file paths and PostgreSQL password in the first cell of each notebook
4. Run the notebooks in order: 01, 02, 03
5. Open the `.pbix` in Power BI Desktop and point the data source to the PostgreSQL database `medicare_claims_db`

</details>

---

## Limitations and Data

* **Synthetic data.** No real patient or provider information is used. File layouts follow real CMS formats (DE-SynPUF, NPPES, X12 835), volumes and denial rates are calibrated to the CMS 2023 [Physician/Supplier Procedure Summary](https://data.cms.gov/summary-statistics-on-use-and-payments/physiciansupplier-procedure-summary), and code sets (HCPCS, ICD-10-CM, [CARC/RARC](https://x12.org/codes/claim-adjustment-reason-codes)) are real. Results show the method, not real Medicare outcomes.
* **Narrow scope.** Five procedure codes (99213, 99214, 80053, 93000, 97110), office setting, single-line claims.
* **The payer is the benchmark**, and payers also make mistakes, so measured precision is likely conservative.
* **Cost inputs are assumptions**, tested with what-if inputs and a sensitivity analysis.
* **349 pending claims** are excluded from denial rates, edit accuracy and the cost model.

---

**Thrinesh Vuribindi**, Data Analyst · [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thrineshv)
