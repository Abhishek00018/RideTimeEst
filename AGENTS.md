# Repository Guidelines

## Repository Purpose
This repo is the **bootstrap and governance workspace** for RideTimeEst. Product code should be developed in separate repositories under one GitHub organization.

## Project Structure & Module Organization
Use this org-level topology:
- `ridetime-frontend` - React/TypeScript web app.
- `ridetime-backend` - Spring Boot backend, Maven multi-module.
- `ridetime-infra` - IaC, deployment manifests, environment config.
- `ridetime-contracts` - OpenAPI/event contracts and generated clients.
- `.github` - org templates, shared CI policies, CODEOWNERS defaults.

Backend module target (`ridetime-backend`):
- `api` (REST layer), `core` (business logic), `worker` (Kafka jobs), `infra` (DB/cache/connectors).

## Build, Test, and Development Commands
Run commands inside the relevant repository:
- Backend: `./mvnw verify`, `./mvnw test`, `./mvnw spring-boot:run`
- Frontend: `npm ci`, `npm run lint`, `npm run test`, `npm run build`, `npm run dev`
- Infra: `docker compose up --build` (local stack smoke tests)

## Coding Style & Naming Conventions
- Java: 4 spaces, `PascalCase` classes, `camelCase` methods/fields, lowercase packages.
- TypeScript/React: 2 spaces, `PascalCase` components, `camelCase` symbols.
- React files: `PascalCase.tsx`; shared utilities: `kebab-case.ts`.
- Enforce format/lint in CI (Spotless/Checkstyle + ESLint/Prettier + `tsc --noEmit`).

## Testing Guidelines
- Backend: JUnit 5 + Testcontainers for DB/Redis/Kafka integration tests.
- Frontend: Vitest + React Testing Library.
- Add regression tests with every bug fix.
- Quality gate: target `>=80%` coverage for ETA-critical backend services.

## Commit, PR, and Review-Agent Guidelines
- Commit convention: Conventional Commits (`feat:`, `fix:`, `chore:`).
- PR must include scope, linked issue, test evidence, and API/schema notes.
- Run three review agents before merge:
1. Frontend reviewer (UI/accessibility/perf/testing).
2. Backend reviewer (API, reliability, data integrity, async safety).
3. Git/Security reviewer (secret leaks, dependency risk, branch safety).

## Security & Configuration Tips
- Never commit secrets (`.env`, keys, tokens, certs).
- Enable secret scanning + push protection + branch protection in every repo.
- Block merge on detected secrets, failing security scans, or bypassed hooks/checks.
