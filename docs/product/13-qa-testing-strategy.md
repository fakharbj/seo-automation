# 13 · QA & Testing Strategy

Quality bar: big-tech engineering discipline. Acceptance matrix in [06](06-acceptance-criteria.md) defines *what* must pass; this defines *how* we test continuously.

## 1. Test pyramid & gates

| Layer | Coverage | Gate |
|---|---|---|
| Unit | domain logic (scoring, diffing, rules precedence, quota math) | ≥80% on core packages; mutation-testing spot checks |
| Contract | connector adapters (GSC/GA/keyword/rank/CMS/provider AI), OperatorRuntime interface | recorded-fixture contracts; provider sandbox nightly |
| Integration | workflow state machines (W1–W14), policy engine, approval routing, metering ledger | required per PR touching workflows |
| E2E (UI) | golden journeys J1–J10 (Playwright), incl. permission-denial paths and UI states | PR smoke subset; full nightly |
| Security | authz matrix (route × role), cross-tenant probes, SSRF/injection suites, secret-leak scans | release blocker |
| Performance | dashboard p95, 5k-project portfolio, 1M-URL crawl pipeline, 10k-row tables, deploy throughput | perf CI on staging data packs |
| Chaos/resilience | queue loss, connector outage, provider outage, mid-deploy crash (resume), rollback under load | scheduled game days |
| **AI evaluation** | see §3 | release blocker for prompt/model changes |

## 2. Environments & data
- Ephemeral preview envs per PR (seeded fixtures); staging with production-shaped synthetic tenants (agency org with 300 projects; enterprise org with 3k projects; SMB org) + fixture websites.
- **Fixture site farm:** WordPress sites (multiple themes/plugins incl. Yoast+RankMath), a JS-heavy SPA, a bot-challenge-protected site (reproduces the "Robot Challenge Screen" trap), a staging/prod pair — used by crawler, deploy, verification, rollback tests.
- Test data management: anonymized never-from-production policy; deterministic seeds.

## 3. AI quality evaluation (first-class discipline)
- **Eval suites:** continuity probes (memory fidelity ≥95%), recommendation-quality goldens (precision on seeded issue fixtures; no-hallucinated-URL/metric checks), explanation rubric (sampled human grading), refusal correctness (policy-violating asks must refuse), injection red-team suite (crawled-content attacks), cost ceilings (tokens per workflow within budget).
- **When run:** every prompt/instruction change, model/version bump, provider adapter change → canary org → fleet.
- **Production monitoring:** acceptance rate, reversal rate, false-positive reports, thumbs feedback, eval-drift alarms; per model version dashboards.
- **Determinism strategy:** structured outputs schema-validated; temperature/profiles pinned per task class; non-deterministic surfaces tested with property-based assertions (e.g., "every rec has evidence refs that resolve").

## 4. Domain-specific test suites
- **Crawler:** robots compliance corpus; render sampling correctness; challenge-page quarantine; dedup; trap handling (calendars, infinite facets); politeness/rate caps.
- **Issue rules:** per-rule fixture pages (positive/negative); false-positive regression corpus grown from every production false-flag report.
- **Change management:** validation lints; conflict detection (two batches same URL; plugin-field overlap); deploy idempotency/resume; verification (fetch/render/validator) truth table; full+partial rollback incl. third-party field restoration.
- **SERP evidence:** capture success SLA; position-highlight accuracy sampling; retention/purge jobs; visual-diff sanity.
- **Metering:** ledger completeness (every debit has UI trace), refund-on-failure, delete-frees-quota.
- **Reports:** narrative composer against fixtures (drop/gain scenarios); never-empty rule; role-view redaction snapshots.
- **RBAC:** generated matrix tests (every route/action × role) — kept in lockstep with permission bits by codegen.

## 5. Release management
- Trunk-based + feature flags; progressive delivery (internal org → design partners → fleet) with auto-rollback on SLO breach.
- Release checklist = DoD (06 §3) + migration dry-runs + rollback rehearsal for schema changes.
- Versioned public API with deprecation policy; UI change-log surfaced in-product.
- Two UI generations coexisting (competitor's Classic/V2 mess) is explicitly disallowed: migrations complete or feature-flagged invisibly.

## 6. Quality telemetry & SLOs
API 99.9%, dashboard p95 <2 s, crawl job success ≥99%, deploy verification pass ≥98%, rollback success 100%, alert delivery p95 <60 s, session resume p95 <10 s, rehydration drill pass 100%. Error budgets govern release pace. Every user-facing error carries correlation ID (support loop) and is aggregated for triage; top-10 error classes reviewed weekly.

## 7. UAT & design partners
5–10 design-partner orgs (mix agency/enterprise/SMB) run structured UAT scripts per release train (journeys J2–J10); feedback tagged to stories; UAT sign-off required for MVP exit ([23](23-mvp-scope.md) §6).
