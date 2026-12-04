# Contributing

Thanks for looking at ServicePromise AI. The project is a small feasibility pilot: a catalogue extractor with source evidence and a per-item settlement. Changes should stay honest about what is simulated, what is a fixture, and what calls Azure or PayPal Sandbox.

## Setup

Python 3.12+ and Node.js 22.12+ are required.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m pytest -q
```

```bash
cd frontend
npm ci
npm run build
```

Leave secrets empty for the local demo. Use the rules baseline or the labeled mock fixture. Do not commit `.env`, databases, or customer files.

## Pull requests

- Write repository text in English. Sample supplier rows may stay in Polish because the vocabulary includes those aliases.
- Keep the diff focused. Do not rewrite history.
- Add or update a backend test for behavior you change. Run `python -m pytest -q` from `backend/` and `npm run build` from `frontend/`.
- Do not present the mock fixture, demo scores, or simulated refunds as live model output or live payments.
- Catalogue jobs support one SQLite process. Do not add a second worker or a PostgreSQL catalogue path without a lease design. Catalogue routes return 503 when the database is not SQLite.

## Security

Report vulnerabilities privately. See [SECURITY.md](SECURITY.md).
