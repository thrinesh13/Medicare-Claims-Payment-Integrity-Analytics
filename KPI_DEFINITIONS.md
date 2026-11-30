# 📏 KPI Definitions

How each KPI in the Power BI report is defined and calculated.

---

## Key terms

* **Decided claim:** a claim the payer paid, denied or reversed (paid, then taken back). Pending claims are left out of every KPI.
* **Refused claim:** a claim the payer denied or reversed. These are the improper claims.
* **Flagged claim:** a decided claim that fails at least one of the 10 prepayment edits. It counts once, even if it fails several edits.
* **Valid claim:** a claim the payer paid.
* **Outlier provider:** a provider in the top 25% by flag rate, ranked once over the full period. This is a statistical outlier, not a finding of fraud.

---

## Denials

| KPI | Definition | Formula |
|---|---|---|
| Denial rate | Share of decided claims the payer denied | Denied claims ÷ Decided claims |
| Denials per 1,000 claims | Denials for one reason, scaled so reasons and periods of different sizes compare fairly | Denied claims for the reason ÷ Decided claims × 1,000 |
| Documentation denial share | Share of denials that need medical records to judge | Medical necessity and missing information denials ÷ Denied claims |

---

## Prepayment edits

| KPI | Definition | Formula |
|---|---|---|
| Improper claims caught | Share of improper claims the edits stop before payment (recall) | Flagged refused claims ÷ Refused claims |
| Precision | Share of flagged claims that were truly improper | Flagged refused claims ÷ Flagged claims |
| Valid claims flagged | Flagged claims the payer paid (false positives) | Count of flagged paid claims |
| Missed denials | Denied claims no edit flagged (false negatives) | Count of denied claims not flagged |

An edit **auto-denies** when its precision is 98% or higher. Otherwise its claims go to **manual review**.

Precision and recall are used instead of accuracy. About 93% of claims are paid, so an edit that flags nothing would still look 93% accurate.

---

## Routing

Routing auto-denies claims from edits at 98% precision or higher and sends the rest to manual review. Each KPI is compared with handling every flagged claim the same way.

| KPI | Definition | Formula |
|---|---|---|
| Claims sent to review | Flagged claims a person reviews | Flagged claims − Auto-denied claims |
| Review cost | Cost of manual review | Claims sent to review × Cost per review ($18, adjustable in the report) |
| Valid claims denied | Paid claims that automatic denial would deny | Count of auto-denied claims the payer paid |

**Example:** routing auto-denies 631 flagged claims. The payer paid 4 of them, so routing would deny 4 valid claims. Auto-denying all 1,485 flagged claims would deny 99. This is a backtest on past claims, where the payer's decision is known.

---

## Providers and recovery

| KPI | Definition | Formula |
|---|---|---|
| Flag rate | Share of a provider's decided claims that fail an edit | Provider's flagged claims ÷ Provider's decided claims |
| Outlier providers | Providers in the top 25% by flag rate | Count of providers in the top quartile |
| Flagged claims from outliers | Share of flagged claims that come from outlier providers | Outlier flagged claims ÷ All flagged claims |
| Amount to recover | Money paid on claims that fail at least one edit, before review | Sum of paid amount on flagged paid claims |
