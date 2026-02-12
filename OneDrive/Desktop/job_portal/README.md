# KodNestCareers Monorepo (Scaffold)

This repository is a local-first, modular monolith for the KodNestCareers job portal. It is currently scaffolded with a pnpm workspace layout and basic infrastructure only.

## Structure

- apps/web - Next.js web application scaffold
- apps/worker - Background worker and queue processors
- packages/db - Prisma client and repositories
- packages/modules - Business modules (auth-profile, job-tracker, readiness, resume, notifications, analytics)
- packages/ai-gateway - AI provider routing and prompt cache
- packages/events - Event outbox and publishers
- packages/shared - Shared types, errors, logger, utils, validators
- packages/config - Environment and feature flag helpers
- infra - Local Docker and scripts
- docs - PRD, architecture, runbooks, testing

## Local development (later)

1. Install pnpm.
2. Run `pnpm install` at the repo root.
3. Copy `.env.example` to `.env` and adjust values if needed.
4. Start local infra:
   - `docker compose -f docker-compose.local.yml up -d`
5. Run apps (once implemented):
   - `pnpm dev:web`
   - `pnpm dev:worker`

This file is a placeholder and will be expanded as features are implemented.

