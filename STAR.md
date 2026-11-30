# Medicare Claims Payment Integrity Analytics

*A one-page summary of the project in STAR format.*

---

## 📍 Situation

A health plan's Medicare Part B denial rate rose from **6.3% in 2025 to 8.2% in 2026** as more claims arrived with billing and coding errors. This put the plan at risk in two ways: paying improper claims (overpayments and recovery work) and denying valid claims (provider appeals and rework).

## 🎯 Task

Identify the root causes of rising denials and develop a prepayment solution that turns Medicare billing rules into claim edits, reducing the risk of improper payments and wrongful denials.

## ⚙️ Action

* **Data integration:** integrated **10 source extracts** into PostgreSQL using **Python (pandas)**.
* **Data cleaning and modeling:** then cleaned and validated **18 months of claims data** and modeled it into staging, core and mart layers.
* **Root cause analysis:** used **SQL CTEs and window functions** to analyze denials by procedure, denial reason and specialty and identify the error patterns driving the rise.
* **Claim edit development:** turned those error patterns into **10 SQL prepayment edits** using **joins and subqueries**.
* **Validation:** tested each edit's **precision and recall** against payer outcomes, then set a **98% threshold** so only the most accurate edits deny automatically.
* **Reporting:** built an interactive **Power BI report** with **DAX measures** for self-serve analytics, supporting claims operations, payment integrity and provider relations decisions.

## 📈 Result

* **Root cause:** found that **half of all denials** came from documentation gaps, while enrollment denials nearly tripled.
* **Cost avoidance:** the edits stop **82% of improper claims before payment**, at 93.3% precision.
* **Accuracy:** by automating only the most accurate edits, wrongful denials dropped **from 99 to 4**.
* **Efficiency:** with fewer claims sent to manual review, modeled review cost fell **42%, from $26,730 to $15,372**.
* **Targeting:** **30 outlier providers** account for **63% of flagged claims**, and **$7,088** in paid claims is ranked for recovery.

---

## 🧰 Skills

SQL (PostgreSQL) · Python (pandas) · Power BI (DAX, Power Query) · Self-Serve Analytics · ETL · Data Modeling · Data Quality · Root Cause Analysis · Precision & Recall · Healthcare Claims (CPT/HCPCS, ICD-10, CARC) · Payment Integrity

[View the full project](README.md)
