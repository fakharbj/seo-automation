# 17 · Reporting-System Design

Requirement: reports must be detailed, clear, readable, human-friendly — explaining what happened, why, what changed, improved, declined, what to fix, what's next, expected impact, evidence, risks, priorities, progress, results — with executive, client, SEO-specialist, developer, content, and technical views.

## 1. Report anatomy (canonical narrative spine)

1. **Headline verdict** — one paragraph: trajectory, biggest win, biggest risk, next focus. Plain language, no jargon.
2. **What happened** — KPI deltas (clicks, impressions, positions, conversions/revenue if GA, AI visibility, local) vs prior period + vs plan; gap-honest charts with deployment/algo annotations.
3. **Why** — attributed drivers with confidence (deploys, content shipped, competitor moves w/ SERP screenshot pairs, algorithm updates, seasonality); correlation vs causation labeled.
4. **What we changed** — shipped batches/content with before/after samples and verification status; who approved what (governance trace).
5. **Improved / Declined** — winners and losers (pages/keywords/clusters) with evidence drill-downs.
6. **Issues & risks** — new/open criticals, decay watchlist, security/compliance flags, connector health.
7. **What's next** — prioritized plan (from rec engine) with expected impact + effort + owner + dependency.
8. **Progress & results ledger** — goal tracking vs strategy (baseline → now), cumulative outcome log of past recommendations (kept honest: regressions included).
9. **Appendix** — methodology, data sources + freshness, glossary (auto-linked on jargon).

Every claim carries evidence chips (open → underlying rows/screenshots). The composer **validates citations before publish** (no orphan claims). Missing data never yields empty sections — it yields an "unlock" block naming the connector/action required (anti-pattern observed at competitor).

## 2. Role views (same data, different lenses)
| View | Emphasis | Suppressed |
|---|---|---|
| Executive | verdict, trend vs goal, revenue framing, risks, asks | tables, per-URL detail |
| Client (agency) | plain language, proof (screenshots, before/after), approvals needed, value delivered | internal notes, margins, other clients (hard isolation) |
| SEO specialist | full detail, clusters, SERP features, experiments | – |
| Developer/technical | batches, verification results, CWV, crawl budget, tickets w/ acceptance criteria | marketing narrative |
| Content | briefs shipped, content scores, decay, cannibalization, editorial pipeline | infra detail |
Redaction is enforced at data layer (role-based field policies), not by template goodwill.

## 3. Generation pipeline
Data collection (marts + outcome ledger) → narrative composer (operator session w/ report-writer subagent; templated skeleton + generated prose; tone per audience; org terminology library) → citation validator (every number recomputed from source refs) → optional human review step (configurable) → render (web portal, PDF, presentation export ◐, email/Slack digest) → archive (immutable copy in project history; reports are themselves evidence).

## 4. Scheduling, sharing, white-label
Schedules (weekly/monthly/quarterly + event-triggered "incident report"); recipients by role; share links with access control + expiry; client portal surface; white-label (logo, domain, colors) at workspace level (enterprise ◐/○); export API.

## 5. Interactive layer
Reports are living documents: expand-evidence inline, comment threads per section, "ask the operator about this" (opens Command Center with section context), approve-next-steps buttons (converts to accepted recs/tasks). PDF is a faithful flattening.

## 6. Portfolio & comparative reporting (P1)
Org/workspace rollups: health distribution, movers, criticals, usage/outcomes per client; cross-project comparisons (same-market benchmark); exec monthly digest across brands.

## 7. Quality bar
Readability target (Grade ≤ 10 for exec/client views); glossary coverage for unavoidable terms; localization-ready (templates externalized); accessibility (screen-reader-safe charts w/ data tables); render p95 < 30 s scheduled, < 90 s on-demand full; every chart's underlying table downloadable.
