# 🏥 Medicare Claims Payment Integrity Analytics

An end-to-end healthcare claims analytics project, from raw data to Power BI reporting, that uses SQL and Python to detect billing anomalies in Medicare Part B claims, validate prepayment edits built from CMS billing rules, and identify cost avoidance, overpayment recovery and provider outlier opportunities.

![Power BI report: Summary page](assets/01_summary.png)

---

## 📌 Project Overview

A health plan processing Medicare Part B claims has seen its denial rate rise from 6.3% in 2025 to 8.2% in 2026, as more claims arrive with billing errors. The plan can lose money on these claims in two ways:

* **Paying a claim that breaks a billing rule.** The payment is improper, and the plan spends staff time on records requests, recovery letters and appeals to get it back. Some of it is never recovered.
* **Denying a valid claim.** The provider appeals, the plan processes the claim again, and the provider relationship suffers.

Prepayment claim edits can stop the first loss before payment, but only if they are accurate enough to avoid the second. Across Medicare, CMS estimates **8.44% of Part B payments ($9.62B) were improper in FY2025** ([CMS CERT](https://www.cms.gov/CERT/)). This project analyzes the plan's claims, eligibility, provider and remittance data to answer:

1. What is driving the rise in claim denials?
2. How accurately do edits built from Medicare billing rules catch improper claims?
3. Which edits are reliable enough to deny claims automatically, and which need manual review?
4. Which providers and paid claims should payment integrity act on first?

**Data:** synthetic Medicare Part B data modeled on CMS file layouts: 23,980 professional claims, 2,200 beneficiaries, 120 providers and the 835 remittance, Jan 2025 to Jun 2026.

**Quick read:** a one-page summary of this project is in [STAR.md](STAR.md).

---

## 🧰 Tech Stack

* **Database:** PostgreSQL
* **Languages:** SQL, Python
* **Libraries:** pandas, SQLAlchemy, JupySQL
* **Business intelligence:** Power BI (DAX, Power Query, star schema data model, field parameter, what-if parameter, drill-through)
* **Environment:** Jupyter Notebook

---

## 🔄 Workflow

```mermaid
flowchart LR
    A[Raw extracts<br/>10 CSV files] -->|Python| B[(stg)]
    B -->|SQL| C[(core)]
    C -->|SQL| D[(mart)]
    D --> E[Power BI report]
```

1. **Data profiling & cleaning (Python):** standardized 10 raw extracts (procedure codes, modifiers, amounts, mixed date formats), removed 581 overlapping rows between quarterly files and loaded them into the staging (stg) schema.
2. **Data modeling & validation (SQL):** built the core schema of trusted claim, member, provider and remittance tables with keys and constraints. Repaired 35 member IDs, 41 NPIs and 29 service dates, and relinked 113 payments to claims only when the match was certain.
3. **Denial trend & root cause analysis (SQL):** tracked denial rates by quarter, procedure code (CPT/HCPCS), denial reason (CARC) and provider specialty, normalized per 1,000 claims.
4. **Claim edit development & validation (SQL):** translated 10 Medicare billing rules (eligibility, provider enrollment, timely filing, unit limits, modifiers, diagnosis, duplicates) into SQL edits and validated them against the payer's adjudication outcomes using precision and recall.
5. **Edit routing:** set a 98% precision threshold for automatic denial. Edits below it route claims to manual review.
6. **Provider risk segmentation & recovery analysis:** created mart tables for claim outcomes, edit results and provider risk, ranked providers into quartiles by flag rate and built an overpayment recovery worklist ranked by dollars.
7. **Data visualization & reporting (Power BI):** modeled the data as a star schema, wrote DAX measures for KPIs (denial rate, precision, recall, flag rate) and built a 4-page interactive report with a recovery worklist for claims operations, payment integrity and provider relations teams.

---

## 📈 Key Findings

* **Denials rose to 8.2% and the rise is lasting.** The rate went from 6.3% in 2025 to 8.2% in both 2026 quarters, and rose in 7 of 8 denial reasons. Missing information and medical necessity make up half of all denials, and provider enrollment denials nearly tripled (2.3 to 6.7 per 1,000 claims).
* **Therapy claims carry the highest denial rate.** Therapeutic exercise (97110) is denied at 11.6%, more than twice the rate of office visits (4.8% to 4.9%).

![Denial Overview report page](assets/02_denial_overview.png)

* **The edits catch 82% of improper claims before payment, shifting savings from recovery to cost avoidance.** They caught 1,386 of 1,682 claims the payer refused, at 93.3% precision.
* **Edits cannot replace medical review.** 295 of the 296 missed denials are medical necessity or missing information, which need medical records to judge.
* **Only 6 of 10 edits are accurate enough to automate.** Automating all 10 would deny 99 valid claims the payer paid. Automating only the 6 that pass the 98% threshold cuts that to 4.

| Edit | Claims flagged | Precision | Valid claims flagged | Decision |
|---|---:|---:|---:|---|
| Service after death | 34 | 100.0% | 0 | Auto-deny |
| Late filing (over 1 year) | 85 | 100.0% | 0 | Auto-deny |
| Missing diagnosis | 115 | 100.0% | 0 | Auto-deny |
| Missing referring provider | 193 | 100.0% | 0 | Auto-deny |
| Provider not enrolled | 92 | 98.9% | 1 | Auto-deny |
| No Part B coverage | 156 | 98.1% | 3 | Auto-deny |
| Duplicate claim | 269 | 92.9% | 19 | Manual review |
| Wrong modifier | 169 | 92.3% | 13 | Manual review |
| Units over daily limit | 142 | 89.4% | 15 | Manual review |
| Screening diagnosis on diagnostic claim | 325 | 84.9% | 49 | Manual review |

*A claim can fail more than one edit, so the edit counts add up to more than the 1,485 flagged claims.*

* **Routing cuts the review queue and review cost by 42%.** It auto-denies 631 flagged claims and sends only 854 to review, at a modeled $18 per review.

| Flagged claims handled by | Sent to review | Review cost | Valid claims denied |
|---|---:|---:|---:|
| Reviewing every flagged claim | 1,485 | $26,730 | 0 |
| Auto-denying every flagged claim | 0 | $0 | 99 |
| **Routing by edit precision** | **854** | **$15,372** | **4** |

![Prepayment Edits report page](assets/03_prepayment_edits.png)

* **A quarter of providers drive 63% of flagged claims.** The top 30 providers flag at 12.2%, 6.4 times the lowest group (1.9%), and 4 of the top 5 are physical therapists.
* **99 paid claims worth up to $7,088 are recovery leads.** They fail at least one edit, and over-unit claims carry the most money per claim ($142).

![Provider Focus report page](assets/04_provider_focus.png)

---

## 📊 Power BI Report

| Page | Question it answers | Business decision it supports |
|---|---|---|
| **Summary** | What is the problem, its cause, the fix and the action? | Where to focus first |
| **Denial Overview** | Are denials rising, and what drives them? | Which procedures, denial reasons and specialties to target |
| **Prepayment Edits** | Which edits can deny automatically, and what does routing save? | Which edits to automate and which to route to manual review |
| **Provider Focus** | Which providers should we contact first? | Which providers to educate and which paid claims to recover |
| **Recovery worklist** (drill-through) | Which paid claims should we recover from this provider? | Which claims the recovery team works first |

Open [`powerbi/medicare_payment_integrity.pbix`](powerbi/medicare_payment_integrity.pbix) in Power BI Desktop (the data is included), or view the [PDF export](powerbi/medicare_payment_integrity.pdf) without Power BI.

Select a provider on Provider Focus and open the recovery worklist to see that provider's paid claims that fail an edit, largest first.

![Recovery worklist drill-through page](assets/05_recovery_worklist.png)

**Metric definitions:** every KPI in the report and its formula is defined in [KPI_DEFINITIONS.md](KPI_DEFINITIONS.md).

**Features:** KPI cards with baselines, page titles that show the active filters, synced slicers, a field parameter to switch the denial breakdown, a what-if parameter for cost per review, drill-through, bookmarks to reset filters and page navigation.

**Performance:** single-direction relationships, labels built in Power Query instead of calculated columns, unused columns and tables removed, auto date/time off and few visuals per page.

![Power BI star schema data model](assets/07_data_model.png)

---

## 💡 Recommendations

| Priority | Action | Owner | Expected result |
|---|---|---|---|
| 1 | Turn on 6 edits as automatic denials and 4 as manual review edits | Claims operations | 82% of improper claims stopped before payment, 4 valid claims denied instead of 99 |
| 2 | Focus medical record review on medical necessity and missing information, starting with 97110 | Medical review | Covers the 295 denials edits cannot catch |
| 3 | Start provider education with the 30 outlier providers | Provider relations | Reaches 63% of flagged claims |
| 4 | Work the overpayment recovery worklist in dollar order, starting with over-unit claims | Recovery | Up to $7,088 from 99 claims |
| 5 | Refine the screening diagnosis code list | Payment integrity | Removes 49 false flags |

---

## ⚠️ Limitations

* Covers 5 procedure codes (99213, 99214, 80053, 93000, 97110) and single-line professional claims.
* The payer's decisions are the benchmark, and payers can also make mistakes, so measured precision is likely conservative.
* In live claims systems, claims missing a diagnosis or referring provider are usually rejected at intake.

---

## 🚀 Future Scope

* **Edit performance monitoring:** track each edit's precision and recall on new claims every month, and move an edit between auto-deny and manual review when it crosses the 98% threshold.
* **Publishing & governance:** publish the report to Power BI Service with scheduled refresh, data alerts on denial rate and edit precision, row-level security (RLS) so each team sees only its own providers and claims, and role-based access control (RBAC) through workspace roles.
* **Outcome tracking:** measure dollars recovered from the worklist and each provider's flag rate before and after education.
* **Predictive risk scoring:** build a model to score claims at risk of medical necessity and missing information denials, the gap rule-based edits cannot close.
* **Broader coverage:** add more procedure codes, multi-line claims and NCCI procedure-to-procedure edits.

---

## 📁 Project Structure

```
Medicare-Claims-Payment-Integrity-Analytics/
│── assets/                              # report screenshots and data model
│── notebooks/
│   │── 01_data_cleaning.ipynb           # data profiling, cleaning and staging
│   │── 02_core_tables.ipynb             # data modeling and validation
│   │── 03_payment_integrity.ipynb       # denial analysis, edit validation, provider risk, recovery
│── powerbi/
│   │── medicare_payment_integrity.pbix  # Power BI report
│   │── medicare_payment_integrity.pdf   # report exported to PDF
│── raw_data/                            # 10 synthetic source extracts and 2 reference files
│── KPI_DEFINITIONS.md                   # metric definitions and formulas
│── README.md
│── STAR.md                              # one-page project summary (STAR format)
```

**To rerun the analysis:** install PostgreSQL and Python (pandas, SQLAlchemy, JupySQL), point `RAW`, `REF` and `DB_URL` in notebook 01 to the `raw_data` folder and your database, then run the notebooks in order.

---

## 🧑‍💻 Author

**Thrinesh Vuribindi**, Data Analyst · [LinkedIn](https://www.linkedin.com/in/thrineshv)
