# 11 · Data & Integration Strategy

Requirement: integrations must go beyond displaying data — they feed recommendations, prepare fixes, validate changes, and support implementation, wherever safely authorized.

## 1. Connector Hub principles

1. **Scoped, vaulted credentials** per org/project; permission preview before connect ("read-only; we never modify your data" where true — copy pattern validated by competitor); instant revoke (≤60 s) with graceful feature degradation.
2. **Health as a feature:** every connector shows freshness, quota, error state; failures alert; repair flows guided. (Competitor reports go silently hollow at "2/11 connected" — we never do.)
3. **Share-connect links:** clients grant access without platform accounts (agency pattern to adopt).
4. **Every integration has a "so what":** each data source maps to at least one recommendation type, validation check, or implementation pathway (matrix below).
5. **Provider abstraction:** keyword/rank/backlink data behind adapter interfaces with provenance kept per metric (source, method, collected-at) — no unlabeled metric soup (competitor renders DR/DA/TF/CF/Spam Score with zero provenance).

## 2. Integration matrix (source → read → act)

| Integration | Read (data in) | Act (beyond display) | Phase |
|---|---|---|---|
| **Google Search Console** | queries, pages, CTR/impressions/position (16-mo backfill), index coverage, sitemaps, enhancements | anomaly detection → recs; keyword→URL mapping ground truth; verification of indexation after fixes; sitemap submission; URL inspection checks | ● |
| **Google Analytics 4** | sessions, conversions, revenue by landing page/source | value-weighted prioritization (impact scores use conversions/revenue); outcome attribution windows post-deploy | ● |
| **Microsoft Clarity** | heatmaps, session recordings refs, rage clicks, scroll depth | UX-signal evidence on money pages; CRO-flavored recommendations (e.g., "hero pushes CTA below fold on mobile — correlates with high exit") | ◐ |
| **Google Business Profile** | locations, reviews, posts, Q&A, insights | review reply drafts (approval-gated), post publishing, info corrections w/ change tracking + rollback, local recs | ◐ |
| **Rank/SERP provider(s)** | daily positions, SERP features, competitors | rank-change alerts; striking-distance recs; SERP-feature opportunities | ● |
| **SERP screenshot service (ours or vendor)** | rendered SERP images, device×location | evidence objects: attach to rankings/recs/reports; visual diffs over time | ● |
| **Keyword data provider (e.g., DataForSEO)** | volume, difficulty, CPC, related, questions | research, clustering, briefs; provenance labeled | ● |
| **Backlink provider** | backlinks, ref domains, anchors, toxicity signals | link-loss alerts, opportunity recs, disavow *analysis* (execution stays manual/human) | ◐ |
| **PageSpeed/CrUX** | lab+field CWV | CWV recs w/ template grouping; post-fix validation runs | ● |
| **WordPress (plugin + REST)** | inventory, fields, plugin fields (Yoast/RankMath), users, revisions | full change-batch deployment: meta/headings/alt/schema/canonicals/redirects/content/internal links; staging targets; revision mapping; conflict-safe writes | ● |
| **Shopify / Webflow / Drupal / Magento / headless (adapter SDK)** | as above per CMS capability map | as above; capability-degraded gracefully with "what we can/can't change here" | ○ |
| **Script/edge connector (pixel/worker)** | render check, bot telemetry | fallback deploy layer, explicitly labeled overlay; never hidden content; parity warnings | ○ |
| **Slack / Teams** | – | alerts, approvals deep links, digests, operator Q&A (Coworker-style) | ● Slack; Teams ◐ |
| **Jira / GitHub** | ticket status | developer handoff: issues with diffs + acceptance criteria; status sync back to batch | ◐ |
| **Google Sheets / CSV** | imports (keywords, redirects, inventories) | exports of any table; scheduled exports | ● basic |
| **Webhooks (in/out) + Enterprise API** | external triggers | event bus: rec.created, batch.approved, deploy.verified, alert.fired…; full REST/GraphQL API | ◐/○ |
| **BigQuery/warehouse export** | – | nightly project-data export for BI | ○ |
| **Wayback/HTML archive** | historical page states | regression forensics; content-loss recovery evidence | ○ |
| **Security scanners** | malware/blacklist status | security findings → alerts (no auto-remediation) | ○ |

## 3. Internal data platform

- **Ingestion:** connector pollers + webhooks → raw landing (immutable) → normalize → project-scoped marts. Backfills on connect (GSC 16 mo where available). Rate-limit aware; per-tenant fairness.
- **Storage tiers:** OLTP (Postgres, tenant-scoped schemas/RLS) · analytics columnar store (ClickHouse-class) for time series (ranks, GSC, crawls) · object storage (screenshots, HTML snapshots, artifacts) · queue/stream backbone.
- **Entity model spine:** Org → Workspace → Project → {URL, Keyword, Query, Competitor, Location, ContentItem, Issue, Recommendation, Batch, Deployment, Revision, SERPSnapshot, Report, Alert, Task, MemoryEntry, Decision} — every fact keyed to project + entity + time. Supports required analysis levels: domain/project/folder/page/URL/link/keyword/query/competitor/location/device/user/team/org (folder = computed URL hierarchy dimension; device = dimension on rank/CWV/analytics facts).
- **Snapshots & diffs:** crawls and SERPs immutable snapshot sets; diff engine is a shared service (crawl diff, SERP diff, content diff, batch preview diff).
- **Data quality:** confidence flags at row level (challenge pages, render failures, provider anomalies); gap-honest time series (no interpolation; explicit "not collected" markers); reconciliation rules when sources disagree (GSC clicks vs GA sessions — show both, explain).
- **Provenance metadata** on every metric: source, method, collected_at, license class (affects export/display rights).

## 4. Data governance

Residency options (US/EU) at org level (enterprise); retention configurable per data class; deletion workflows honoring legal holds; PII minimization (we store business web data; user PII limited to account data; Clarity recordings referenced, not copied); provider data-processing terms tracked per connector; export completeness guaranteed (customer owns their data + AI knowledge bundle per [10](10-session-persistence.md) §8).

## 5. Failure & degradation patterns

Connector down → banner on affected views + operator awareness ("GSC stale since {t}; conclusions may lag") + alert; quota exhausted at provider → queued with ETA + visible ledger; partial data → render partial with explicit coverage note (never silent truncation); repeated failure → guided repair (reauth) + support escalation path.
