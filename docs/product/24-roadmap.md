# 24 · Enterprise Roadmap

Draft §19 phases retained (0–7) with refined exit criteria and two parallel tracks after GA: **Enterprise track** (governance/scale) and **Autonomy track** (AI depth). Sequencing is capability-driven, not calendar-committed; each phase gates on measurable exits.

## Phase 0 · Foundation
Product requirements (this doc set) · domain model & data platform spine · session/persistence design · security architecture & threat model · SEO issue taxonomy v1 · tool-permission model · workflow state machines · design system + MVP wireframes · fixture site farm + eval-suite scaffolding ⟡.
**Exit:** architecture review signed; walking skeleton (project→session→crawl stub→rec stub) in staging; CI gates (security, state-QA, eval) wired.

## Phase 1 · Permanent Project Session
Project creation · session provisioning/registry · resume + state injection · instruction layers · memory store + transcripts · decision capture · session health + replace/rehydrate · basic Command Center chat.
**Exit (retained+⟡):** every project gets one permanent session; same session resumes reliably; isolation enforced (probe tests); current data injected; **provider-loss drill passes**; continuity probes ≥95%.

## Phase 2 · Audit Platform
Crawler (≤50k, render sampling, budgets) · data-quality guards ⟡ · URL inventory · issue rules v1 + lifecycle + re-check ⟡ · dashboards + segments · snapshots/diffs · alerts (email/Slack).
**Exit:** operator initiates and explains a complete audit; false-positive rate <2% on fixtures; challenge-page quarantine proven.

## Phase 3 · Research & Strategy
GSC + GA4 backfills · keyword provider · research workspace · clustering/intent · competitor & content gaps · keyword→URL map · roadmaps (content/technical) · strategy versioning into decision memory · **rank tracking + SERP screenshot evidence service** ⟡.
**Exit:** operator produces a complete, evidence-linked strategy from project data; SERP evidence attached to rankings; strategies versioned & approvable.

## Phase 4 · Controlled Implementation
WP connector (field-safe) · change batches + validation pipeline · approval matrices · deploy engine + post-deploy verification · revision history · full/partial rollback · developer ticket handoff (P1 within phase).
**Exit (retained+⟡):** recommendation → verified deployment loop safe; zero third-party-field-loss; rollback 100% in drills; approval governance in daily use.

## Phase 5 · Monitoring & Learning
Scheduled monitors + anomaly rules · annotated timelines · outcome windows + learning memory writes · monthly operator review · report composer v1 (exec+specialist) · metering ledger + fair-quota rules.
**Exit (retained+⟡):** outcomes measured and cited in next recommendations; monthly review adopted by design partners; ledger passes completeness audit.
**= MVP/GA gate** ([23 §5](23-mvp-scope.md)).

## Phase 6 · Enterprise Scale (parallel Track E after GA)
E1: SSO/SAML/OIDC, SCIM, custom roles, access reviews · E2: client portal + white-label reporting · E3: audit-log export/SIEM, retention & residency options, DPA/SOC2 Type I → II program · E4: portfolio analytics + bulk policies + cross-project comparison · E5: enterprise API + webhooks + warehouse export · E6: cell scale-out to 3k-project orgs; multi-region · E7: additional CMS adapters (Shopify → Webflow → Drupal/Magento → headless SDK) · E8: Jira/Teams integrations.
**Exit:** first 3 enterprise logos through security review; 3k-project org performing within SLOs; portal NPS from agency clients ≥ target.

## Phase 7 · Advanced Autonomy (parallel Track A after GA)
A1: Level 3 GA (expanded low-risk categories w/ guard metrics) · A2: specialist subagent fleet (QA two-agent rule for T3+) · A3: content generation GA under rules engine + editorial workflow · A4: Level 4 policy autonomy (allowlisted T2 categories, canary-first, guard metrics, auto-rollback) · A5: automated experimentation (SEO A/B where valid; canary titles) · A6: Local/GBP module GA · A7: AI Visibility module GA (multi-model tracking, citations, source-gap recs) · A8: portfolio learning (opt-in anonymized priors) · A9: second AI-provider adapter GA (portability proven in prod).
**Exit:** autonomy incidents = 0 sev-1; reverted-change rate < threshold; ≥30% of T1 volume auto-fixed with zero regressions; AI-visibility recs show measurable citation gains in case studies.

## Continuous tracks (never "done")
Security & compliance program · eval-suite growth (every incident → eval case) · issue-taxonomy expansion (algorithm updates) · connector health & API-version chasing (GSC/GA/GBP deprecations) · performance/scale headroom (2× rule: always tested at 2× current largest tenant) · UX debt register with zero-dead-control policy.

## Dependency highlights
SERP screenshots (Ph3) ← proxy/capture fleet (Ph0 infra) · Level 3+ (A1/A4) ← verification+rollback maturity (Ph4) + guard metrics (Ph5) · Client portal (E2) ← RBAC/client role (Ph4-5 floor) · AI Visibility (A7) ← screenshot/archive infra (Ph3) · Multi-provider (A9) ← OperatorRuntime contract tests (Ph1).
