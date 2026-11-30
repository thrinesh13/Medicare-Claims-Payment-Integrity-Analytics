# 🏥 Medicare Claims Payment Integrity Analytics

End-to-end claims analytics project using SQL, Python and Power BI to investigate rising Medicare Part B denials, evaluate prepayment claim edits built from Medicare billing rules, and identify providers and overpayments for recovery.

![Power BI report: Summary page](assets/01_summary.png)

---

## 📌 Overview

A health plan's Medicare Part B denial rate rose from **6.3% in 2025 to 8.2% in 2026** as more claims arrived with billing and coding errors. This put the plan at risk in two ways:

* **Paying improper claims:** the plan then spends staff time on records requests, recovery letters and appeals, and some overpayments are never recovered.
* **Denying valid claims:** the provider appeals, the plan reprocesses the claim, and the provider relationship suffers.

Prepayment claim edits can stop improper payments before they happen, but only if they are accurate enough not to deny valid claims. Across Medicare, CMS estimates **8.44% of Part B payments ($9.62B) were improper in FY2025** ([CMS CERT](https://www.cms.gov/CERT/)).

This project analyzes the plan's claims, eligibility, provider and remittance data to:

1. Investigate what is driving the rise in denials.
2. Evaluate how accurately edits built from Medicare billing rules catch improper claims.
3. Determine which edits can deny claims automatically and which need manual review.
4. Identify which providers and paid claims the plan should act on first.

**Data:** synthetic Medicare Part B data modeled on CMS file layouts: 23,980 professional claims, 2,200 members, 120 providers and the 835 remittance, Jan 2025 to Jun 2026.

**Quick read:** [STAR.md](STAR.md) · **Metric definitions:** [KPI_DEFINITIONS.md](KPI_DEFINITIONS.md)

---

## 🧰 Tech Stack

* **Database:** PostgreSQL
* **Languages:** SQL, Python (pandas)
* **Business intelligence:** Power BI (DAX, Power Query)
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

1. **Data cleaning (Python):** standardized 10 raw extracts, removed 581 overlapping rows and loaded them into PostgreSQL.
2. **Data modeling (SQL):** built trusted claim, member, provider and remittance tables, repaired 35 member IDs and 41 NPIs, and relinked 113 payments.
3. **Root cause analysis (SQL):** examined denial rates per 1,000 claims by quarter, procedure (CPT/HCPCS), denial reason (CARC) and specialty.
4. **Edit development (SQL):** translated 10 Medicare billing rules into prepayment edits and evaluated each with precision and recall against payer decisions.
5. **Routing and risk:** set a 98% precision threshold for automatic denial, ranked providers by flag rate and built a recovery worklist.
6. **Reporting (Power BI):** built a star schema model and DAX measures for an interactive report used by claims operations, payment integrity and provider relations teams.

---

## 📈 Key Findings

* **Denials are rising across the board:** up in 7 of 8 denial reasons, and half of all denials need medical records to resolve.
* **Edits catch 82% of improper claims before payment**, at 93.3% precision.
* **Only 6 of 10 edits are accurate enough to automate.** Routing the other 4 to manual review cuts wrongful denials from 99 to 4.
* **Routing cuts review cost by 42%**, because fewer claims need a reviewer.
* **30 outlier providers drive 63% of flagged claims**, and $7,088 in paid claims is ranked for recovery.

| Flagged claims handled by | Sent to review | Review cost | Valid claims denied |
|---|---:|---:|---:|
| Reviewing every flagged claim | 1,485 | $26,730 | 0 |
| Auto-denying every flagged claim | 0 | $0 | 99 |
| **Routing by edit precision** | **854** | **$15,372** | **4** |

---

## 📊 Power BI Report

| Page | Decision it supports |
|---|---|
| **Summary** | Where to focus first |
| **Denial Overview** | Which procedures, denial reasons and specialties to target |
| **Prepayment Edits** | Which edits to automate and which to send to manual review |
| **Provider Focus** | Which providers to educate and which paid claims to recover |

![Prepayment Edits page](assets/03_prepayment_edits.png)

**More views:** [Denial Overview](assets/02_denial_overview.png) · [Provider Focus](assets/04_provider_focus.png) · [Data model](assets/07_data_model.png) · [Full report (PDF)](powerbi/medicare_payment_integrity.pdf) · [Power BI file](powerbi/medicare_payment_integrity.pbix)

---

## 💡 Recommendations

1. **Automate 6 edits and route 4 to manual review** to stop 82% of improper claims with only 4 wrongful denials.
2. **Focus medical record review on medical necessity and missing information**, which make up 295 of the 296 denials the edits missed.
3. **Start provider education with the 30 outlier providers** to reach 63% of flagged claims.
4. **Work the recovery worklist in dollar order**, up to $7,088 from 99 paid claims.

---

## ⚠️ Limitations

* Covers 5 procedure codes and single-line professional claims.
* Edits are scored against the payer's decisions, which can also be wrong.

---

## 🚀 Future Scope

* Track edit precision monthly and move edits between auto-deny and manual review.
* Publish to Power BI Service with scheduled refresh and row-level security.
* Build a model to predict medical necessity and missing information denials.

---

## 📁 Project Structure

```
Medicare-Claims-Payment-Integrity-Analytics/
│── assets/               # report screenshots
│── notebooks/            # 01 cleaning, 02 core tables, 03 payment integrity analysis
│── powerbi/              # Power BI report (.pbix) and PDF export
│── raw_data/             # synthetic source extracts
│── KPI_DEFINITIONS.md
│── README.md
│── STAR.md
```

---

## 🧑‍💻 Author

**Thrinesh Vuribindi**, Data Analyst · [LinkedIn](https://www.linkedin.com/in/thrineshv)
