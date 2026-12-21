# WeThePeople contributor instructions

## Scope and civic-data guardrails

- This file applies to the entire monorepo.
- Preserve political neutrality. Do not add partisan persuasion, infer protected traits, target people politically, or turn public-record data into unsupported allegations.
- Every material civic or investigative claim must remain traceable to an authoritative source. Keep source timestamps, filing delays, uncertainty, corrections, and verification state visible.
- Never publish an AI-generated story, accusation, or claim as verified merely because a model produced it. Preserve the deterministic verification and editorial review gates.
- Treat addresses, authentication data, watchlists, subscriptions, and user activity as sensitive. Never commit secrets, production databases, disclosure archives containing restricted data, or local `.env` files.

## Working practices

- This checkout is a fork. Preserve `upstream` as read-only context; push work only to the user's `origin` on a `codex/` feature branch.
- Preserve unrelated changes and keep schema/data migrations reversible and explicitly reviewed.
- Do not run sync jobs, social bots, bulk imports, production migrations, deployments, or other external effects without explicit approval. Tests must use the isolated SQLite configuration in `tests/conftest.py`.
- Keep API contracts and web/mobile representations aligned when changing shared civic journeys.
- Respect AGPL-3.0 and existing source attribution.

## Commands

Backend validation after dependencies from `requirements.txt` are installed:

```powershell
cd D:\Projects\WeThePeople
$env:WTP_ENV = "development"
$env:WTP_REQUIRE_AUTH = "0"
$env:WTP_JWT_SECRET = "local-test-only"
$env:WTP_DB_URL = "sqlite://"
$env:DISABLE_STARTUP_FETCH = "1"
python -m pytest --tb=short -q
```

Frontend validation after `npm ci` in `frontend/`:

```powershell
cd D:\Projects\WeThePeople\frontend
npm run build
npm test -- --run
```

Mobile type validation after `npm ci` in `mobile/`:

```powershell
cd D:\Projects\WeThePeople\mobile
npx tsc --noEmit
```

For changes in `sites/research`, `sites/journal`, or `sites/verify`, run that package's `npm run build`. Before handoff, also run `git diff --check` and disclose checks skipped because dependencies or credentials are absent.
