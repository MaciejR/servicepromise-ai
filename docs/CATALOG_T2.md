# T2 — durable catalogue jobs

Technical continuation following the instruction of 2 November 2026. The open business criteria from the pilot were still unmet at that point.

This increment added the `/api/catalog/jobs` API: create a job from CSV and currency, read it with the order token, demonstration checkout, and download `products.csv`. At the time of this note the new path used rules, did not make PayPal transactions, and was not yet deployed to Azure. The frontend at that point did not yet offer these screens.

A versioned additive migration creates separate catalogue tables. It does not change the tables or the policy of historical orders. The job stores a snapshot of the input, vocabulary, contract, and quote. Checkout queues the work once and sets a 10-minute budget. The worker records each attempt before running it, and records the item result. After a restart it resumes the unfinished job and skips accepted items. An interrupted attempt consumes the attempt limit. After two attempts the item is undelivered. A contract that does not match blocks further processing. The final result and the single simulated settlement are written atomically.

Supported configuration: SQLite, one application instance, one Uvicorn process, and one worker. Do not run several instances on the same database. Startup recovery assumes process exclusivity. The database transaction is not held during an extractor call. PostgreSQL remains supported by the earlier application, but the new catalogue endpoints return 503 for it.

Validation at the time of this note: **50 tests passed**. Five new tests covered a repeatable migration, an immutable quote and checkout, token protection, resume after a simulated interruption, parallel processing, and the full API flow with a CSV download.

Planned next: catalogue screen T3, independent data and usefulness validation T4, then Sandbox T5. At this stage the new path did not yet have durable financial operations or production user authorization. It did not replace a complete T5 or a migration check against a copy of deployment data.

Later releases added the catalogue UI and the operator-protected Sandbox path described in the README. This file records the T2 state on 2 November 2026.
