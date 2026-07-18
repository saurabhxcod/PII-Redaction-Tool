# PII Redaction Tool

Redacts personal information contained in the `.docx` file and
replaces them with realistic **fake** counterparts, ensuring that each
real-life entity will have the same substitute in all locations
within the file.

## Files

| File                  | Description                                                                                                                                                                                                                              |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `redactor.py`         | The core detector and redactor engine (via `PIIRedactor` class).                                                                                                                                                                            |
| `redact_docx.py`      | Command-line interface (CLI): runs the redactor on a `.docx` document.                                                                                                                                                                     |
| `eval/test_corpus.py` | A hand-annotated test corpus with both positive (all 8 categories of PII) and negative examples.                                                                                                                                               |
| `eval/run_eval.py`    | Measures precision, recall, F1, accuracy against the test corpus above.                                                                                                                                                                      |
| `redacted_output.docx`| The final redacted output document.                                                                                                                                                                                                     |
| `audit_log.json`      | The log of all (original → fake) substitutions made during the real run


**Run it yourself:**
```bash
python redact_docx.py input.docx output_redacted.docx audit_log.json
python eval/run_eval.py
```

## Approach: hybrid regex + NER

The reason I didn't use any one method is that the eight categories of PII
data break down very neatly into two completely separate challenges:

**1. Structured PII data → regex, since it has a definable, fixed structure.**
Phone, email, SSN, credit card number, IP address, and DOB have all have
a defined structure. For these, I used regex to capture specific formats,
rather than building an ML model which would take more time, and also be
less precise, than a well-defined regex:
- **Credit Card**: This is done by using **Luhn checksum validation**, so that a
randomly generated 16 digit number won't trigger the regex just because
it has the correct format.
- **Date of Birth**: Only triggers when there is a **Birth-context keyword** like
"DOB", "Date of Birth", "Born On/Born In".
- **Address**: This is done by using a combination of keywords and zip code
matching – a line/sentence that contains a address-related keyword (Road,
Society, Floor, Village..) *as well as* a six digit PIN code in India or
five digit ZIP code in USA is classified as an address.

**2. Unstructured PII → spaCy NER (`en_core_web_sm`).**
Names and firm names lack any particular formatting — there’s no way to regex
your way to a pattern like “this capitalized phrase is someone’s name.”
I used spaCy’s `PERSON` and `ORG` entity types for these, along with a bit of
a filter layer above them (see "Precision decisions" below), since the actual
financial/legal document turned out to be filled with defined terms written
in Title Case, which a generic NER model was happy to identify as companies.

**3. Reliable Fake Name Generation.** Every identified span was replaced with
a [Faker](https://faker.readthedocs.io/) generated name, after going through
a cache-based layer (`FakeMapper`) using the case- & whitespace-insensitive
form of the entity type combination as the key, seeded for reproducibility.
This means that all three forms of "Rajesh Kushal Hegde",
"RAJESH KUSHAL HEGDE", and "Rajesh Kushal Hegde" (all of which actually
appear in the document in question) would get mapped to the exact same
fake name, with its casing adjusted to match the original (Title Case /
ALL CAPS).

**4. Overlap Resolution** If there is any overlap between structured regexes and NER matches, then the structured regex always wins. In case of NER overlaps, the addresses are resolved first before names/organizations as address spans will contain multiple tokens, which can then be split up by the presence of a name in it.

## Precision decisions (explicit, as per the assignment's "Order/Ticketnumber" example):

The following have been excluded from being considered as PII and hence not redacted, in line with the assignment's own example that order/ticket numbers should **NOT** be treated as PII:
- Order Numbers, Ticket IDs, ISINs, CINs (Corporate Identity Numbers) –
  These are publicly available registration numbers and not personal data.
- Regulators & statutory bodies like SEBI, BSE, NSE, RBI, RoC, the
  Companies Act etc. – These are governmental bodies/organizations and
  hence cannot be classified as "companies" as per the definition given
  in the assignment.
- Legal/financial terms that occur as defined terms in this genre of
  documents ("the Offer", "the Board", "Promoter Group", "Registered
  Office") – capitalized as defined terms in contracts.

Redacting the company names was something that I **have** done. The assignment says explicitly that "company names" need to be redacted, and despite the fact that it will make it much more difficult to understand the document without the context of other documents, I have decided to go ahead with it as this is a known choice; in a production version of this program, there would probably be an option for excluding the "home" company.

## Known limitations / false positives & negatives

This is the most crucial section to be completely honest about the trade-offs 
(as seen in the `EVALUATION_REPORT.md` file containing figures):

1. **ORG precision is by far the weakest subcategory (~55-60% on the real
   document compared to 100% on my own synthetic test dataset).** The actual
   IPO prospectus document is an adversarial case for general NER: it is packed
   with Title-Case words ("Registrar of Companies", "Fraudulent Borrower",
   "Extra Budgetary Resources") that may *appear* to be organizations to a small
   general-purpose model but are just legal jargon/defined terms. I tried to
   fix this using a denylist growing from manual spot checks, but there are
   limitations to denylisting - a domain-specific NER model would work much
   better here.
2. **PERSON precision is good (~85-90%)** but not perfect; a few examples of
   NER spans truncated and role+name combinations ("Lambert
   Shareholder", "PAT CAGR") do get past.
3. **Addresses are keyword-gated:** If an address does not contain one of the
   keywords on my list (Village, Road, Society, Floor, Wing, Farms,
   ...) along with a postal code, it won't be picked up. In the course of
   testing I discovered and corrected one recall bug: Indian PIN codes in
   this document are often formatted with a **space in the middle**
   ("410 501" instead of "410501") which my initial regex didn't pick
   up at all.
4. **Table of contents / header text** sometimes confuses the NER (an
   all-caps header with no real sentence structure) causing a few odd
   false positives here. I corrected the ones I saw but this is just a
   structural problem with the use of sentence-trained NER on nonsentences.
5. There are **zero** true positives for **SSN / Credit Card / DOB /
    IP address** in the document (this is a real Indian regulatory filing,
    so this is to be expected – no real prospectus has these).
    I tested these four entity types against the synthetic test corpus,
    where they had 100% precision/recall; there was nothing to
    measure their performance against in the deliverable document.
6. **Formatting at the run level is simplified.** In order to catch entities
    which are split between several "runs" (Word likes to split one word
    into several runs), I am redacting entire paragraph text and collapsing
    the runs of each paragraph into the first one. This means that formatting
    inside the redacted paragraph will be lost, although the formatting of
    paragraphs themselves (such as alignment and style) as well as tables
    remain intact.

## Expanding to a new PII type

Simply create a new regex/priority addition to the `PIIRedactor.PRIORITY`
dictionary and detection function for structured format or a new ORG/PERSON
filter function in `_find_ner()` (for unstructured formats that spaCy's
model can recognize). Then just create a new `_generate()` function in
`FakeMapper` for its fake value generation code. No modifications are required
for the overlap resolver or auditing code as it operates generally via the
`Span` data class.
