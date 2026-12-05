# LifeCache

LifeCache is an evidence-aware personal experience reconstruction interface for SNH-AD-05.

## What is included

- Sign-up and sign-in UX with validation and account-scoped demo workspaces
- Authenticated product shell with Overview, Reconstruct, Evidence ledger, and Workspace views
- Interactive reconstruction prompt workflow
- Provenance ledger with direct versus inferred evidence and confidence
- Responsive UI for desktop and mobile
- Backend-ready boundary: frontend uses browser-local demo data only and does not contain API keys

## Honest demo boundary

This deployed build is a secure front-end evaluation mode. Accounts and evidence are stored in the browser's local storage for the current device. It is not production authentication and must not be used for sensitive personal data.

## Production wiring

Replace the local account adapter in `app.js` with a server-side auth provider such as Supabase Auth, Firebase Auth, Clerk, or a custom API. The server should own password hashing, sessions or JWT verification, tenant/account authorization, ingestion jobs, provider OAuth tokens, database access, and reconstruction processing. Frontend environment variables may contain public configuration only. Secret API keys belong in server environment variables or a managed secret store.

Suggested API surface:

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/logout`
- `GET /me`
- `GET /workspaces/:id/events`
- `POST /workspaces/:id/reconstructions`
- `GET /workspaces/:id/evidence`
- `POST /workspaces/:id/connectors/:provider`

Suggested tables: `users`, `workspaces`, `workspace_members`, `sources`, `raw_signals`, `events`, `event_evidence`, `reconstruction_runs`, and `audit_log`. Every query must enforce workspace ownership server-side.

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173`, create a demo account with an eight-character password, then test the sign-in flow.
