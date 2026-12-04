# ServicePromise AI — MVP correction plan

Date: 2 November 2026. Status when written: local technical prototype T0–T1 completed, and Azure OpenAI compared with the rules parser. Details: [pilot results](CATALOG_PILOT_RESULTS.md). Review by a real recipient, measurement of manual work, and a store import were still to do. The new path was not deployed in the public application.

Decision after the pilot: pause investment in T2–T5 until real data shows an AI advantage over rules. On the 60 synthetic cases both methods reached 60/60 matching decisions. Gate G1 was not met.

Later technical work continued and is recorded in [release progress](RELEASE_PROGRESS.md). This file keeps the 2 November 2026 plan.

## 1. Product decision and hypothesis

Change the demonstration service "a marketing brief for 12 USD" into preparation of a product catalogue from supplier data. Keep ServicePromise AI as the working name and keep the technical base for orders, payments, and the event history.

Target user: someone running a small shop, or preparing catalogues for several shops, who currently retypes and tidies supplier information by hand.

Value hypothesis: the user receives an import file, a problem report, and a clear settlement for delivered items. Total preparation and review time should be shorter than manual work. Demand, price, and time saved are not yet confirmed.

MVP promise: "We will prepare the agreed catalogue items to the schema shown. We will try to correct errors. For undelivered items we will return the share of the fee assigned to them." The promise does not cover error-free product information, sales growth, or legal compliance of the offer.

## 2. Scope of the first version

- One service, one seller, and one batch of up to 20 simple products.
- Input: UTF-8 CSV, at most 256 KiB, with fixed columns `source_id`, `sku`, `name`, `price`, `currency`, `supplier_text`. Name, SKU, price, and currency are source values supplied by the user. The description may contain unordered attributes.
- One product-price currency per batch, chosen explicitly in the form. The service settlement currency is separate. Sandbox uses USD. Product prices are not converted.
- AI extracts and normalizes a limited attribute set: color and material. Each value is attached to a literal source fragment. Missing information stays empty. Guesses are not data.
- Contract `catalog-v1` sets the required fields and attributes before the quote. The first version handles simple products from one narrow assortment. Home textiles are the validation example. Arbitrary categories are not promised.
- Output: a CSV of accepted items, a separate rejection and evidence report, and a batch settlement. Rejected items do not enter the file intended for import.
- One export profile for new simple Shopify products, as drafts. Exact headers, field dependencies, and attribute mapping are settled against a current Shopify sample file and checked with a real test import. Until then the claim is "a file matching our schema", not confirmed Shopify importer compatibility.
- Attributes go into agreed tags, for example `color:blue`, not into metafields created automatically. The source description is kept after safe export preparation. Advertising copy is out of this version.

Out of scope: product variants, images, OCR or PDF, fetching supplier pages, editing an existing catalogue, publishing through a store API, translation, a multi-seller marketplace, subscriptions, and production money.

## 3. Acceptance conditions and guarantee limits

| Check | How it is done | Effect |
| --- | --- | --- |
| Valid input | CSV parser, limits, unique identifiers, required values, Decimal price, matching currency | Explicitly invalid rows are excluded before payment; the user sees the reason |
| Critical data preserved | Compare SKU, price, and currency with the immutable source after a strictly defined normalization | A mismatch blocks acceptance of the item |
| Item completeness | Every field required by the accepted `catalog-v1` contract | A gap means a repair, then non-delivery |
| Attribute evidence | A source fragment exists in `supplier_text`; normalization uses an explicit vocabulary, and the match checks the right fragment | An unconfirmed attribute does not pass |
| Ambiguity | Conflicting values, or no unambiguous mapping to an allowed value | `needs_review`; after the automatic attempt the item stays undelivered |
| Export | Matching headers and dependencies, correct encoding and quoting, unique export identifiers, controlled draft status | A bad file is not a finished delivery |
| AI suggestion | Optional comment on uncertainty | Does not set payment status or the refund amount |

A quote that occurs in the source does not prove that the meaning was assigned correctly. That is why vocabularies and categories stay narrow, agreement is measured on data described by a human, and a quote check is not presented as proof of product truth.

Remove the 0–100 average score as the basis of settlement, the threshold of 70, word-count and heading conditions, and percentage penalties for text formatting. Policy `v1` remains the historical policy of earlier orders. Those terms are not recalculated backwards.

## 4. Pricing and refunds

1. The input check lists allowed and rejected rows. The user approves the exact list of items covered by the service.
2. The server stores an immutable snapshot of the input, contract, export profile, items, unit prices, and attempt limit. Changing the data requires a new quote.
3. The demonstration price is 1 USD per item. That is a test parameter, not a verified market price. Amounts are stored in cents. Product prices are handled separately.
4. After payment is confirmed, processing and validation run. Each item has at most one repair beyond the first pass. The repair receives concrete error codes. Source data stays unchanged.
5. Items that do not meet the contract after that attempt are undelivered. In the MVP, `needs_review` does not block settlement indefinitely and is treated as non-delivery. An operator cannot manually reduce the refund after purchase.
6. The refund is the sum of the prices of undelivered items. Example: 20 × 1 USD, 18 accepted, 2 undelivered, so a 2 USD refund. Complete non-delivery is a full refund. The 50% cap is not used.
7. An AI provider error is an execution failure, not a low quality score. After a bounded retry, unfinished items are eligible for a refund. Stored, correctly delivered items are not generated again.
8. When the shared export file is invalid, rebuild it from stored data first. If a correct file cannot be delivered within the job budget, treat the whole delivery as failed.
9. A job has a configurable execution budget and recoverable state. Start with 10 minutes per batch. That is an operational limit and the moment undelivered items are finalized, not a promise of model speed. If the application is unavailable, settlement happens after it resumes. A guaranteed transfer deadline is not advertised.

The MVP makes one final decision and at most one refund for a given batch. A repeated PayPal call uses the same stored operation and amount. Changing the decision after finalization would need a separate process, which is out of scope for this version.

Charging before the work matches a batch-processing service that can partially fail to deliver. That is also a hypothesis to check with a user. If recipients prefer to settle only after the result, compare an authorize-then-capture variant. Do not choose refunds only for the demonstration effect.

## 5. Stages and exit criteria

| Stage | Work and result | Done when | Active-work estimate |
| --- | --- | --- | --- |
| T0 — need and contract | Two sample files from one assortment; a manual reference result; conversations with 1–2 recipients if access exists; a frozen schema and acceptance terms | We can say who does this work, what they correct by hand, and what result they would pay for. Examples show a need for language processing, not only renamed columns | 2–3 h plus waiting for materials |
| T1 — AI value trial | Local tool: extraction, evidence, validation, one repair, export. No payment | A human review shows labor saved and no missed changes to critical fields. If the tool needs similar or greater work than manual preparation, return to scope | 3–5 h |
| T2 — orders and settlement | Batch and item model, stored contract, migration, durable job state, a pure settlement function | Work can resume after a restart. Parallel requests do not start a second job or a second settlement | 4–6 h |
| T3 — product screen | CSV upload, preview, quote, item results, source versus result, file download, and the settlement amount | A user completes the path and can tell demonstration data, real AI, and refund status apart | 3–4 h |
| T4 — verification before PayPal | A described case set, a Shopify import trial, time measurement including review, tests of errors and settlement boundaries | Gate G1 below is met. Otherwise correct the scope and do not add payment integration | 2–3 h |
| T5 — PayPal Sandbox | Checkout and capture, a real partial and full refund, recovery of uncertain responses, status confirmation | Documented tests of full and partial delivery, timeout, and a repeated request. No pending refund is marked completed | 3–5 h |
| T6 — deployment and submission | Migration check, Azure deployment, demo scenario, README, public repository, and a video | The whole scenario works on the deployment, and the description matches real capabilities | 2–3 h |

About 19–29 hours of technical and preparatory work in total. The estimate does not include waiting for samples, access to a test store, sign-in, or unexpected provider problems. Update it after T1. With a 10–15 hour budget, do T0–T1 first and then decide on further investment. Do not promise the whole scope in that time.

### G1 — conditions for starting PayPal integration

- A set of 60 products: 20 simple, 20 with messy descriptions, 20 with gaps, contradictions, and edge data. Synthetic materials are labeled. They are not presented as evidence of demand. At least 20 cases are held out and are not used to tune prompts or vocabularies.
- For each case a human sets the expected values, source fragments, and the acceptable outcome: accepted, excluded before purchase, or undelivered after processing.
- On the held-out set there is no incorrectly accepted SKU, price, or currency. That is a small-sample result, not a promise of zero production risk.
- At least 90% of items with complete and unambiguous data pass after at most one repair. The denominator and the exclusion count are reported, so the score is not improved by hiding hard items.
- Uncertain or contradictory data is not exported as confirmed. False rejections are recorded too. A tool that returns everything does not meet the goal.
- On the same data, automation time including review and corrections is at least 40% shorter than manual preparation. That is a test target, not a current result and not a marketing claim.
- One real import into a test store confirms the agreed profile. Without store access, do not move from "matches our schema" to "confirmed Shopify integration".
- Amounts match the result for 0%, partial, and 100% non-delivery. Rows rejected before purchase are not charged. The customer sees the rules before checkout.

## 6. Map of changes in the current code

| Area | Planned change |
| --- | --- |
| `backend/app/config.py` | Separate `AI_MODE=fixture\|azure` from `PAYMENT_MODE=demo\|sandbox`. Allow a controlled test of real AI without PayPal. The Sandbox plus fixture combination is available only in tests. Paid AI actions still require authorization and a usage limit |
| `backend/app/quality.py` | Retire brief generation from the new path. Add extraction, validation, export, and deterministic settlement modules. Validators do not call the model |
| `backend/app/db.py` | Add separate tables for `CatalogJob`, `CatalogItem`, attempt records, and the final settlement. Store the source, its hash, the contract version, the quote, validation errors, attempt history, and financial identifiers |
| Migrations | Introduce a versioned migration. `create_all` alone is not enough. Take a SQLite copy and try the migration on that copy. Do not recalculate historical v1 orders with the new rules |
| `backend/app/main.py` | Add a separate API path `/api/catalog/jobs`: prepare and quote, confirm the contract, checkout and capture, run, read status, files, and settlement. Quote and amounts always stay on the server |
| Job execution | For one instance, use durable queue records and one bounded worker in the application. Write before an external call, write the result of each finished item, resume after restart, and recognize expired work. Do not hold a SQLite transaction across AI or PayPal calls |
| `backend/app/paypal.py` | Keep the OAuth, Orders, and Payments base, change the service description, and attach the new amount snapshot. Persist the operation intent before the call. Check the provider result and resource after an uncertain response. Account for idempotency-key rules and retention |
| `frontend/src/main.tsx` | Replace the brief, the 70/100 indicator, and percentage penalties with batch views. Split components and types: import, quote, results, evidence, settlement. Show what was delivered, why something was rejected, and whether the refund is required, sent, pending, or confirmed |
| `backend/tests/` | Add tests for rules, settlement, retry and restart, job isolation, and provider errors. Keep the model evaluation set separate from tests that use mocks |
| README and deployment | Update the promise, scope, sources, and instructions. Report model-test results, mock-test results, and real Sandbox tests separately. Infrastructure expansion is not the first task |

A durable worker in one instance is an MVP compromise, not an architecture for scale. Resume can repeat an AI call after a failure between the response and the write. The attempt and cost limits bound that. Financial operations need a separate confirmation with the provider and cannot assume that no response means the operation did not run.

## 7. Behavior tests that are required

1. Input: empty, duplicate, and invalid rows, encodings, commas and quotes, unusual characters in SKU, size limits. Rejections before purchase are visible.
2. Acceptance: price and SKU stay identical. A change of spacing or description formatting does not create an artificial penalty. The same text in another order does not change the settlement.
3. Evidence: missing attribute, conflicting colors, several prices in the description, a quote that does not exist, a bad normalization, instructions placed in the supplier description. Source material cannot change the contract, the quote, or permissions.
4. Repair: a real field fix, a failed repair, a limit of two passes, fetching the result again without generating it again.
5. Settlement: 20/20, 18/20, 0/20, different stored unit prices, an AI failure, a shared export failure, no double refund under parallel requests.
6. Durability: restart during a job and after it finishes; a crash after the provider response but before the write; resume without changing the accepted contract.
7. Files: correct headers and dependencies for the chosen importer, safe handling of text that starts with spreadsheet formula characters without changing SKU or price, file access only for the holder of that order.
8. PayPal: cancelled checkout, unconfirmed capture, mismatched amount or currency, a lost response, partial and full refund, `PENDING`, a final status check, and a repeated request. For the MVP, authorized status polling and recovery after restart are enough. Webhooks are a separate extension if time remains.

## 8. Deployment and contest demo

Before deployment, copy the data, check the migration, and prepare a compatible return to the previous deployment that keeps the data. New tables do not change the terms of legacy orders. The first deployment of the corrected catalogue runs on demonstration payments. Real AI is available in a controlled mode with a batch and cost limit. Move to Sandbox only after G1.

Video scenario: the problem of preparing data by hand, a preview of the source and the terms, a Sandbox purchase, real AI processing, a repair of a bad item, evidence of a remaining mismatch, a CSV and the matching Sandbox refund. If a failure must be simulated deterministically, show an explicit test scenario. Do not present a fixture as a real model result. A safe input with genuine ambiguity is a better example than a hidden manipulation of the result.

Submission: a public repository with a license, run instructions, a working demonstration, and a video shorter than 3 minutes. Organizer deadline: 12 November 2026, 12:00 PST, which is 21:00 in Poland. Recommended buffer for a finished submission: 11 November. That is a planning date, not a created reminder.

## 9. Order of starting

The first work package is T0–T1: settle the input and output profile, describe cases by hand, and build a local extraction prototype with a report. Its result should be a decision: continue, narrow the assortment, or stop this scenario. Hosting cost and code already spent are not an argument for further investment.

## Sources checked on 2 November 2026

- PayPal AI Hackathon — requirements, criteria, and deadline: https://paypalaihackathon.devpost.com/
- PayPal — full and partial refunds of a captured payment: https://developer.paypal.com/checkout/refund-payment
- Shopify — current CSV format and field dependencies: https://help.shopify.com/en/manual/products/import-export/using-csv
- Shopify — import process: https://help.shopify.com/en/manual/products/import-export/import-products

The product plan, test prices, time estimates, and G1 thresholds are assumptions to verify. Vendor documentation confirms integration capabilities. It does not confirm demand or the results of this solution.
