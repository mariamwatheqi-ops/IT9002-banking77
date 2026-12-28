# Annotation guidelines – Banking77 entity tagging (IT9002 Task 2, Option A)

**Goal:** mark the details in a customer message that help route or resolve it. Annotate spans of text exactly as they appear.

**How to use `annotation_pool.xlsx`**
1. Column `auto_prelabel` holds rule-based suggestions (read-only reference). Column `final_annotation` starts as a copy. **Edit `final_annotation`**: delete wrong spans, fix wrong types, add missing spans.
2. Format: `TYPE=text span; TYPE=text span` (exact text as in the query, case as written). Leave empty if the query has no entities.
3. Use `notes` for doubtful cases (these become examples for the report's annotation section).
4. Declare in the report that the pool was pre-labelled by regular-expression rules (the same rules form the rule-based baseline) and corrected by hand. To reduce anchoring, annotate the 60-query consistency sample (see below) **blind**, with the `auto_prelabel` column hidden.

| Type | What to mark | Examples | Do NOT mark |
|---|---|---|---|
| `CARD_TYPE` | kind of card or card network | *virtual card*, *disposable card*, *Visa*, *American Express* | the bare word "card" |
| `PAYMENT_METHOD` | way money moves or is accessed | *Apple Pay*, *ATM*, *direct debit*, *cheque*, *bank transfer*, *contactless* | "the app", "online" |
| `AMOUNT` | number with a currency symbol or unit (the whole phrase) | *$20*, *50 pounds*, *£1* | numbers that are not money (card numbers, "3 times") |
| `CURRENCY` | a currency named without an amount | *euros*, *USD*, *pound to ruble* (mark each currency) | currency inside an AMOUNT span |
| `LOCATION` | country, region or place | *UK*, *Europe*, *China* | the word "abroad" |
| `MERCHANT_TYPE` | kind of shop or business | *grocery store*, *restaurant*, *hotel* | named brands (none expected in this data) |
| `DURATION` | time length or time reference | *2 weeks*, *three days*, *yesterday* | vague words like "recently", "soon" |

**Rules**
* Longest sensible span; do not include articles ("a", "the") unless inside the span (*a week* is fine).
* Each span gets one type. If two types fit, choose the more specific and write the reason in `notes`.
* Repeated mentions in one query are each marked.
* Mark meaning, not just keywords: "I withdrew 20 quid" → `AMOUNT=20 quid` (colloquial currency).

**Consistency check (needed for the report):** after finishing, wait at least a day, then re-annotate 60 randomly chosen queries blind and compute Cohen's kappa or entity-level F1 between your two passes.
