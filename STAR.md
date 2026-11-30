# Medicare Claims Payment Integrity Analytics

*A one-page summary of the project in STAR format.*

---

## 📍 Situation

A Medicare Part B claims payer's denial rate rose from **6.3% in 2025 to 8.2% in 2026**. This put the payer at risk in two ways: paying improper claims (overpayments and recovery work) and denying valid claims (provider appeals and rework).

## 🎯 Task

Identify the root causes of rising denials, develop prepayment edits from Medicare billing rules that reduce improper payments without denying valid claims, and identify which providers and paid claims to act on first.

## ⚙️ Action

* **Data integration:** integrated **10 source extracts** into PostgreSQL using **Python (pandas)**.
* **Data cleaning and modeling:** cleaned and validated **18 months of claims data** and modeled it into staging, core and mart layers.
* **Root cause analysis:** used **SQL CTEs and window functions** to analyze denials by procedure, denial reason and specialty and identify the error patterns driving the rise.
* **Claim edit development:** turned those error patterns into **10 SQL prepayment edits** using **joins and subqueries**.
* **Validation:** tested each edit's **precision and recall** against payer outcomes, then set a **98% threshold** so only the most accurate edits deny automatically.
* **Outlier detection:** compared each provider's flag rate with their **specialty peers** using a **z-test at the 95% level** to find providers who need billing education.
* **Overpayment recovery:** ranked paid claims that fail at least one edit by dollar amount into a **recovery worklist**.
* **Reporting:** built an interactive **Power BI report** with **DAX measures** for self-serve analytics, supporting claims operations, payment integrity and provider relations decisions.

## 📈 Result

* **Root cause:** found that **half of all denials** came from documentation gaps, while enrollment denials nearly tripled.
* **Cost avoidance:** in a backtest on past claims, the edits stop **82% of improper claims before payment**, at 93.3% precision.
* **Accuracy:** by automating only the most accurate edits, wrongful denials dropped **from 99 to 4**.
* **Efficiency:** with fewer claims sent to manual review, modeled review cost fell **42%, from $26,730 to $15,372** (at an assumed $18 per review).
* **Targeting:** **18 providers** flag significantly more claims than their specialty peers and account for **46% of flagged claims**; ranking all providers together would have sent 12 normal providers to outreach.
* **Recovery:** **$7,088** from **99 paid claims** is ranked for overpayment recovery.

---

## 🧰 Skills

SQL (PostgreSQL) · Python (pandas) · Power BI (DAX, Power Query) · Self-Serve Analytics · ETL · Data Modeling · Data Quality · Root Cause Analysis · Precision & Recall · Outlier Detection (z-test) · Peer Benchmarking · Healthcare Claims (CPT/HCPCS, ICD-10, CARC) · Payment Integrity

[View the full project](README.md)
