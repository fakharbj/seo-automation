# 06 · Acceptance Criteria Framework

Per-story acceptance criteria are embedded in [05-user-stories.md](05-user-stories.md). This document defines the **global acceptance standards** every story inherits, the **Definition of Ready/Done**, and the **acceptance-test matrix** used by QA ([13-qa-testing-strategy.md](13-qa-testing-strategy.md)).

## 1. Global acceptance criteria (inherited by every story)

**G-SEC (Security & tenancy)**
1. All reads/writes tenant- and project-scoped; cross-tenant probe tests pass.
2. Action authorization enforced server-side (UI hiding is not sufficient).
3. Secrets never logged, never rendered in plaintext.
4. New endpoints covered by authz tests and rate limits.

**G-AUDIT (Auditability)**
1. Privileged actions (create/update/delete of projects, rules, roles, connectors, approvals, deploys, rollbacks, session lifecycle, exports) write immutable audit events with actor, subject, before/after refs, timestamp, IP/agent.
2. AI-initiated actions attribute to the operator session + triggering policy/level.

**G-EVID (Evidence & provenance)**
1. Any user-visible claim/metric/recommendation links to evidence objects (crawl row, API payload ref, screenshot, validator output).
2. Source + collected-at visible; estimates labeled.

**G-STATE (UI states)** — every screen/component ships with defined empty, loading, error, partial-data, permission-denied, and stale states per [22-ui-states.md](22-ui-states.md); missing states block release.

**G-REV (Reversibility)** — any feature that mutates a customer asset (CMS content, GBP, robots, redirects) must have: pre-change snapshot, revision record, verified rollback path, and restore test in CI.

**G-PERF (Performance budgets)** — dashboard p95 < 2 s; tables paginate/virtualize at 10k+ rows; background jobs report progress; no interaction blocks > 100 ms on main thread.

**G-A11Y (Accessibility)** — WCAG 2.2 AA: keyboard navigable, focus visible, contrast, labels/ARIA, no color-only meaning.

**G-I18N** — all strings externalized; dates/numbers localized; RTL-safe layouts (content-language support per roadmap).

**G-OBS (Observability)** — feature emits structured logs, metrics (success/error/latency), and traces; user-facing failures have correlation IDs surfaced in error states.

**G-DOC** — user-facing docs + in-product help entry; API changes versioned + changelogged.

## 2. Definition of Ready (story enters build)
- Persona + journey linked; ACs testable and enumerated; UI states specced; permissions/risk tier stated; evidence/data sources named; metering impact stated; rollback/failure behavior stated; analytics events named.

## 3. Definition of Done (feature ships)
Draft §20 retained and extended — every feature includes:
1. Structured input · 2. Deterministic data collection · 3. Operator/AI analysis where applicable · 4. Evidence · 5. Confidence · 6. Severity/opportunity score · 7. Recommendation record · 8. Project-scoped permissions · 9. Session/audit logging · 10. Historical storage · 11. Validation · 12. Error handling · 13. Monitoring/alerting hooks · 14. Documentation · 15. Automated tests (unit/integration/E2E per matrix) · 16. Security review · 17. Performance test vs budget · 18. UAT sign-off.
Deployable features additionally: before/after preview · risk classification · approval enforcement · conflict detection · live verification · revision history · rollback (incl. partial) · third-party-field preservation test.

## 4. Acceptance-test matrix (by epic)

| Epic | Key acceptance tests (automated unless noted) |
|---|---|
| A Session | create→link→resume; state-injection freshness; continuity probes (goals/restrictions/decisions) ≥ 95% on eval set; cross-project denial; health transitions; replace-with-rehydration drill |
| B Enterprise | 5k-project portfolio p95; bulk policy dry-run + apply; isolation probes; archive frees quota |
| C Crawling | robots compliance suite; JS-render sample verification; challenge-page quarantine (fixture: Cloudflare challenge) ; snapshot diff correctness; single-URL recrawl |
| D Technical | taxonomy detection fixtures per issue type; health-gain calculation; root-cause grouping fixture (template bug across N URLs → 1 group); re-check lifecycle; false-positive feedback loop |
| E Keywords/Rank | provider adapter contract tests; cluster determinism bounds; daily check idempotency; screenshot capture-store-retrieve-compare; gap-state rendering (missing ≠ zero) |
| F Content | rules application (banned claim blocked; locked span preserved); diff/restore; workflow transitions by role; stuffing lint |
| G Linking | suggestion diversity constraint; orphan prioritization; batch approval → deploy → verify |
| H Local/AI-Vis | GBP mock connect; review-reply approval gate (auto-reply only per rule); grid cost preview correctness; LLM run archiving + mention extraction precision ≥ agreed baseline (manual eval set) |
| I CMS | connector CRUD + revoke ≤ 60 s; batch validation incl. plugin-field conflict; deploy idempotency; verification fetch+render+validator; full/partial rollback restores snapshot incl. third-party fields |
| J Monitoring | alert rule firing; planned-change suppression; timeline annotation; outcome-record write |
| K Portfolio | single-project provisioning (no orphan module projects) |
| L Governance | role matrix authz tests (every route × role); author≠approver; audit completeness (event per privileged action); kill-switch halts jobs ≤ 30 s |
| M Rules | precedence resolution; immutable guardrails unbypassable (server test); dry-run report; version/rollback of rules |
| N SERP | capture SLA; retention job; highlight-position accuracy sample (manual QA); attach/share ACL |
| O Notif/Tasks | routing per prefs; deep-link resolution; task lifecycle |
| P Metering | ledger completeness (every debit visible); refund on failed job; delete frees quota |
| Q Reports | narrative sections render from fixtures; never-empty rule (missing data ⇒ unlock block); role-view redaction |
| R Persistence | provider-loss drill: delete provider session → rehydrate → continuity probes pass; export/import round-trip |
| S Provenance | metric tooltip source coverage 100% on audited screens; gap markers on synthetic gapped series |
| T Onboarding | wizard completion ≤ 10 min (usability test, manual); activation event fires on first-value brief |

## 5. Requirement-source traceability

| Source requirement (user brief) | Where covered |
|---|---|
| Enterprise security/governance/auditability | Epics B/L/M; docs 07, 12 |
| Claude session persistence + provider portability | Epic R; doc 10 |
| Integrations (GSC/GA/Clarity/GBP/rank/keyword/backlink/CMS/API/webhooks/reporting/collab) | doc 11; Epics I/O/Q |
| Analysis at every level (domain→org) | doc 02 matrices; Epics C–H |
| Content rules system (brand/legal/approval/revision) | Epics F/M; docs 02G, 15 |
| SERP screenshots & visual evidence | Epic N; docs 16, 17 |
| Human-friendly reports | Epic Q; doc 17 |
| AI visibility / LLM tracking | Epic H (H03); doc 02J |
| GBP full functionality | Epic H (H04); doc 02I |
| Recommendation system (scored, linked, learning) | doc 16; Epics D/J |
| Multi-org/teams/roles/thousands of projects | Epics B/K/L; docs 07, 14 |
| Task mgmt, assignments, comments, notifications | Epic O |
| Snapshots, revisions, rollback | Epics C/I; G-REV |
| Saved views, filters, search | Epic B/K; doc 21 |
| Usage tracking, billing readiness | Epic P |
| Empty/loading/error/edge states | G-STATE; doc 22 |
