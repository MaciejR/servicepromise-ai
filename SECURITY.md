# Security

ServicePromise AI is a feasibility pilot. It is not a production payment platform and it is not a place to process confidential customer catalogues.

## Reporting a vulnerability

Please use [GitHub private vulnerability reporting](https://github.com/MaciejR/servicepromise-ai/security/advisories/new) for suspected vulnerabilities. Do not open a public issue for a secret, a credential, or a live-payment problem.

Include the affected path, the version or commit, and a short description of the impact. Do not include live keys, access tokens, or customer files in the report.

## What to expect

This repository has no security-response SLA. The maintainer will acknowledge a report when they can, and will say whether a fix is planned.

## In scope

- Secrets, credentials, or personal data committed to the repository
- Authentication or authorization bugs that expose another job or order without its bearer capability
- Payment bugs that could move money outside the documented PayPal Sandbox test flow
- Injection through supplier CSV fields that changes SKU, price, settlement, or contract checks

## Out of scope

- The public pilot has no user accounts. A bearer token in the same browser tab is the access control for that job.
- Demo mode uses simulated payments and, for the catalogue mock provider, a local fixture. Those results are not model output and not live funds.
- Missing production controls already documented in the README: one SQLite process, no webhook reconciliation, no rate-limit budget for public Azure use, and no store-import certification.
- Sandbox buyer accounts, Azure subscription configuration, and third-party services outside this repository.

## Operator notes

Keep PayPal Sandbox credentials, the Azure OpenAI key, and `OPERATOR_TOKEN` in the host environment or Azure application settings. Never commit `.env`, and never put a secret in a `VITE_` variable. The public default is `PAYMENT_MODE=demo`.
