# Medicare Claims Payment Integrity Analytics

*A summary of the project in Situation, Task, Action and Result (STAR) format.*

---

## 📍 Situation

A health plan's Medicare Part B denial rate rose from 6.3% in 2025 to 8.2% in 2026 as more claims arrived with billing and coding errors. The plan was exposed to improper payments on one side and wrongful denials of valid claims on the other.

## 🎯 Task

Analyze healthcare claims data to identify the root causes of rising denials, develop prepayment claim edits that prevent improper payments without denying valid claims, and identify provider outreach and overpayment recovery opportunities.

## ⚙️ Action

* **Data integration:** integrated 10 source extracts covering claims, member eligibility, provider enrollment, fee schedule and 835 remittance data.
* **ETL and data quality:** built a Python and SQL ETL pipeline to clean, standardize and validate 18 months of claims data, resolved data quality issues in member IDs and NPIs, and loaded a PostgreSQL staging, core and mart data model.
* **Root cause analysis:** analyzed denial trends by procedure code (CPT/HCPCS), denial reason (CARC) and provider specialty, separating billing and coding errors from medical documentation gaps.
* **Claim edit development:** translated 10 Medicare payment policies and coding rules (eligibility, enrollment, timely filing, units, modifiers, ICD-10 diagnosis, duplicates) into SQL prepayment edits.
* **Edit validation:** measured each edit's precision and recall against payer adjudication outcomes.
* **Workflow design:** set a 98% precision threshold for automatic denial and routed lower-precision edits to manual review.
* **Reporting:** developed an interactive Power BI dashboard tracking denial, edit performance and provider KPIs, with an overpayment recovery worklist to deliver actionable insights to claims operations, payment integrity and provider relations teams.

## 📈 Result

* **Root cause:** found that half of all denials stemmed from documentation gaps, and provider enrollment denials nearly tripled.
* **Cost avoidance:** edits prevent **82% of improper payments before payment** at 93.3% precision.
* **Accuracy:** wrongful denials of valid claims reduced **from 99 to 4**.
* **Operational efficiency:** manual review volume and modeled review cost reduced **42%, from $26,730 to $15,372**.
* **Provider targeting and recovery:** identified **30 outlier providers** driving 63% of flagged claims and **$7,088** in potential overpayments for recovery.

---

## 🧰 Skills

SQL (PostgreSQL) · Python (pandas) · Power BI (DAX, Power Query) · ETL · Data Modeling · Data Quality · Root Cause Analysis · Precision & Recall · Healthcare Claims (CPT/HCPCS, ICD-10, CARC) · Payment Integrity

[View the full project](README.md)
