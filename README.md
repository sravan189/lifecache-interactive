# LifeCache

Fresh trust-first front end for SNH-AD-05, designed as the visible product layer for a React Native/Expo mobile build.

## Included in this deployment
- Mobile-responsive product shell with Overview, Reconstruct, Evidence ledger, and Workspace controls
- Multimodal evidence intake UI for photos, screenshots, PDFs, audio, typed context
- Evidence-linked timeline with direct, inferred and uncertainty labels
- Searchable timeline and visible confidence/trust boundary
- Consent, privacy boundary, and delete-memory flow surfaces

## Honest deployment boundary
This public GitHub Pages build is a browser-local evaluation mode. It does not claim production authentication, database persistence, OCR, speech-to-text, phone permissions, encryption at rest, or live AI provider calls. No API keys or credentials are included.

## Production wiring plan
Use an Expo mobile client with SQLite/secure local file storage, a backend API for optional processing, Supabase or MongoDB for account-scoped encrypted records, and provider OAuth/API keys stored only server-side. Required server controls: password hashing or managed auth, tenant authorization, consent records, deletion jobs, audit events, signed upload URLs, encryption keys, rate limits, and provider redaction. The reconstruction response should return source IDs, confidence, inference status, contradictions, and missing-signal flags for every event.

## Run locally
Open `index.html` in a browser. The build has no package manager or external runtime dependency.
