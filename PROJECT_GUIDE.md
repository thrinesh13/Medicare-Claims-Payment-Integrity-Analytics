## What is Medicare Claims Payment Integrity?

**Payment integrity** is the work a health insurance payer does to make sure every claim is paid correctly: the right amount, for a covered patient, to an enrolled provider, for a service that follows billing rules. It covers both sides of an error: paying a claim that should be denied, and denying a claim that should be paid.

### What is Medicare Part B?

**Medicare** is the US federal health insurance program for people aged 65 and older and some younger people with disabilities. **Part B** is the part of Original Medicare that pays for outpatient medical care, such as doctor visits, lab tests, diagnostic tests like an ECG, and physical therapy. The providers who deliver this care bill Medicare with **professional claims**.

### How a Part B claim moves

1. **Billing:** the provider sends a claim listing the patient, the provider, the service (procedure code), the reason for it (diagnosis code), the units and the charge.
2. **Checking:** the payer confirms the patient was covered, the provider was enrolled, and the codes and units follow Medicare billing rules.
3. **Decision:** the claim is paid, denied, or paid and later reversed.
4. **Remittance:** the payer sends the decision back to the provider in an 835 remittance, with a reason code for any amount not paid.

### Where payment integrity happens

| Stage | When | What it does |
|---|---|---|
| **Prepayment review** | Before money goes out | Automated edits check each claim and either deny it or send it to a reviewer |
| **Post-payment review** | After a claim is paid | Analysts find paid claims that broke a rule and recover the overpayment |
| **Provider education** | Ongoing | Providers with repeated billing errors are taught the rules, so future claims are correct |

Prepayment review is the cheapest place to stop an error. Post-payment recovery costs staff time, and some overpayments are never recovered. Education reduces errors at the source.

---

## Healthcare terminology

### Claims and codes

| Term | What it means |
|---|---|
| **Beneficiary (member)** | A person enrolled in Medicare |
| **Professional claim** | A bill for a provider's own services, sent electronically as an 837P or on paper as a CMS-1500 form |
| **Carrier claim** | CMS's name for a Part B professional claim. The project's claim files follow the CMS carrier claim layout |
| **NPI** | National Provider Identifier: the unique 10-digit ID every US provider bills under. The last digit is a check digit, which is how mistyped NPIs are detected |
| **Rendering provider** | The provider who performed the service |
| **Referring (ordering) provider** | The provider who ordered the service. In this project, lab and therapy claims must list one |
| **CPT / HCPCS code** | The code for the service billed. CPT codes (such as 99213) are part of the wider HCPCS code set |
| **ICD-10-CM code** | The diagnosis code that explains why the service was needed |
| **Screening diagnosis** | A diagnosis for a routine check with no symptoms, such as Z00 (general exam) or Z13 (screening). It does not support a diagnostic test on its own |
| **Modifier** | A two-character code that adds detail to a procedure code. **GP** marks a service delivered under a physical therapy plan of care. **59** marks a service as distinct from others billed the same day |
| **Units** | How many times a service was performed, for example the number of 15-minute blocks of therapeutic exercise |
| **Place of service** | A code for where the service happened, such as 11 for a doctor's office |

### Rules and payment

| Term | What it means |
|---|---|
| **Part B coverage period** | The dates a beneficiary is enrolled in Part B. Services outside this window are not covered |
| **Provider enrollment** | A provider must be enrolled in Medicare on the service date to be paid |
| **Timely filing** | A Medicare claim must be filed within 1 year of the service date |
| **Medical necessity** | A service must be reasonable and needed for the patient's diagnosis |
| **Fee schedule** | Medicare's list of the allowed amount for each procedure. This project also stores a maximum number of units per day for each code |
| **Allowed amount** | The most Medicare will pay for a service, before patient cost sharing |
| **Deductible, coinsurance, sequestration** | Amounts taken off the allowed amount: the patient's yearly deductible, the patient's share (usually 20% for Part B), and a small mandatory federal payment reduction |
| **Improper payment** | A payment that should not have been made or was made in the wrong amount. CMS measures this every year through its CERT program |
| **Overpayment** | Money paid on a claim that should have been denied or paid less. The payer can ask the provider to return it |

### Payer response

| Term | What it means |
|---|---|
| **835 remittance** | The standard electronic file a payer sends back to the provider, showing what was paid, denied or adjusted for each claim |
| **Paid** | The payer paid the claim |
| **Denied** | The payer refused the claim and paid nothing |
| **Reversed** | The payer paid the claim, then took the payment back. In the 835 this shows as claim status code 22 |
| **Pending** | The payer has not decided yet |
| **CARC** | Claim Adjustment Reason Code: the standard code that explains why a claim was not paid in full, such as 18 (duplicate) or 29 (timely filing expired) |
| **RARC** | Remittance Advice Remark Code: an extra note that adds detail to a CARC |

### Review and recovery

| Term | What it means |
|---|---|
| **Prepayment edit** | An automated rule that checks a claim before payment, such as "the service date is after the patient's date of death" |
| **Hard edit (auto-deny)** | An edit trusted enough to deny a claim with no human review. In this project: precision of 98% or higher |
| **Soft edit (manual review)** | An edit that only sends the claim to a reviewer, because it is sometimes wrong |
| **Medical record review** | A reviewer reads the provider's documentation to decide whether the claim was valid |
| **Targeted Probe and Educate (TPE)** | A CMS program that reviews a sample of claims from providers whose billing stands out from their peers, then educates them on the errors found |
| **Recovery worklist** | A list of paid claims that fail an edit, ranked so reviewers work the largest amounts first |

---

## Analysis terminology

| Term | What it means |
|---|---|
| **Decided claim** | A claim the payer paid, denied or reversed. Pending claims are left out of every KPI, because their outcome is unknown |
| **Refused claim** | A claim the payer denied or reversed. These are treated as the improper claims |
| **Valid claim** | A claim the payer paid |
| **Flagged claim** | A decided claim that fails at least one of the 10 edits. It counts once, even if it fails several |
| **Final status** | One outcome per claim, built from all of its 835 rows. A claim paid and later reversed ends as reversed |
| **Rate per 1,000 claims** | A count divided by claims and multiplied by 1,000. It lets periods or groups of different sizes be compared fairly |
| **Backtest** | Running the edits on past claims, where the payer's decision is already known, to measure how well they would have worked |
| **Payer decision as benchmark** | The edits are scored against what the payer actually did. If the payer made a mistake, the edit is marked wrong even when it was right |
| **Precision threshold** | The minimum precision an edit needs before it may deny claims on its own (98% here). It is a business choice, not a statistical result |
| **Peer group** | Providers in the same specialty, who bill similar services |
| **Peer outlier** | A provider whose flag rate is significantly above their peer group's, based on the z-test below. It marks a provider for billing education, not a finding of fraud |

### Confusion matrix

Each decided claim falls into one of four groups, comparing the edits with the payer's decision.

| | Payer refused the claim | Payer paid the claim |
|---|---|---|
| **Edit flagged it** | True positive: an improper claim caught | False positive: a valid claim wrongly flagged |
| **No edit flagged it** | False negative: an improper claim missed | True negative: a valid claim correctly left alone |

* **Precision** answers: when an edit flags a claim, how often is it right? A false positive becomes a wrongful denial, so automatic denial needs high precision.
* **Recall** answers: of all improper claims, how many did the edits catch? A false negative becomes an improper payment.
* **Why not accuracy?** About 93% of claims are paid. An edit that flags nothing would score 93% accuracy while catching no improper claims, so accuracy hides exactly the errors this project is about.

---

## Statistical method: peer outlier z-test

### What it is used for

The z-test for a proportion checks whether a provider's flag rate is truly higher than their specialty's, or whether the gap could be ordinary random variation. A provider with 10 claims and 2 flags has a 20% flag rate, but that could easily be chance. The test takes claim volume into account.

### Hypotheses

* **Null hypothesis (H0):** the provider's flag rate is the same as their specialty's. Any gap is random variation.
* **Alternative hypothesis (H1):** the provider's flag rate is higher than their specialty's.

### Test statistic

| Step | Formula |
|---|---|
| **Peer flag rate (p)** | `Specialty's flagged claims ÷ Specialty's decided claims` |
| **Expected flagged claims** | `Provider's decided claims (n) × p` |
| **Standard deviation** | `√(n × p × (1 − p))` |
| **z-score** | `(Provider's flagged claims − Expected) ÷ Standard deviation` |

The z-score says how many standard deviations a provider sits above (positive) or below (negative) the number of flags expected for their specialty.

### Decision rule

* **Significance level (alpha):** 0.05, a 5% chance of wrongly flagging a provider whose billing is normal.
* **Critical value:** `1.96`, the cut-off at the 95% level.
* **Conclusion:** if `z > 1.96`, reject H0 and mark the provider as a peer outlier. Otherwise, the provider is within the normal range for their specialty.
* **Minimum volume:** the provider needs at least 30 decided claims for the test to apply.

### Worked example

Two physical therapists, compared with the physical therapy flag rate of 10.63%:

| | Galloway | Petrakis (David) |
|---|---:|---:|
| **Decided claims (n)** | 466 | 820 |
| **Flagged claims** | 128 | 63 |
| **Flag rate** | 27.5% | 7.7% |
| **Expected flagged claims (n × 10.63%)** | 49.5 | 87.2 |
| **Standard deviation** | 6.65 | 8.83 |
| **z-score** | (128 − 49.5) ÷ 6.65 = **11.80** | (63 − 87.2) ÷ 8.83 = **−2.74** |
| **Conclusion** | Reject H0: peer outlier | Do not reject H0: below peers |

Both providers sit in the top 25% of all providers by flag rate, because physical therapy has a higher flag rate than other specialties. The peer comparison separates them: Galloway has far more flags than her peers, while Petrakis has fewer.

### Limits

* The test uses a normal approximation, which is less reliable when expected flagged claims are under 5. Providers in that range need a claim sample before outreach.
* With 120 providers each tested at the 95% level, a few could pass by chance. That is one more reason to confirm with a claim sample before outreach.

---

## Power BI KPI definitions and formulas

Every KPI below is a DAX measure in the Power BI report. Each one counts decided claims only and updates with the report's filters.

### Denials

*Report pages: Summary, Denial Overview*

| KPI | Definition | Formula |
|---|---|---|
| **Denial rate** | Share of decided claims the payer denied | `Denied claims ÷ Decided claims` |
| **Change in denial rate (pts)** | How much a reason's denial rate moved between years, in percentage points | `Denial rate in latest year − Denial rate in first year` |
| **Documentation denial share** | Share of denials that need medical records to judge | `Medical necessity and missing information denials ÷ Denied claims` |

### Prepayment edits

*Report pages: Summary, Prepayment Edits*

| KPI | Definition | Formula |
|---|---|---|
| **Claims flagged** | Decided claims that fail at least one edit | `Count of flagged decided claims` |
| **Improper claims caught (recall)** | Share of improper claims the edits stop before payment | `Flagged refused claims ÷ Refused claims` |
| **Precision** | Share of flagged claims that were truly improper | `Flagged refused claims ÷ Flagged claims` |
| **Valid claims flagged** | Flagged claims the payer paid (false positives) | `Count of flagged paid claims` |
| **Missed denials** | Denied claims no edit flagged (false negatives) | `Count of denied claims not flagged` |
| **Edit recommendation** | Whether an edit can deny on its own | `Auto-deny if precision ≥ 98%, otherwise manual review` |

### Routing

*Report page: Prepayment Edits*

Routing auto-denies claims from edits at 98% precision or higher and sends the rest to manual review. Each KPI is compared with handling every flagged claim the same way.

| KPI | Definition | Formula |
|---|---|---|
| **Auto-denied claims** | Flagged claims that fail at least one auto-deny edit | `Count of claims failing an edit with precision ≥ 98%` |
| **Claims sent to review** | Flagged claims a person reviews | `Flagged claims − Auto-denied claims` |
| **Review cost** | Cost of manual review | `Claims sent to review × Cost per review` ($18, adjustable in the report) |
| **Review cost reduction** | Saving from routing versus reviewing every flagged claim | `1 − (Review cost with routing ÷ Review cost of all flagged claims)` |
| **Valid claims denied** | Paid claims that automatic denial would deny | `Count of auto-denied claims the payer paid` |

### Provider education

*Report pages: Summary, Provider Focus*

| KPI | Definition | Formula |
|---|---|---|
| **Flag rate** | Share of a provider's decided claims that fail an edit | `Provider's flagged claims ÷ Provider's decided claims` |
| **Peer flag rate (Specialty average)** | Flag rate of all providers in the same specialty | `Specialty's flagged claims ÷ Specialty's decided claims` |
| **Expected flagged claims** | Flagged claims a provider would have at their specialty's rate | `Provider's decided claims × Peer flag rate` |
| **Peer z-score** | How far a provider's flagged claims are above expected, in standard deviations | `(Flagged − Expected) ÷ √(Decided claims × Peer flag rate × (1 − Peer flag rate))` |
| **Peer outlier providers** | Providers significantly above their specialty peers | `Count of providers with z-score > 1.96 and at least 30 decided claims` |
| **Flagged claims from peer outliers** | Share of flagged claims that come from peer outliers | `Peer outlier flagged claims ÷ All flagged claims` |

### Overpayment recovery

*Report pages: Provider Focus, Recovery Claims*

| KPI | Definition | Formula |
|---|---|---|
| **Paid claims to recover** | Paid claims that fail at least one edit | `Count of flagged paid claims` |
| **Amount to recover** | Money paid on those claims, before review | `Sum of paid amount on flagged paid claims` |
| **Main issue** | The single edit used to label a recovery claim when it fails several | The first edit that fires, in a set priority order |
