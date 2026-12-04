# ServicePromise AI — T0–T1 prototype results

## Follow-up on product versus packaging context, 3 November 2026

The revised Azure prompt asks for an exact quotation describing the product and abstains when the product color is absent. On eight new synthetic descriptions, the rules provider correctly identified the color or its absence in 3/8 cases and Azure in 7/8. The shared contract accepted two correct rows with either provider. It accepted two incorrect packaging colors from rules and none from Azure in this run. Two correct Azure suggestions were withheld because the validator still found competing colors. The remaining Azure error was an abstention on a product color stated in the source.

The application labels extracted values on withheld items as unverified proposals. A proposal does not enter the exported CSV or count as a delivered item. The test used one evaluation run per provider, a small synthetic sample and labels authored with the experiment. Operator review time and performance on original supplier data remain unmeasured.

2 November 2026. Result: the local prototype runs, but this trial did not confirm an AI advantage or business value for the scenario.

## What was done

- Contract `catalog-textiles-v1`: input CSV, limits, color and material range, acceptance criteria, and a trial price.
- Local pipeline: input check, extraction, evidence and conflict validation, at most one repair, draft CSV, report, and a simulated settlement.
- Two real extractors: a deterministic rules parser and Azure OpenAI, independent of PayPal. Expected labels are not read by the extractors.
- 60 synthetic cases and two small fact examples from public product pages. Origin and limits are described in `examples/catalog/PROVENANCE.md`.
- Tests for input, export, source SKU and price, negation and conflicts, invented evidence, a repair attempt, AI failure, and full or partial settlement.

## Results of real runs

| Measurement | Rules | Azure OpenAI |
| --- | --- | --- |
| Decisions matching expectations | 60/60 | 60/60 |
| Complete cases correctly accepted | 44/44 | 44/44 |
| Incorrect acceptances against the trial labels | 0 | 0 |
| Incorrect rejections of complete cases | 0 | 0 |
| Correctly undelivered after processing | 10 | 10 |
| Excluded before the quote | 6 | 6 |
| Total process time, excluding human work | 0.013 s | 123.413 s |
| Model requests in the 60-case test | 0 | 16 |
| Input plus output tokens in that test | 0 | 13,880 |

Azure ran on the existing `servicepromise-chat` deployment. The 40 development cases took 89.094 s and the 20 held-out cases took 34.319 s. Times depend on the network, the provider, and sequential small batches. These are measurements of this trial, not a performance benchmark of a production service.

On two additional public examples, both methods accepted DVALA and left GURLI undelivered: the color `naturalny` has no allowed mapping in the contract. The vocabulary was not extended just to accept that example. Those two cases are not included in the table of 60.

`python -m pytest -q`: **45 tests passed**, covering the previous 12 application tests and 33 new prototype cases. The production frontend was not changed, so the previous build was not a new catalogue verification. No new deployment or PayPal transaction was made for this result.

## What the result means

Under the current contract the validator itself must recognize one unambiguous value from a short vocabulary. The same rule set can extract it. The LLM therefore does not enlarge the set of allowed outcomes, and it adds call time and cost. In this scope there is no basis for presenting AI as a material product differentiator.

This is also a limit of the experiment. An assistant prepared the cases and the expectations, using the same narrow contract. The 40/20 split is not independent validation. The held-out part contains only correct cases and input errors. Ambiguous cases are in the development part. A separate set, described independently, from real files is required. Do not present 60/60 as generalization to customer catalogues.

Manual work time, a 40% time saving, willingness to pay, and actual store-import compatibility were not measured. Original supplier files from a prospective user were not available. Public fact summaries and synthetic data do not replace those materials.

## Decision and next step

**Pause T2–T5 until a test on real data.** The prototype base was ready for that test. There was no basis at that time to rebuild payments and the UI around color and material alone.

The next material needed for a decision: one or two anonymous supplier files, their expected import, and examples of corrections done by hand. Run the same pipeline and measure time together with review. If the hardest work is understanding variants, dimensions, categories, or matching an offer to existing products, design a small trial of that task first instead of adding it to the MVP immediately.

The condition for further investment stays the one in the plan: an observable labor saving and credible acceptance criteria. If a parser is enough for the data, the honest result is a rules tool, without pretending an AI advantage.

Later technical work continued past this pause and is recorded in [release progress](RELEASE_PROGRESS.md). This file records the 2 November 2026 decision.

## Where the evidence is

- `evaluation/catalog/rules/summary.json`: 60 parser cases.
- `evaluation/catalog/azure-development/summary.json`: 40 Azure cases.
- `evaluation/catalog/azure-holdout/summary.json`: 20 Azure cases.
- Subdirectories `simple`, `messy`, and `edge`: full reports and output files for each group.
- `evaluation/catalog/public-rules/` and `public-azure/`: two additional public examples.
- `backend/tests/test_catalog.py`: local rules and flow tests, including a provider with injected failures. Substitution tests are not presented as real Azure calls.
