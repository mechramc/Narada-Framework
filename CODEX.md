# Narada Framework — Project Instructions

## Tech Stack
- Frontend: TypeScript, Vite, MapLibre GL, deck.gl (via WorldMonitor)
- Backend: Vercel Edge Functions
- Database: Supabase (PostgreSQL)
- Cache: Upstash Redis (via WorldMonitor)
- LLMs: OpenAI, Anthropic, Google, xAI

## Core Documents
- Spec (public): `docs/specs/Narada_Spec_public.md`
- Governance decisions: `docs/decisions/`

## Workflow Rules
- Keep this repo **alerts-only**. Do not add automated bet execution.
- Keep WorldMonitor ingest/processing logic decoupled.
- Pin model versions with dated identifiers in `.env`.
- BYO keys only. Never hardcode or ship keys.

## Commands (fill in once repo is initialized)
- Dev: `TBD`
- Build: `TBD`
- Test: `TBD`
- Lint: `TBD`

## Conventions
- Use TypeScript for new frontend code.
- Prefer edge functions for Narada services.
- Keep migrations in `supabase/migrations/` and document them in `docs/decisions/`.

## Do / Don’t
- Do keep prediction logic and calibration isolated from the signal ingest.
- Do keep alerts-only as the default mode.
- Don’t add new tooling or dependencies without approval.
- Don’t ship any automated trading logic.

## When I Correct You
- Offer to update this `CODEX.md` with the new rule.
