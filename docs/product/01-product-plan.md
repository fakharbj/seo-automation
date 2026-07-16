# 01 · Finalized Enterprise Product Plan

**Product (working codename):** ORBIT — Enterprise Autonomous SEO Platform. *(Name is a placeholder; see open decision D-01.)*
**Positioning statement:** Every SEO project gets a permanent AI SEO operator — accountable, evidence-driven, enterprise-governed — that audits, researches, plans, implements (with approval), validates, monitors, and learns for the lifetime of the project.

This plan finalizes and supersedes the draft "Enterprise Autonomous SEO Platform" document. Every idea from the draft is retained; refinements are marked ⟡. Competitive grounding comes from the hands-on SearchAtlas study ([research](../research/competitive-analysis-searchatlas.md)).

---

## 1. Vision

Build a web-based SaaS where each website/brand/regional property/client is a **Project**, and each Project is permanently represented by one dedicated AI session (initially a Claude Code session) acting as its long-term SEO director, technical specialist, researcher, strategist, implementer, QA reviewer, and reporting manager.

The operating cycle (unchanged from draft):
**Audit → Research → Finalize Strategy → Implement → Monitor → Learn → Repeat**

⟡ Refinements to the draft vision:

1. **Provider-portable permanence.** The permanent session is a *product concept*, not a vendor artifact. All session-defining state (memory, decisions, strategies, transcripts, summaries, tool outputs, approvals) is persisted in **our database**; the live Claude session is a rehydratable projection of that state. Losing or rotating a Claude account, or switching AI providers, must never lose project knowledge. (See [10-session-persistence](10-session-persistence.md).)
2. **One unified Project.** SearchAtlas fragments "project" across 8+ module-specific objects. We have exactly one Project entity; every capability (audit, rank tracking, content, local, AI visibility, reports, deployments) attaches to it.
3. **Trust as the core differentiator.** Every recommendation carries evidence, confidence, impact, effort, and risk; every deployment is previewed, approved (per policy), verified, reversible, and connected to outcomes. No hidden content injection, no link schemes, no fabricated signals — categorically excluded (policy engine enforces).
4. **Enterprise governance from day one.** Organizations → Workspaces → Projects; real RBAC; audit logs; SSO-ready identity; usage metering and billing readiness.
5. **Visual ranking evidence.** SERP screenshots are first-class objects: captured, stored historically, compared, attached to keywords/rankings/recommendations/reports.

## 2. Problem and opportunity

- SEO teams drown in point tools that find issues but don't own outcomes; agencies juggle dozens of dashboards; enterprise buyers can't get governance, auditability, or safe automation.
- Incumbent "AI SEO agents" (OTTO) prove demand for automation but ship: ephemeral chat memory, one-toggle autopilot, pixel-overlay changes that break sites and vanish on cancellation, link-scheme features, and flat two-role governance.
- The gap: **an accountable AI operator with enterprise controls** — the AI does the work; the platform guarantees safety, evidence, and continuity; humans stay in control of risk.

## 3. Product principles

1. **One project, one permanent operator.** Continuity is the product.
2. **Deterministic core, intelligent shell.** Crawling, parsing, validation, auth, tenancy, writes, deploys, rollback, logging, billing are deterministic platform services; the AI plans, analyzes, explains, and coordinates — it never bypasses the core. (Draft §12 retained.)
3. **Evidence or it didn't happen.** Every claim links to data (crawl rows, GSC queries, SERP screenshots, CWV runs). Timestamps everywhere; staleness is visible.
4. **Approval matches risk.** Automation levels 0–4 per project *and per issue category*; high-risk always approvable; separation of duties supported.
5. **Reversibility.** Every change has a before-snapshot, revision history, verified deploy, and working rollback — including partial rollback.
6. **Policy-safe SEO only.** No link exchanges, hidden text, doorway pages, fake reviews/awards/locations, deceptive schema. The platform refuses; the policy engine enforces; the audit log proves.
7. **Portable intelligence.** Project knowledge belongs to the customer, stored in our DB, exportable, provider-agnostic.
8. **Honest UX.** No dead buttons, no endless skeletons, no silent quota debits, no empty states without a next step. (UI-state standards are a release gate; see [22-ui-states](22-ui-states.md).)

## 4. Core product model (retained + refined)

```
Organization
└── Workspace (brand group / client group / region)
    └── Project  (one domain / subdomain / brand property)
        ├── Permanent Operator Session  (AI; provider-abstracted)
        ├── Project Memory Store        (business/strategy/decision/operational/learning)
        ├── Project Database            (crawls, URLs, issues, keywords, rankings, SERP
        │                                snapshots, competitors, content, backlinks,
        │                                GSC/GA/Clarity/GBP data, CWV, deployments,
        │                                revisions, approvals, reports, alerts, logs)
        ├── Project Workspace (files)   (CLAUDE.md, project.yaml, current-state.json,
        │                                business/, crawls/, technical-seo/, keyword-research/,
        │                                competitors/, content/, schema/, internal-linking/,
        │                                deployments/, monitoring/, reports/, memory/)
        ├── Controlled Tool Layer       (crawler, GSC, GA4, Clarity, GBP, keyword/rank/backlink
        │                                providers, CMS connectors, PageSpeed, validators,
        │                                Slack/Teams/Jira/Sheets/webhooks, SERP capture)
        └── Workflow & Policy Engine    (permissions, approvals, automation levels,
                                         risk classes, rules, audit logging, rollback,
                                         tenant isolation, tool & cost limits)
```

Draft §2–§5 (session representation, lifecycle, onboarding, state injection, long-term operation) are retained in full and specified in [08-system-workflows](08-system-workflows.md) and [10-session-persistence](10-session-persistence.md).

## 5. Scope pillars (the ten modules, finalized)

1. **Project Command Center** — operator chat, suggested actions, open tasks, pending approvals, latest findings/performance, session health. ⟡ Adds: decision log, "why" traceability, state-freshness banner.
2. **Portfolio Management** — orgs, workspaces, teams, clients, thousands of projects, health scores, usage, bulk policies, cross-project comparison, saved views.
3. **Crawl & Site Intelligence** — distributed crawler, JS rendering, URL inventory, snapshots & diffs, architecture visualization, log-based bot telemetry. ⟡ Adds: bot-challenge/garbage-input detection (SearchAtlas ingests "Robot Challenge Screen" pages as content), render verification, data-confidence flags.
4. **Technical SEO** — issues taxonomy (links, redirects, canonicals, indexability, robots, sitemaps, hreflang, schema, CWV, JS rendering, security/malicious-change detection) with root-cause grouping and health-gain/impact scoring.
5. **Keyword & Competitor Intelligence** — research, clustering, intent, SERP analysis incl. **SERP screenshot evidence**, competitor/content/backlink gaps, keyword-to-URL map.
6. **Content Intelligence** — inventory, planner, topical maps, briefs, generation/rewriting with **layered rules** (org/project/page: brand tone/voice/positioning/audience/legal), scoring, cannibalization, decay, pruning; editorial workflow with approvals and revision history.
7. **On-Page & Implementation** — titles/descriptions/headings/alt/schema/canonicals/redirects/internal links/content updates as **change batches**: preview → validate → approve → deploy (CMS-native first) → verify → monitor → rollback.
8. **Local SEO** — GBP multi-location, grid heatmaps with cost preview, reviews (AI replies **with approval**), posts, citations, local rankings, local schema.
9. **AI Visibility (LLM rank tracking)** — brand/competitor mentions, citations, per-model tracking (ChatGPT, Gemini, Perplexity, Copilot, Google AI Mode/Overviews), prompt/topic tracking, sentiment, answer position, source gaps, history → recommendations.
10. **Monitoring, Reporting & Learning** — scheduled crawls/rank checks, anomaly alerts (multi-channel), deployment-annotated timelines, outcome attribution, narrative reports (exec/client/specialist/developer/content views), recurring strategy reviews, learning loop feeding the recommendation engine.

## 6. Differentiation summary (vs SearchAtlas reality)

| Dimension | SearchAtlas (observed) | ORBIT (planned) |
|---|---|---|
| Project model | 8+ fragmented per-module projects | One unified Project, all capabilities attached |
| AI continuity | Ephemeral chats; static DKN/Brand Vault forms | Permanent operator session + DB-persisted memory, decisions, learning |
| Automation control | One Autopilot toggle; 1000-char prompt per category | Levels 0–4 per project × issue category; policy engine; approval chains |
| Deployment | JS pixel overlay default; CMS sync optional; un-deploy wipes plugin fields; Deep-Freeze lock-in | CMS-native writes w/ snapshots, verification, rollback; overlay only as labeled fallback; clean offboarding (changes persist in customer CMS) |
| Governance | Admin/Member; no audit log; plaintext API keys | Org/workspace RBAC, custom+client roles, audit log, SSO/SCIM-ready, scoped keys |
| Evidence | Template banners; no SERP screenshots; silent staleness | Evidence-linked recommendations; SERP screenshot history; freshness labels |
| Tactics | Link exchange, cloud-stack links, self-award PRs, hidden injected content | Policy-safe only; refusals are a feature |
| Learning | None visible | Accepted/rejected/outcome feedback loop per project + portfolio |
| Reports | AI sections that go empty; 2 engines | Narrative, role-based, evidence-cited, never-empty, white-label |
| Alerts | Email only, max 5, daily | Email/Slack/Teams/webhook, severity routing, real-time critical |

## 7. Business model & packaging (billing-ready, not billed in MVP)

- **Plans:** Starter (small teams), Professional (agencies), Enterprise (SSO, governance, custom retention, API, white-label).
- **Metering:** projects, crawled URLs, tracked keywords, SERP snapshots, AI tokens/actions, heatmap points, seats. ⟡ Fairness rules: failed jobs auto-refund; deleting a project frees quota immediately (SearchAtlas pain); all costs previewed before execution.
- **No paid-link marketplace.** Authority services limited to legitimate digital-PR workflow tooling (prospecting, outreach with approval, tracking).

## 8. Success metrics

Retained from draft §21 (session, product, SEO, trust metrics) with additions:
- Evidence coverage: % recommendations with ≥1 linked evidence object (target ≥ 99%).
- Verified-deploy rate: % deployments passing post-deploy verification (target ≥ 98%).
- Rollback success rate (target 100% of attempted rollbacks restore snapshot state).
- Memory-rehydration success: % session resumes with full context restore < 10 s (target ≥ 99.5%).
- Provider-portability drill: quarterly test that a project fully rehydrates on a fresh AI account/provider.
- False-flag rate on audits (target < 2%); data-confidence coverage on crawl rows (100%).

## 9. Release strategy

- **MVP** (see [23-mvp-scope](23-mvp-scope.md)): WordPress + English + ≤50k URLs; one permanent session per project; audit, research, strategy, approval-based implementation, monitoring, monthly review; GSC + GA4 + one keyword provider + SERP screenshots (tracked keywords); Levels 0–2 automation (+ Level 3 for alt-text/meta behind flag).
- **Enterprise track** and **autonomy track** proceed in parallel after GA (see [24-roadmap](24-roadmap.md)).

## 10. Explicit non-goals (v1)

- No link marketplace, PR-distribution network, or "cloud stack" hosting.
- No auto-publishing of AI content without human approval (Level ≥3 covers only enumerated low-risk fix types).
- No multi-search-engine rank tracking beyond Google (+ Bing optional) in MVP.
- No social-media management suite (Slack/Teams notifications ≠ social publishing).
- No paid-ads management (analytics ingestion only, later phase).

## 11. Cross-references

Personas [03](03-personas.md) · Journeys [04](04-user-journeys.md) · Stories [05](05-user-stories.md)+[06](06-acceptance-criteria.md) · RBAC [07](07-roles-permissions.md) · Workflows [08](08-system-workflows.md) · Agent workflows [09](09-ai-agent-workflows.md) · Session persistence [10](10-session-persistence.md) · Data/integrations [11](11-data-integration-strategy.md) · Security [12](12-security-governance.md) · QA [13](13-qa-testing-strategy.md) · Scalability [14](14-scalability.md) · CMS [15](15-cms-implementation.md) · Recommendations [16](16-recommendation-system.md) · Reporting [17](17-reporting-system.md) · UX [18](18-ux-strategy.md)+[19](19-ux-report.md) · IA [20](20-navigation-ia.md) · Screens [21](21-screens-dashboards.md) · States [22](22-ui-states.md) · MVP [23](23-mvp-scope.md) · Roadmap [24](24-roadmap.md) · Risks/decisions [25](25-risks-assumptions-decisions.md)
