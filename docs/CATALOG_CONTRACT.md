# Prototype contract: catalog-textiles-v1

Scope of this document: the historical contract of the local T0–T1 prototype. The current public flow and the verified Sandbox integration are described in README.md and SANDBOX_VERIFICATION.md. The CLI below still runs a local process with no payment.

## Input

UTF-8 CSV, optional BOM, up to 256 KiB and 20 rows, with this exact header:

```csv
source_id,sku,name,price,currency,supplier_text
```

Identifiers must be unique and every field must be non-empty. `supplier_text` is at most 2000 characters; other fields are at most 160. Price is a decimal with a dot and at most two digits after the dot. The parser does not use float, does not change SKU, and does not strip leading zeros. One batch uses one explicitly selected product currency: PLN, EUR, USD, or GBP. The price text is preserved in the export.

Rows with a bad price, currency, duplicate, or text that starts like a spreadsheet formula are excluded before the demonstration quote. The pipeline does not prefix SKUs with apostrophes. A file with the wrong structure or over the limits is rejected entirely. This prototype does not ask the user to approve a purchase; the quote is only part of the local report.

## Extraction

Name, SKU, price, and currency stay source data. The model receives only `source_id`, `supplier_text`, the contract description, and any errors from the previous attempt. The response schema forbids price, refund, SKU, and extra instruction fields.

Two attributes are required:

- color: blue, red, green, white, black, beige, grey;
- material: cotton, linen, polyester, wool.

Supported Polish and English aliases and field rules are explicit in `backend/app/catalog/core.py`. The pipeline does not freely classify colors and does not collapse blends to one material by default.

Each model value contains `value`, a literal `term`, and a literal `quote`. The validator requires the term to match the vocabulary and to occur in the correct source span. Explicit product fields, such as `Kolor:` and `Product material:`, take precedence over a label or packaging mention. Conflicting fields, unsupported values, a recognized negation, and a missing attribute block acceptance. Context and negation detection are limited. A passing validator is not proof of the physical product.

There is one first attempt and at most one repair. After the repair the result is `accepted` or `undelivered`, with reason codes. A model-provider error is an execution failure, not a quality score. Model response identifiers must match the submitted batch exactly.

## Export and demonstration settlement

`products.csv` contains only accepted items, as Shopify drafts using the checked headers. Source description is encoded as HTML text so embedded markup is not executed. The report keeps the source, quote, errors, attempts, evidence, a data hash, and an export hash. A hash is not a signature and not proof that the information is authentic.

The trial price is 100 US cents per row allowed before processing. The refund-eligible amount is 100 cents times the number of undelivered items. Complete non-delivery is 100% of the quote. Every report from this prototype has `simulation=true` and `payment_executed=false`. No process in this prototype calls PayPal.

The prototype writes the result at the end of a local run. Durable orders, restart recovery, versioned migrations, a job budget, and financial operations belong to T2 and later stages. This note does not claim they were already implemented on the new path when the prototype contract was written.

## Run

From `backend/`, after installing the existing dependencies:

```bash
python -m app.catalog.cli ../examples/catalog/supplier_messy.csv \
  --provider rules --currency PLN --output ../evaluation/catalog/manual-rules

python -m app.catalog.cli ../examples/catalog/supplier_messy.csv \
  --provider mock --currency PLN --output ../evaluation/catalog/manual-mock

python -m app.catalog.cli ../examples/catalog/supplier_messy.csv \
  --provider azure --currency PLN --env-file .env \
  --output ../evaluation/catalog/manual-azure
```

`mock` is a labeled local fixture. It uses the same evidence rules as `rules` and does not call Azure OpenAI. Azure requires `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, and `AZURE_OPENAI_DEPLOYMENT` in the local `.env` or the environment. Environment variables override `.env`. A different key already present in the environment must be removed or corrected before a run. Secrets do not go into the repository or result files.

Comparison on the sample data:

```bash
python tools/benchmark_catalog.py --provider rules --split all \
  --output ../evaluation/catalog/rules
python tools/benchmark_catalog.py --provider azure --split development \
  --output ../evaluation/catalog/azure-development
python tools/benchmark_catalog.py --provider azure --split holdout \
  --output ../evaluation/catalog/azure-holdout
python -m pytest -q
```

Azure calls meter model usage. They do not need PayPal data or a change to `PAYMENT_MODE`. The rules parser is a real deterministic implementation. It is not a fixture pretending to be a model. Expected labels for the sample set are used only for measurement, never as extractor answers.
