# 🏥 Medicare Claims Payment Integrity Analytics

End-to-end healthcare claims analytics project using SQL, Python and Power BI to validate Medicare Part B claims data, investigate rising claim denials, evaluate prepayment claim edits built from Medicare billing rules, and identify providers and overpayments for recovery.

![Power BI report: Summary page](assets/01_summary.png)

---

## 📌 Overview

A Medicare Part B claims payer's denial rate rose from **6.3% in 2025 to 8.2% in 2026**. This put the payer at risk in two ways:

* **Paying improper claims:** the payer then spends staff time on records requests, recovery letters and appeals, and some overpayments are never recovered.
* **Denying valid claims:** the provider appeals, the payer reprocesses the claim, and the provider relationship suffers.

Prepayment claim edits can stop improper payments before they happen, but only if they are accurate enough not to deny valid claims. Across Medicare, CMS estimates **8.44% of Part B payments ($9.62B) were improper in FY2025** ([CMS CERT](https://www.cms.gov/CERT/)).

This project analyzes the payer's claims, beneficiary eligibility, provider and remittance data to:

1. Investigate what is driving the rise in denials.
2. Evaluate how accurately edits built from Medicare billing and eligibility rules catch improper claims.
3. Determine which edits can deny claims automatically and which need manual review.
4. Identify which providers need education and which paid claims to recover.

**Data:** synthetic Medicare Part B claims data modeled on CMS file layouts (DE-SynPUF, NPPES, X12 835) with no PHI: 23,980 professional claims, 2,200 beneficiaries, 120 providers and the 835 remittance, Jan 2025 to Jun 2026.

**Quick read:** [STAR.md](STAR.md) · **Business context and definitions:** [PROJECT_GUIDE.md](PROJECT_GUIDE.md) covers how Part B claims are paid and reviewed, and the terms and KPIs behind this analysis.

---

## 📈 Key Findings

* **Denials are rising across the board:** up in 7 of 8 denial reasons, with therapeutic exercise (97110) denied most at 11.6%, and half of all denials need medical records to resolve.
* **In a backtest on past claims, edits catch 82% of improper claims before payment**, at 93.3% precision.
* **Only 6 of 10 edits are accurate enough to automate.** Routing the other 4 to manual review cuts wrongful denials from 99 to 4.
* **Routing cuts modeled review cost by 42%**, because fewer claims need a reviewer.
* **18 providers flag significantly more claims than their specialty peers**, accounting for 46% of flagged claims from 19% of claim volume.
* **$7,088 in paid claims is ranked for recovery**, $3,500 of it from the 18 peer outliers.

| Flagged claims handled by | Sent to review | Review cost | Valid claims denied |
|---|---:|---:|---:|
| Reviewing every flagged claim | 1,485 | $26,730 | 0 |
| Auto-denying every flagged claim | 0 | $0 | 99 |
| **Routing by edit precision** | **854** | **$15,372** | **4** |

*Review cost is modeled at an assumed $18 per review (adjustable in the report). Manual review is treated as the benchmark for a correct decision, so reviewing every flagged claim denies 0 valid claims. Valid claims denied by automatic denial comes from a backtest on past claims where the payer's decision is known.*

---

## 🧠 Key Decisions

* **Precision and recall instead of accuracy.** About 93% of claims are paid, so an edit that flags nothing would still look 93% accurate.
* **Automate only edits with 98%+ precision.** A wrongful denial costs an appeal and provider trust, so less accurate edits route to a reviewer instead of being dropped.
* **Backtest against the payer's own decisions.** Every result shows what the edits would have done on 18 months of claims with known outcomes, not on assumptions.
* **Compare providers with their specialty, not with everyone.** Physical therapists flag 10.6% of claims against 3.6% to 5.5% for other specialties. A plain top-25% ranking would have sent 12 providers who are normal for their specialty to outreach, so a z-test against specialty peers flags only significant gaps.
* **Keep education and recovery separate.** Only 99 of 1,485 flagged claims were paid, so a provider's flag rate measures billing behavior, not money to recover. Peer outliers go to billing education, while the recovery worklist ranks paid claims by dollars.

---

## 📊 Power BI Report

| Page | Decision it supports |
|---|---|
| **Summary** | Where to focus first |
| **Denial Overview** | Which procedures, denial reasons and specialties to target |
| **Prepayment Edits** | Which edits to automate and which to send to manual review |
| **Provider Focus** | Which peer outlier providers to educate first |
| **Recovery Claims** (drill-through) | Which paid claims to recover from a selected provider |

![Prepayment Edits page](assets/03_prepayment_edits.png)

**More views:** [Denial Overview](assets/02_denial_overview.png) · [Provider Focus](assets/04_provider_focus.png) · [Recovery worklist (drill-through)](assets/05_recovery_worklist.png) · [Data model](assets/06_data_model.png) · [Full report (PDF)](powerbi/medicare_payment_integrity.pdf) · [Power BI file](powerbi/medicare_payment_integrity.pbix)

---

## 💡 Recommendations

1. **Automate 6 edits and route 4 to manual review** to stop 82% of improper claims with only 4 wrongful denials, based on the backtest.
2. **Focus medical record review on medical necessity and missing information**, which make up 295 of the 296 denials the edits missed.
3. **Start provider education with the 18 peer outlier providers**, who account for 46% of flagged claims. Confirm low-volume outliers with a claim sample first.
4. **Work the recovery worklist in dollar order**, up to $7,088 from 99 paid claims.

---

## 🔄 Workflow

```mermaid
flowchart LR
    A[10 raw extracts<br/>claims, eligibility,<br/>providers, 835] -->|Python| B[(stg<br/>cleaned)]
    B -->|SQL| C[(core<br/>validated tables)]
    C -->|SQL| D[(mart<br/>outcomes, edits,<br/>provider risk)]
    D --> E[Power BI report<br/>5 pages]
```

1. **Data cleaning (Python):** profiled and standardized 10 raw extracts and loaded them to PostgreSQL.
2. **Data modeling (SQL):** built validated claim, beneficiary, provider and remittance tables (see Data Quality below).
3. **Denial trend analysis (SQL):** broke down denials by quarter, procedure (HCPCS), specialty and denial reason (CARC).
4. **Edit development (SQL):** turned 10 Medicare billing and eligibility rules into prepayment edits, scored with precision and recall.
5. **Routing (DAX):** auto-denied claims from edits at 98%+ precision, sent the rest to review and modeled review cost.
6. **Providers and recovery (SQL):** found peer outliers with a z-test and ranked paid claims for recovery.
7. **Reporting (Power BI):** built a star schema and DAX measures for claims operations, payment integrity and provider relations teams.

### ✅ Data Quality and Controls

Denial rates, edit scores and the recovery worklist all depend on each claim linking to the right beneficiary, provider and payment, so these controls run before any analysis.

| Control | Exception it catches | Result |
|---|---|---|
| **Deduplication** | Quarterly files that repeat the last 3 days of the prior quarter, and duplicate enrollment and 835 rows | 581 overlapping claim rows and 61 duplicate rows removed |
| **Schema mapping** | 2026 extracts with renamed columns and changed date and flag formats | Both years load into one consistent layout |
| **Profiling** | Missing diagnoses and charges, and service dates after receipt | Counted rather than removed, so gaps stay visible |
| **NPI validation** | Invalid check digits, plus digit swaps the check digit can't detect | 41 NPIs repaired from the payer's 835 |
| **Key repair** | Broken beneficiary IDs and service dates | 35 of 36 beneficiary IDs and 29 service dates fixed, each with a repair flag |
| **Payment relinking** | 835 payments with no claim number | 113 of 118 relinked only when exactly one claim matched. The rest are held for review, not guessed |
| **Database constraints** | Orphan keys, and paid amounts above the allowed amount | Enforced with foreign keys and check constraints |
| **Reconciliation** | Rows lost or duplicated between layers | Row counts tie out from staging to core to mart |

**Tech stack:** PostgreSQL · SQL · Python (pandas) · Power BI (DAX, Power Query) · Jupyter Notebook

---

## ⚠️ Limitations

* Covers 5 procedure codes and single-line professional claims.
* Edits are scored against the payer's decisions, which can also be wrong.
* The peer z-test is less reliable for providers with under 5 expected flags (2 of the 18 outliers), so those need a claim sample before outreach.

---

## 🚀 Future Scope

* Track edit precision monthly and move edits between auto-deny and manual review.
* Track peer outlier status by quarter to measure whether provider education lowers flag rates.
* Publish to Power BI Service with scheduled refresh and row-level security.
* Build a model to predict medical necessity and missing information denials.

---

## 📁 Project Structure

```
Medicare-Claims-Payment-Integrity-Analytics/
│── assets/             # report screenshots and data model
│── notebooks/          # 01 cleaning, 02 core tables, 03 payment integrity analysis
│── powerbi/            # Power BI report (.pbix) and PDF export
│── raw_data/           # synthetic source extracts
│── PROJECT_GUIDE.md    # terminology, statistical method and KPI formulas
│── README.md
│── STAR.md             # one-page project summary
```

---

## 🧑‍💻 Author

**Thrinesh Vuribindi**, Data Analyst · [LinkedIn](https://www.linkedin.com/in/thrineshv)
