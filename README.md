# ServicePromise AI

[![CI](https://github.com/MaciejR/servicepromise-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/MaciejR/servicepromise-ai/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776AB)](https://www.python.org/downloads/)
[![Node.js 22.12+](https://img.shields.io/badge/node-22.12%2B-339933)](https://nodejs.org/)

Small shops still retype supplier spreadsheets into catalogue attributes, then have no clear way to pay only for the rows an AI job actually finished. ServicePromise AI is a feasibility pilot for operators preparing simple home-textile catalogues. It reads a CSV of at most 20 products, extracts color and material only when the supplier text contains evidence, and prices the work per item so undelivered rows stay eligible for their fee back. A deterministic rules baseline, a labeled local mock fixture, and optional Azure OpenAI share one validator. The public default uses simulated payments.

**Hosted pilot:** https://api-servicepromise-mr-2026.azurewebsites.net/

**Walkthrough:** https://youtu.be/wmR4mFCoq2c

**Source:** https://github.com/MaciejR/servicepromise-ai

![Local catalogue demo in mock mode](docs/media/demo.gif)

The GIF is a local run with **mock mode** selected. Mock mode is a deterministic fixture, not Azure OpenAI, and the payment is simulated. Do not upload confidential customer data to the public pilot. There are no user accounts.

## Try the hosted pilot

1. Use the included example or upload a UTF-8 CSV (up to 20 products, 256 KiB).
2. Select the product currency and the rules baseline. Azure requires the private operator token and meters model usage. The token stays in UI memory. Mock mode is a local fixture and is labeled in the UI.
3. Select **Check source suitability** and review or download the report. Rows without supported, unambiguous source evidence are excluded. Select **Create quote** for eligible rows. Keep Demo selected for a no-account walkthrough. Sandbox requires operator access.
4. Select **Simulate payment & process**, or create Sandbox checkout, approve its test payment, and then confirm capture in the app.
5. Inspect the product outcomes and expand an item to see source evidence and validation errors.
6. Download accepted products as draft CSV and the JSON evidence report. For Sandbox, issue the eligible policy refund with operator access and check its confirmed status.

For Azure runs, a color proposal must cite text about the product. An undelivered result can expose unverified proposals for review. Export and settlement use only rows that pass validation.

The included example has four rows. The invalid price and missing material are excluded before payment. Two eligible rows receive a USD 2 test quote. The USD 1 per-row amount is a Sandbox/demo rate. The [public video](https://youtu.be/wmR4mFCoq2c) shows current source assessment and separately labels the historical v1 partial-refund test. New HTTP jobs use v2 source assessment. Persisted v1 jobs retain their original quotes and policy.

The latest job capability is held in session storage. Reloading the same tab restores it. There is no cross-device recovery.

## Architecture

The browser talks to one FastAPI process. Catalogue jobs and the earlier marketing-brief flow do not share settlement rules.

```mermaid
flowchart LR
  subgraph browser [Browser]
    CatalogUI["Catalogue UI"]
    LegacyUI["Brief UI /?legacy=1"]
  end
  subgraph api [FastAPI on one process]
    Jobs["/api/catalog/jobs"]
    Orders["/api/orders"]
    Worker["SQLite worker"]
  end
  CatalogUI --> Jobs
  LegacyUI --> Orders
  Jobs --> Assess["Source assessment\nno model call"]
  Jobs --> Worker
  Worker --> Rules["Rules baseline"]
  Worker --> Mock["Mock fixture"]
  Worker --> Azure["Azure OpenAI"]
  Rules --> Validate["Evidence validator"]
  Mock --> Validate
  Azure --> Validate
  Validate --> Export["Draft CSV and JSON report"]
  Jobs --> DemoPay["Simulated settlement"]
  Jobs --> Sandbox["PayPal Sandbox"]
  Orders --> Fixture["Demo brief fixture"]
  Orders --> Azure
  Orders --> DemoPay
  Orders --> Sandbox
```

Azure App Service hosts the API and the compiled frontend together. Production SQLite lives at `/home/servicepromise/servicepromise.db`. Exactly one instance and one application process are supported.

## Quick start

About five minutes on a machine with Python 3.12+ and Node.js 22.12+. No Azure or PayPal credentials are required.

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1
```

`backend/.env.example` keeps every secret as a placeholder. Leave `PAYMENT_MODE=demo`. Do not put real keys in that file, and do not commit `.env`.

Frontend, in a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open http://localhost:5173. Vite proxies `/api` to port 8000. API docs: http://127.0.0.1:8000/docs. Health: http://127.0.0.1:8000/api/health.

1. Leave **Demo · simulated payment** selected.
2. Select **Mock model · local fixture, not a live model**, or leave **Rules baseline**.
3. Select **Check source suitability**. The example excludes two rows before any fee.
4. Select **Create quote**, then **Simulate payment & process**.
5. Expand a delivered item and read the source quote. Download the draft CSV and the evidence report.

Catalogue payment mode is frozen per job. Set `CATALOG_PAYPAL_SANDBOX_ENABLED=true` and configure Sandbox client ID and secret to enable operator-protected test payments. Configure Azure OpenAI and a random operator token of at least 32 characters on the backend to enable protected real-model extraction. Never put secrets in a `VITE_` variable.

## How it works

1. The catalogue UI posts the CSV to `POST /api/catalog/jobs/assessment`. That check is deterministic. It does not create a job and it does not call a model.
2. **Create quote** stores a snapshot of the eligible rows, the vocabulary, the contract version, the USD 1 per-item fee, the provider, and the payment mode. The response includes a bearer capability kept in `sessionStorage`.
3. Demo checkout marks the job paid and queued. It does not call PayPal. Sandbox checkout is a separate path and requires the operator token plus PayPal Sandbox credentials.
4. One worker claims the queued job. It writes an attempt row before extraction, so a crash consumes that attempt. The provider is the rules baseline, the mock fixture, or Azure OpenAI.
5. The validator accepts a color and a material only when the term is in the vocabulary and the quote is an exact span of `supplier_text`. Explicit product fields beat packaging mentions. There is one repair attempt. The model does not choose the refund.
6. Undelivered items are eligible for their whole service fee. Accepted rows are exported as Shopify-shaped drafts. The draft profile has not been imported into a store.

The rules baseline and the real Azure model both matched all 60 provisional synthetic labels. That experiment did not establish an AI advantage, customer demand, or human time savings. The mock fixture is the rules extractor with `provider=mock` and a UI label. It is not a language-model response. See the [pilot results](docs/CATALOG_PILOT_RESULTS.md) and [data provenance](examples/catalog/PROVENANCE.md).

Sample supplier text includes Polish color and material words on purpose. Those aliases are part of the contract in `backend/app/catalog/core.py`.

## Contract

Input header:

```csv
source_id,sku,name,price,currency,supplier_text
```

Source SKU, price, and currency are authoritative and preserved. Color and material are normalized from a small explicit vocabulary. Missing, conflicting, or unsupported attributes prevent acceptance. Service fees are in USD. Product prices keep their source currency. Exporting does not convert currencies.

Acceptance checks a limited source contract. It does not establish the physical truth of a product claim.

## Durable processing and deployment

Catalogue jobs use separate SQLite tables and an additive migration. The first migration creates an online backup of the existing file database. Completed items and final settlements are not regenerated by repeated checkout requests.

**Exactly one instance and one application process are supported.** Catalogue routes return 503 for a PostgreSQL configuration. Startup recovery assumes process exclusivity. Move to a distributed worker and lease design before scaling. Jobs have a ten-minute processing budget. If the app is unavailable, recovery and simulated settlement occur when it returns.

Build the frontend, ZIP `backend/app`, runtime requirements, `startup.sh`, and `frontend/dist` under `static/`, then deploy with App Service remote build. No local `.env` or database belongs in the deployment ZIP.

## Validation

```bash
cd backend
python -m pytest -q
cd ../frontend
npm run build
```

GitHub Actions runs the same two checks on push and pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Project records

- [Correction plan](docs/CORRECTION_PLAN.md)
- [Catalogue contract / CLI](docs/CATALOG_CONTRACT.md)
- [T2 processing details](docs/CATALOG_T2.md)
- [Release progress](docs/RELEASE_PROGRESS.md)
- [Video outline](docs/DEMO_SCRIPT.md)
- [Pilot outreach notes](docs/PILOT_OUTREACH.md)
- [Security](SECURITY.md)

An earlier marketing-brief experiment remains at `/?legacy=1`. Its payment and model behavior is separate from catalogue jobs. Demo content and scores on that path are fixtures. See [legacy notes](docs/LEGACY_README.md).

## License

MIT. See [LICENSE](LICENSE).

## Sandbox payment safety

Only `api-m.sandbox.paypal.com` is used. Delivery starts after PayPal confirms the exact USD capture. Create, capture, and refund operations use stable per-job IDs and persist their intent before a network call. A capture retry first checks the PayPal order. Pending refunds remain pending until confirmed by a status read. Uncertain operations older than one hour require manual reconciliation rather than issuing a new transaction. A single process serializes financial operations. Multi-instance deployment is unsupported. These controls do not make this a production payment platform.

Verified Sandbox scenario: **USD 2 captured, real Azure OpenAI extraction, one delivered item and one undelivered item, USD 1 refund confirmed, retry returns the same refund ID**. This passed on the deployed Azure backend. No real funds were used.

Source-assessment release verified on Azure on 4 November 2026. The example excludes two rows, quotes USD 2, and delivers both included rows in Demo mode. A zero-eligible file returns a report and cannot create a quote. Direct creation repeats the assessment server-side. Both protected exports and job capability isolation passed. A fresh v2 PayPal Sandbox capture of USD 2 and real Azure OpenAI delivery of both included rows also passed. The earlier v1 partial-refund check remains documented separately. See the [verification record](docs/SANDBOX_VERIFICATION.md).
