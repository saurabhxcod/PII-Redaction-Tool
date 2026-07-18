# Evaluation Report

## Methodology

Two tests were conducted as complementary approaches to this task,
as the true document for evaluation does not contain any true
annotations of PII information and, being a true publicly available
regulatory report, obviously does not contain any of the 4 out of 8
PII categories (SSN, Credit Card number, DOB, IP address).

### 1. Labeled synthetic data set (`eval/test_corpus.py` and `eval/run_eval.py`)

A labeled corpus with 18 examples of all 8 PII categories and 6
"hard negative" distractors such as order/ticket numbers, CIN/ISIN
numbers, SEBI/BSE/NSE acronyms, non-DOB date, non-Luhn digit string,
and 6-digit number without an address context, reflecting the guidance
given in the assignment about "Order"/"Ticket" numbers.

The detected spans are compared to ground truth by **label + ≥50% span
overlap**, unmatched ground truth spans are false negatives,
unmatched detections are false positives. The **character-level accuracy**
measure is also computed (all characters from the whole corpus are labeled
as PII/not-PII according to ground truth and according to predictions)
as the classical "accuracy" measure.

To run: `python3 eval/run_eval.py`

### 2. Real document evaluation (manual spot check + recall proxy)

As there was no ground truth for the real prospectus, the precision was
estimated by taking **random sample of 50 detections each** from PERSON and
ORG (the most difficult categories to detect using NER approach) and
manually classifying each detection as true or false positive.
Recall for the two structured categories that actually appear in the real
prospectus (EMAIL, PHONE) was evaluated by comparing the output of the
tool with the output of an **independent unfiltered baseline regex** run
on the same extracted document text.

## Results — Synthetic Test Set

| Category | TP | FP | FN | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| PERSON | 4 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| ORG | 2 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| EMAIL | 3 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| PHONE | 3 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| ADDRESS | 2 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| SSN | 1 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| CREDIT_CARD | 2 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| DOB | 2 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| IP_ADDRESS | 1 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| **OVERALL** | **20** | **0** | **0** | **1.00** | **1.00** | **1.00** |

**Character-level Accuracy: 95.4%** (1574/1650 characters classified PII/
non-PII). The tool got a perfect span-level accuracy score, despite
this not being reflected in the character-level result since the
span-level assessment allows for some leeway in span boundaries,
which isn’t tolerated in character-level evaluation — an address span
that doesn’t have an exact ground-truth match loses points at the
character-level evaluation.

All 6 examples of hard negatives (order/ticket numbers, CIN/ISIN,
SEBI/BSE/NSE codes, non-birth date, Luhn-invalid digit sequence,
6-digit numeric sequence) resulted in **no false positives**
at all.

**Caveat:** this is a tiny, hand-picked set of examples, and some of them
have been put on denylist just because they showed up as false positives
while developing the tool. Getting all of them right means that the tool
works for patterns that I *thought of testing for* — not for any random
new document. Take a look at the results from real documents below.

## Results — Real Document (Red Herring Prospectus)

Category breakdown of the final redaction run (908 total replacements):

| Category | Count |
|---|---|
| ORG | 451 |
| PERSON | 303 |
| EMAIL | 70 |
| PHONE | 49 |
| ADDRESS | 35 |
| SSN / CREDIT_CARD / DOB / IP_ADDRESS | 0 (none present in source) |

### Estimated precision (manual review of random 50-item samples)

| Category | Precision estimate | Additional info |
|---|---|---|
| PERSON | **84%** (42/50) | The main reason for mistakes is that partial NER span unites name and adjacent role word ("Ramos Shareholder", "Rajesh Branch") |
| ORG | **60%** (30/50) | The main problem is Title-Case defined financial/legal terms and governmental schemes (e.g., "Corporation Finance Department Division", "National Electricity Plan"), which aren't organizations and appear to be such in the eyes of a generic NER |
| EMAIL | 100% in checked samples | Clear structure |
| PHONE | 100% in checked samples | Once a keyword /`+` prefix condition was introduced to exclude the year and registration number FP |
| ADDRESS | 100% in checked samples (35 manually checked) | All of them are actual addresses |

**The fact that the synthetic corpus PERSON/ORG precision was 100%
while the actual document precision was ~84%/~60% constitutes the
most important finding from this experiment.** This is indicative of an
actual limitation to general-purpose NER on adversarial, specialized
legal/financial texts and not a flaw in the setup of my experiment;
no tuning using a curated corpus can close this gap, as a denylist
can only identify what someone thought to check for in the first
place. In this particular document, the effective ORG precision
was almost the same as flipping a coin.
### Estimated recall (structured categories, via independent baseline)

| Category | Baseline (naive regex) unique hits | Caught by tool | Missed |
|---|---|---|---|
| EMAIL | 26 | 40 (superset) | **0** |
| PHONE (+91-prefixed) | 14 | 33 (superset) | **0** |

Unique matches from the tool beat out the baseline in number since the tool’s
telephone pattern includes additional Indian phone numbers without a `+91`
prefix that weren’t accounted for by the baseline regex. The lack of false negatives
on the part of the tool against the baseline for these two types is an indication
of solid (though not complete) recall in these two categories on this particular
document.

A legitimate, documentable **recall bug has been found and patched** during this
test run: PIN codes for India in the source document are often formatted using
a space between the digits (for instance "410 501" instead of "410501"), something
that the initial 6 consecutive digit regex failed to pick up. Fixing this has increased
the amount of ADDRESS finds in the actual document from 3 to 35.

Recall for PERSON/ORG on the actual document could not be measured
independently (not feasible to annotate by hand all 1,000+ names/
companies mentioned in a 500-page document in the scope of this
assignment), but random checks showed that the family of the promoter
("Kushal Hegde" and variants thereof) were always found irrespective of
capitalization (Title Case, all caps, middle name present or not).

## Summary

| Metric | Synthetic corpus | Real document (estimated) |
|---|---|---|
| Overall precision | 1.00 | PERSON ~0.84, ORG ~0.60, structured types ~1.00 |
| Overall recall | 1.00 | EMAIL/PHONE ~1.00 (vs. baseline); PERSON/ORG not fully measurable |
| Character-level accuracy | 0.954 | N/A (no ground truth) |

The bottom line: **The tool is good at identifying structured PII
(email, phone, address, and even — only synthetically validated —
SSN, credit card, DOB, and IP), person names; the weakness lies
in detecting company names**, because it's really hard to distinguish
names of proper organizations from capitalized legal terminology
using a limited-size NER model. Check out `README.md` for
recommended changes to use in production (Presidio with custom
recognizers or domain-specific NER model).
