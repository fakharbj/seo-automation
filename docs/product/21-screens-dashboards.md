# 21 · Screen & Dashboard Requirements

32 core screens. Each lists: purpose, primary personas, key components, and non-negotiable requirements (states per [22](22-ui-states.md) are implicit for all).

## Global
1. **Portfolio Dashboard** (P1 Dana, P4 Marco) — project table/cards: health, Δclicks, Δpositions, criticals, pending approvals, usage, session health; filters/groups (client, market, team, tag); saved views; bulk policy actions; export. Req: p95 <2 s @5k projects; drill = 1 click.
2. **Org Approvals Inbox** (approvers) — cross-project queue; tier/type filters; diff-card previews inline; bulk approve within same tier+project; SLA aging indicators.
3. **My Tasks / Org Tasks** — assignments, due dates, links to objects; board (P1) + list.
4. **Org Reports** — scheduled + generated library; portfolio digests.
5. **Clients** (agency) — client directory, portal status, per-client usage/outcomes.
6. **Admin · IAM** — users, roles, grants, seats; SSO/SCIM (ent.); access review export.
7. **Admin · Rules & Policies** — layered rule editor, versions, dry-run results, approval matrix, automation ceilings, freeze calendar.
8. **Admin · Connectors** — org-level integrations, credential vault view (masked), health board, share-connect links.
9. **Admin · Usage & Billing-readiness** — metering ledgers, budgets, quota posture, plan entitlements.
10. **Admin · Audit Log** — filterable immutable log; export.
11. **Kill Switch & Automation Posture** (Sec/Org admin) — org/project automation states, engage/resume with typed confirm; drill history.

## Project
12. **Command Center** (all) — state banner (freshness, level, session health, quota), Top-3 operator actions (evidence chips), activity stream, KPI strip, operator chat dock. Req: 10-second comprehension; everything deep-links.
13. **Recommendations Inbox** — table+detail split; root-cause grouping toggle; filters (type/severity/impact/status/assignee); bulk triage; feedback affordance. Req: score-factor breakdown visible.
14. **Recommendation Detail** — schema fields ([16]) humanized; evidence panel; validation plan; handoff buttons (batch/task/brief/ticket); history & comments.
15. **Audit Overview** — health score + segments; category cards w/ severity chips + affected bars; crawl status/history; compare snapshots CTA.
16. **Issue Detail** — affected URL table (virtualized), evidence rows, health-gain/impact, per-URL re-check, ignore w/ reason, how-to-fix, create-batch.
17. **URL Inventory (Page Explorer)** — all crawled URLs; per-column filters; manage columns; importance+confidence; page detail drawer (issues, metrics, history, snapshots).
18. **Site Architecture** (P1) — depth/orphan/cluster visualization; filters; export.
19. **Keywords & Rankings** — tracked table (buckets, movement, intent, SERP features, volume, URL); device/location tabs; add/import; per-keyword drawer (daily history + ranking URL + **SERP screenshot strip**).
20. **SERP Evidence Viewer** — screenshot compare (date slider/side-by-side), result highlight, attach/share.
21. **Keyword Research & Clustering** — research workspace, lists, clusters, keyword→URL map w/ conflicts.
22. **Competitors** — tracked competitors, share-of-voice, gap tables, SERP-feature comparison, moves feed.
23. **Content Hub** — inventory w/ scores/decay/cannibalization; roadmap board (new/update/merge/prune); filters.
24. **Brief & Editor** — brief panel + editor w/ rules-aware assistance, locked spans, claims flags, section-level suggestions; version history; workflow bar (status, reviewers).
25. **Content Review (approval)** — diff view, comments, approve/request-changes; client-portal variant.
26. **Internal Linking** — opportunities (target/source/anchor), diversity indicators, preview, batch creation.
27. **Change Batches & Deployments** — batch list (status, tier, owner); batch detail: items w/ diff cards, validation results, approvals, deploy controls (window/canary/staging), verification results, revision history, rollback (full/partial).
28. **Monitoring & Alerts** — alert feed w/ ack/assign/resolve; rule builder; annotated performance timelines (deploy/algo markers).
29. **Local (GBP)** — locations grid/map, profile health, review inbox w/ AI-draft approval queue, posts calendar, grid-scan results + cost preview, per-location report.
30. **AI Visibility** — prompt/topic portfolio, per-model visibility & sentiment trends, citations table, answer archive w/ screenshots, source-gap recs.
31. **Project Reports** — report library, composer (sections, role view, schedule), report viewer (interactive narrative w/ evidence chips, comments, ask-operator).
32. **Project Settings** — profile/markets, integrations & CMS connectors (capability map, health), rules & automation levels (per category), memory & decisions browser (versioned, editable w/ permission), session admin (health, replace/fork/archive), quotas, danger zone (archive/export/delete).

## Cross-screen dashboard requirements
- KPI strip standard: value, Δ vs prior, spark, freshness, source tooltip — same component everywhere.
- All tables: server pagination/virtualization, per-column filter, sort, saved views, column manager, CSV export (permission-gated), bulk select.
- All charts: annotations layer, gap-honest rendering, downloadable data table, keyboard/screen-reader accessible.
- All destructive/irreversible actions: typed confirm + impact preview (count of affected objects).
- All screens: deep-linkable state (filters in URL), breadcrumb, help anchor, correlation-ID on errors.
- Client-portal variants (2, 25, 29, 31): white-label shell, plain-language labels, zero internal metadata leakage (enforced at API).
