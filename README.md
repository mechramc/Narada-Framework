# Narada Framework

Public framework for a multi-LLM geopolitical prediction engine built on top of WorldMonitor signals. This repository is intended for research and experimentation with **bring-your-own-keys** model access. It does **not** include automated betting or execution.

## What This Repo Is
- A public framework for signal → debate → prediction card generation
- A reference architecture for calibration and evaluation
- A UI layer intended to run locally or in private deployments

## What This Repo Is Not
- An automated trading or execution bot
- A production betting system
- Financial advice or guarantees of accuracy

## Repository Structure
- `docs/specs/` — product specifications
- `docs/architecture/` — architecture notes and diagrams
- `docs/decisions/` — ADRs and governance decisions
- `docs/runbooks/` — operational runbooks
- `worldmonitor/` — WorldMonitor fork or submodule (to be added)
- `supabase/migrations/` — DB migrations
- `scripts/` — local tooling
- `infra/` — infrastructure notes and configs

## Getting Started
1. Add your WorldMonitor fork to `worldmonitor/` (submodule or direct copy).
2. Configure BYO keys in `.env` (see `docs/runbooks/` once added).
3. Run locally in **alerts-only** mode.

## Spec
- Public spec: `docs/specs/Narada_Spec_public.md`

## Safety & Governance
- Default mode is alerts-only. No automated execution.
- Model versions should be pinned to explicit dated identifiers.
- Users are responsible for compliance in their jurisdiction.

## License
- AGPL-3.0 (same as WorldMonitor)
