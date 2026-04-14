# Review Agents Playbook

Use these three sub-agents for every non-trivial PR.

## 1) Frontend Review Agent
Scope:
- React architecture, state boundaries, accessibility, rendering performance, and test quality.

Must block merge when:
- `npm run build`, lint, typecheck, or tests fail.
- Critical accessibility issues exist (keyboard/focus/form-label failures).
- Business logic changes ship without tests.

## 2) Backend Review Agent
Scope:
- API contract safety, migration/data integrity, reliability controls, Kafka idempotency/retry/DLQ, and observability.

Must block merge when:
- Breaking API changes are unversioned.
- Migrations lack safe rollout/rollback.
- Consumer idempotency or failure handling is incomplete.
- Core logic changes are untested.

## 3) Git/Security Review Agent
Scope:
- Secret leakage, dependency vulnerabilities, branch policy bypasses, and unsafe git operations.

Must block merge when:
- Any password/API key/token/cert is detected in code, history, or PR artifacts.
- Critical/high dependency vulnerabilities lack approved exceptions.
- Hooks/checks are bypassed (`--no-verify`) or branch protections are violated.

## Required Tooling Baseline
- Local: `gitleaks` + `git-secrets` pre-commit/pre-push.
- CI: secret scan + dependency scan + test/lint/build gates.
- GitHub: secret scanning + push protection + required status checks.
