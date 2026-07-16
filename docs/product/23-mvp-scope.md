# 23 · MVP Scope

Goal (retained from draft §18): **prove that one permanent session can manage the full lifecycle of one SEO project** — safely, with evidence, under approval — for WordPress, English-language sites up to 50k URLs. Refinements ⟡ add the non-negotiables the competitor study exposed (data quality, SERP evidence, governance floor) while cutting breadth.

## 1. MVP boundaries

| In | Out (deferred) |
|---|---|
| WordPress (plugin + REST) | Other CMS adapters, script/edge fallback tier |
| English UI + English-content sites | Localization, multilingual audits |
| ≤50k URLs/project; ≤2k tracked keywords | Distributed 1M+ crawls |
| Google (desktop+mobile) rank tracking + SERP screenshots for tracked keywords | Bing, Local Pack grids, AI-visibility module |
| GSC + GA4 + one keyword/SERP provider + Slack + email | Clarity, GBP, backlink providers, Jira, Teams, webhooks, warehouse export |
| Automation Levels 0–2 (+ Level 3 behind flag for alt-text & meta only) | Level 4, subagent fleet visible to users |
| Org → Workspace → Project, system roles, approvals T1–T4, audit log (core events), MFA, kill switch | SSO/SCIM, custom roles, client portal, white-label |
| Narrative monthly report + on-demand project report (exec + specialist views) | Scheduled multi-role suites, presentation export, portfolio reports |
| One operator session per project + persistence/rehydration + memory store | Session forking, multi-provider adapters (interface only) |

## 2. MVP capability detail (draft list retained, annotated)

**Project & session** — create project (wizard) · permanent session auto-provisioned · session registry + resume · instruction layers · state injection · memory store (all 5 types) + transcript persistence ⟡ · decision capture ⟡ · session health + replace/rehydrate drill ⟡.

**Audit** — full crawl (robots-respecting, JS-render sampling ⟡, budgets) · broken links · redirects (chains/loops) · titles/descriptions · headings · canonicals · robots · sitemaps · duplicate/thin content · images/alt · basic schema validation · CWV (PSI/CrUX) · ⟡ data-quality guards (challenge-page quarantine, confidence flags) · issue lifecycle + per-URL re-check ⟡ · crawl snapshots + diff.

**Research** — keyword discovery (provider) · clustering + intent · competitor gap (keyword/content) · content gaps · GSC baseline (16-mo backfill) · keyword→URL map w/ cannibalization flags ⟡.

**Strategy** — keyword portfolio + map · technical fix plan · content plan · metadata plan · internal-link plan · prioritized roadmap — versioned as decision-memory objects ⟡.

**Implementation** — WordPress connection (scoped, third-party-field-safe ⟡) · change batches: metadata, alt text, internal links, basic schema, redirects · validation pipeline (lints, conflicts, external schema validator ⟡) · approval workflow (matrix, author≠approver) · deploy → post-deploy verification ⟡ → revision history → full/partial rollback.

**Monitoring & learning** — scheduled crawls + diffs · daily rank checks + **SERP screenshot capture/store/compare** ⟡ · GSC trend anomalies · alerts (email/Slack, severity rules) · deployment-annotated timelines · outcome recording to learning memory ⟡ · monthly operator review (narrative).

**Platform floor** — RBAC + approvals + audit log ⟡ · metering ledger + fair-quota rules ⟡ · UI-state standards (G-STATE) ⟡ · provenance tooltips on metrics ⟡ · export (CSV tables; project knowledge bundle v1 ⟡).

## 3. Explicitly cut from MVP (with rationale)
Local/GBP (needs its own quality bar) · AI Visibility (fast-follow; interface stubs only) · content generation (rewrite-assist only in MVP; full generation after rules engine hardens) · topical maps visualization (roadmap list view suffices) · site-architecture visualization · backlink module · client portal (agency design-partner feedback first) · marketplace of any kind (never, per policy).

## 4. MVP sizing snapshot
~12 core screens (subset of [21]: 1, 2, 12–17, 19, 20, 27, 28, 31, 32 minus deferred tabs) · 5 connectors (WP, GSC, GA4, keyword provider, Slack) · issue taxonomy ≈ 35 rules · batch types: meta/alt/link/schema/redirect · 1 report template with 2 role views.

## 5. Success criteria (exit → GA)
1. 10 design-partner projects run the full loop (audit→strategy→approved deploy→verified→outcome) with ≥1 verified positive outcome each.
2. Session continuity probes ≥95%; provider-loss drill passes on live projects.
3. Verified-deploy rate ≥98%; rollback drills 100%; zero third-party-field-loss incidents.
4. False-positive audit rate <2% on fixture farm + partner feedback.
5. Weekly active approvers >70% of invited approvers (governance actually used).
6. Time-to-first-value ≤24 h (wizard→First-Value Brief) for ≥90% of new projects.
7. UI-state QA checklist green on all shipped screens; zero dead-control defects open.
8. Security review pass (external pentest) + isolation probes green.

## 6. MVP timeline framing (relative, not calendar)
Aligns to roadmap phases 0–5 in [24-roadmap.md](24-roadmap.md): Foundation → Session core → Audit platform → Research/strategy → Controlled implementation → Monitoring/learning — each with the exit criteria retained from draft §19 plus the ⟡ additions above.
