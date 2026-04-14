# Org Bootstrap Decisions

Last updated: 2026-04-13

## Locked Decisions
- Use a **GitHub Organization** for team onboarding, permissions, and centralized governance.
- Use **separate repositories from day 1**:
  - `ridetime-frontend`
  - `ridetime-backend`
  - `ridetime-infra`
  - `ridetime-contracts` (recommended)
  - `.github` (recommended)
- Backend stack: **Java + Spring Boot**, multi-module (`api`, `core`, `worker`, `infra`).
- Data/infra baseline: **MySQL + Redis + Kafka**.
- Product focus for MVP: **Delhi NCR airport ETA reliability**.
- Prediction strategy: **ML calibration model as primary ETA engine**, LLM for explanations only.

## Decisions To Finalize Before Coding
1. Frontend runtime choice:
   - React with Vite, or Next.js.
2. Cloud/runtime target:
   - AWS, GCP, or self-hosted baseline.
3. Contract workflow:
   - Backend-owned OpenAPI with generated clients vs dedicated contracts repo as source of truth.
4. Auth provider:
   - Email OTP implementation stack (in-house vs managed provider).
5. Observability baseline:
   - Logging/metrics/tracing stack and alert thresholds.

## Non-Negotiable Engineering Gates
- No direct pushes to `main`; PR-only merges.
- Mandatory CI per repo (build, tests, lint/type checks, security scans).
- Secret scanning enabled with push protection.
- Branch protection enabled with required checks and at least one approval.
