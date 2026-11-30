# Medicare Claims Payment Integrity Analytics

*A summary of the project in Situation, Task, Action and Result (STAR) format.*

**Skills:** PostgreSQL · Python (pandas) · Power BI (DAX) · Data Validation · Root Cause Analysis · Precision & Recall

**Situation:** A health plan's Medicare Part B denial rate rose from about 6% in 2025 to 8.2% in 2026 as more claims arrived with billing errors. The plan risked paying improper claims or wrongly denying valid ones.

**Task:** Find what was driving claim denials through root cause analysis, identify the error patterns behind them, and turn the findings into prepayment edits that stop billing errors before payment without denying valid claims.

**Action:**
* **Data acquisition:** integrated 10 extracts covering claims, beneficiary eligibility, provider enrollment, fee schedule and 835 remittance data.
* **Data preparation:** cleaned, standardized and validated 18 months of data, repaired broken member IDs and NPIs, and built a PostgreSQL staging, core and mart model.
* **Root cause analysis:** broke down denials by procedure, denial reason and specialty, separating billing-rule errors from documentation errors.
* **Rule translation:** translated 10 Medicare billing rules into SQL prepayment edits.
* **Validation:** tested each edit against payer decisions using precision and recall.
* **Threshold setting:** set a 98% precision bar for automatic denial and routed the rest to manual review.
* **Reporting:** developed a 4-page Power BI report with a recovery worklist to support decision making.

**Result:**
* **Root cause:** half of all denials were documentation issues, and enrollment denials nearly tripled.
* **Cost avoidance:** edits stop **82% of improper claims before payment** at 93.3% precision.
* **Accuracy:** valid claims auto-denied cut **from 99 to 4**.
* **Efficiency:** modeled review cost lowered **from $26,730 to $15,372** (42%).
* **Targeting:** **30 providers** identified behind 63% of flagged claims, and **$7,088** in paid claims ranked for recovery.

[View the full project](README.md)
