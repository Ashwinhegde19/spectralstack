# SpectralStack

**SpectralStack** — spec → full-stack skeletons (Kiro-powered).

## Quick pitch
Convert a short natural-language spec into a ready-to-run full-stack starter (backend + frontend), including tests, Docker, CI, and an audit mapping spec → code.

## Category
Skeleton Crew (Kiroween)

## Live demo
(add link when available)

## How to run (short)
1. `git clone https://github.com/<your-username>/spectralstack.git`
2. `cp .env.example .env` and set `KIRO_API_KEY` if available
3. `cd api && npm ci && npm start` (or run mock generator)
4. Open `web-ui` and paste your spec, click Generate

## How Kiro is used (brief)
- **Spec-driven generation**: user spec drives component selection and code generation.
- **Steering**: `.kiro/steering.md` enforces structure and output expectations.
- **Hooks**: post-generation hooks run tests and produce audit logs under `/.kiro/audit/`.
- **Vibe coding**: templates were bootstrapped with Kiro and stored in `/templates`.

## Repo layout
- `/.kiro/` — specs, steering, hooks
- `/templates/` — backend & frontend template skeletons
- `/api/` — generation endpoint (calls Kiro or local mock)
- `/web-ui/` — spec input UI
- `/apps/generated/` — example generated apps
- `/docs/` — documentation and reproducibility notes

## License
MIT
