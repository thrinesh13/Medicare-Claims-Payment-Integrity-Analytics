<div align="center">

# Medicare Claims Payment Integrity Analytics

**Payment integrity analysis of 23,631 Medicare Part B claims: what is driving denials, which billing-rule checks can stop improper claims before payment, and what rule-based routing saves over reviewing every claim.**

![Python](https://img.shields.io/badge/Python-pandas-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

</div>

## Overview

CMS estimates that **8.44% of Medicare Part B payments ($9.62B) were improper in FY2025** ([CMS CERT](https://www.cms.gov/CERT/)). A payer can lose money in two ways. It can pay a claim that breaks a billing rule, and then spend far more on records requests, recovery letters and appeals to get the money back. Or it can send every claim to a reviewer, which raises review cost and slows down the clean claims.

The operation in this project did the second. It reviewed all 23,631 decided claims by hand at $18 each, even though 93% were paid in the end, and 99 paid claims still failed a billing-rule check. This project tests 10 prepayment edits (billing-rule checks that run before a claim is paid) against the payer's actual decisions, decides which edits can deny automatically and which should send claims to a reviewer, and models the cost of each approach.

| | |
|---|---|
| **Domain** | Healthcare payment integrity: Medicare Part B professional claims |
| **Data** | 23,980 synthetic claims (23,631 decided), 2,200 beneficiaries, 120 providers and the payer's 835 remittance, Jan 2025 to Jun 2026, calibrated to CMS data |
| **Tools** | Python (pandas, SQLAlchemy), PostgreSQL, SQL, Jupyter, Power BI (DAX, Power Query) |
| **Audience** | Payment integrity, claims operations, provider relations and finance leadership |
| **Output** | 10 tested prepayment edits, an auto-deny vs. review routing plan, a recovery worklist, a provider outreach list and a 4-page Power BI report |

---

## Approach

1. **Used the payer's final decision as the benchmark.** The 835 remittance has several payment actions per claim, so they were rolled up to one final status per claim. Reversed claims count as refused, since the payer took the money back. The 349 claims still pending were excluded.
2. **Built edits only from data available when a claim arrives.** Each edit checks the claim, the patient's coverage, the provider's enrollment or the fee schedule, so it could run before payment. Each one follows a published Medicare billing rule and maps to the denial reason code (CARC) it mirrors.
3. **Measured precision and recall, not accuracy alone.** 92.9% of decided claims were paid, so a rule that flagged nothing would still look 92.9% accurate. Precision shows how often a flag is right, and recall shows how many refused claims the edits catch.
4. **Set a 98% precision bar for automatic denial.** A wrong auto-denial leads to a provider appeal, so only highly reliable edits deny on their own. Edits below the bar still send claims to a reviewer. The threshold is a business assumption.
5. **Repaired broken keys only when the fix was certain.** Patient IDs, NPIs and service dates were repaired from the payer's copy of the claim, and every repair is flagged. A payment was relinked to a claim only when exactly one claim matched. The 5 payments with more than one match were left for review, since they may point to duplicate billing.
6. **Modeled cost as a scenario with a break-even point.** Review and rework costs differ by payer, so a sensitivity table varies both and finds where routing stops paying off.

**Data in scope**

| Step | Rows |
|---|---:|
| Raw claim rows across 6 quarterly files | 24,561 |
| Unique claims after removing overlapping rows | 23,980 |
| **Decided claims** (paid, denied or reversed) | **23,631** |

Before analysis, 35 patient IDs, 41 NPIs and 29 service dates were repaired, 113 payments were relinked to their claims, and one duplicate 835 batch was removed.

---

## Key Findings

![Power BI report summary page](assets/report%20summary.png)

### 1. Denials rose to 8.2% in 2026, led by therapy and incomplete documentation

The denial rate stayed between **5.8% and 6.8%** through 2025, then reached **8.2%** in both 2026 quarters ($138,140 denied overall).

![Denial Overview page](assets/Denial%20Overview.png)

- **What the chart shows:** the quarterly bars mark the 2026 jump in orange. The procedure chart shows 97110 Therapeutic exercise denied at **11.6%**, more than twice the rate of office visits (4.8% to 4.9%). The reason chart shows **7 of 8 denial reasons** rose in 2026. Missing information and medical necessity make up half of all denials, and provider enrollment denials nearly tripled (2.3 to 6.7 per 1,000 claims).
- **Business impact:** the rise holds across two quarters and most denial reasons, so it is a lasting shift and not a one-quarter spike. Therapy claims and claim documentation are where to act first.

### 2. Ten edits catch 82% of improper claims before payment

The edits flag **6.2% of claims** with **93.3% precision** and **82.4% recall**, and agree with the payer on **98.3%** of claims.

| | Payer refused | Payer paid |
|---|---:|---:|
| **Flagged by edits** | 1,386 | 99 |
| **Not flagged** | 296 | 21,850 |

- **Where they miss:** the edits catch every duplicate, eligibility, coding, units and enrollment denial. Of the **296 they miss**, 151 are medical necessity and 144 are missing information.
- **Business impact:** edits can screen out rule-based errors before payment. The misses need medical records to judge, so more edits will not close that gap, which matches CMS's finding that documentation drives most improper payments.

### 3. Six edits are reliable enough to deny automatically

![Prepayment Edits page](assets/Payment%20Integrity%20Model.png)

- **What the chart shows:** the edit table ranks each edit by how often the payer agreed. Six edits reach **98% or higher** and are marked auto-deny. Four edits range from **84.9% to 92.9%** and go to manual review. Screening diagnosis is the weakest, with **49 flagged claims** the payer paid.
- **Business impact:** routing this way auto-denies 631 claims, sends 854 to a reviewer and pays 22,146 without review. Manual reviews drop from **23,631 to 854**, and **96%** of claims are decided without a reviewer.

![Claim routing: 631 auto-denied, 854 to manual review, 22,146 paid without review](assets/Claim%20Routing.png)

### 4. A quarter of providers produce 63% of flagged claims

The **30 highest-risk providers** submit 32% of claims but **63%** of flagged claims. Their flag rate of **12.2%** is 6.4 times the lowest quartile's 1.9%.

![Provider Focus page](assets/Provider%20Focused%20View.png)

- **What the chart shows:** the quartile chart shows the drop from 63% to 6.8% of flags across provider quartiles. Physical therapists have the highest flag rate at **10.6%**, 1.9 times Internal Medicine, and 4 of the top 5 providers by flag rate are physical therapists. The table lists each provider's most common issue for outreach.
- **Business impact:** provider education aimed at 30 providers reaches nearly two-thirds of flagged claims. The top provider by flag rate has only 51 claims, so high rates on small providers should be checked with a claim sample before outreach.

### 5. 99 paid claims ($7,088) are leads for recovery

These claims were paid even though they fail at least one edit. Screening diagnosis has the most (48 claims), and over-unit claims have the highest amount at risk (**$142 per claim**). The top 10 claims by dollars are all over-unit claims.

- **Business impact:** this is a ranked worklist, not confirmed overpayments. Some flags are false alarms, and $7,088 is the full paid amount, so it is an upper bound. Over-unit claims are the place to start.

### 6. Routing costs 72% less, until a missed claim costs over $1,281

| Approach | Manual reviews | Modeled cost |
|---|---:|---:|
| Review every claim | 23,631 | $425,358 |
| Rule-based routing | 854 | **$120,274** |

- **What the chart shows:** the cost bar on the Prepayment Edits page splits routing cost into reviews, automated processing and missed improper claims. The missed claims are the largest part ($96,930).
- **Business impact:** routing saves **$305,084** in the base case and stays cheaper until a missed improper claim costs more than **$1,281** in rework and recovery, about five times the assumed $250. The value of automation depends most on the cost of what it misses.

> [!NOTE]
> Dollar figures are a **modeled scenario**, not a measured outcome. They assume $18 per review, $0.35 per automated claim, and the amount paid plus $250 per missed improper claim. All three can be changed in the Power BI report.

---

## Recommendations

1. **Route claims by rule.** The 6 hard edits auto-deny, the 4 soft edits go to review, and the rest are paid. Reviews drop from 23,631 to 854.
2. **Keep medical-record review for medical necessity and missing information**, the 296 denials edits cannot detect, starting with 97110 therapy claims.
3. **Tighten the screening diagnosis code list** before production to remove the weakest edit's 49 false flags.
4. **Work the recovery worklist in dollar order**, starting with over-unit claims.
5. **Start provider education** (CMS's Targeted Probe and Educate model) with the 30 highest-risk providers and physical therapy, after confirming small providers with a claim sample.
6. **Add a provider enrollment date check at claim intake**, since enrollment denials nearly tripled in 2026.

## Limitations

- **Synthetic data.** No real patient or provider information is used, so results show the method, not real Medicare outcomes.
- **Narrow scope.** Five procedure codes (99213, 99214, 80053, 93000, 97110), office setting, single-line claims.
- **The payer is the benchmark**, and payers also make mistakes, so measured precision is likely conservative.
- **Cost inputs are assumptions**, tested with what-if inputs and a sensitivity analysis.
- **349 pending claims** are excluded from denial rates, edit accuracy and the cost model.

## Next Steps

- Add multi-line claims and more procedure codes to test edits that compare lines within a claim.
- Adapt the edits for Medicaid managed care: monthly eligibility, coordination of benefits and state filing limits.
- Track edit precision each quarter so an edit that drops below 98% moves back to manual review.

---

## Data Pipeline

![Data pipeline: raw extracts to staging, core and mart schemas in PostgreSQL, then Power BI](assets/Data%20Pipeline.png)

Python cleans and standardizes 10 raw extracts ([01](01_data_cleaning.ipynb)), SQL builds trusted tables with keys and constraints ([02](02_core_tables.ipynb)) and applies all business logic ([03](03_payment_integrity.ipynb)), and a [Power BI report](medicare_payment_integrity.pbix) with a star schema, DAX measures, drill-through and what-if inputs serves the results.

<details>
<summary><b>Data model and edit definitions</b></summary>
<br>

| Data model (star schema) | Power Query |
|---|---|
| ![Power BI data model](assets/Power%20BI%20Data%20Model.png) | ![Power Query editor](assets/Power%20Query.png) |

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

</details>

## Data Source

Synthetic data modeled on real CMS file layouts (DE-SynPUF, NPPES and X12 835). Volumes and denial rates are calibrated to the CMS 2023 [Physician/Supplier Procedure Summary](https://data.cms.gov/summary-statistics-on-use-and-payments/physiciansupplier-procedure-summary), and code sets (HCPCS, ICD-10-CM, [CARC/RARC](https://x12.org/codes/claim-adjustment-reason-codes)) are real.

## Repository Structure

| File | Contents |
|---|---|
| [`01_data_cleaning.ipynb`](01_data_cleaning.ipynb) | Cleans 10 raw extracts and loads 6 staging tables |
| [`02_core_tables.ipynb`](02_core_tables.ipynb) | Builds trusted core tables, repairs broken keys, adds constraints and indexes |
| [`03_payment_integrity.ipynb`](03_payment_integrity.ipynb) | Denial trends, edit testing, routing, recovery, provider risk and cost model in SQL |
| [`medicare_payment_integrity.pbix`](medicare_payment_integrity.pbix) | 4-page Power BI report |
| [`assets/`](assets/) | Report and pipeline screenshots |

---

**Thrinesh Vuribindi**, Data Analyst · [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thrineshv)
