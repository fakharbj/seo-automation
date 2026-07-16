# 19 · Main UX Report (competitor-grounded findings → our decisions)

Companion to [18-ux-strategy.md](18-ux-strategy.md). Findings from the hands-on SearchAtlas walkthrough (evidence: [research notes](../research/searchatlas-notes.md)), each mapped to a binding design decision for our platform.

## 1. Navigation & IA findings

| # | Finding (observed) | Consequence | Our decision |
|---|---|---|---|
| N1 | 12+ top-level modules, each with its own submenu and its own "project" concept (OTTO site, audit project, KRT project, Site Explorer domain, GBP project, report project) | Users re-create the same site 6×; mental model shatters; features orphaned | Single Project entity; project-scoped nav; global switcher; modules are tabs of the project, not silos ([20](20-navigation-ia.md)) |
| N2 | Two coexisting homes (Classic vs Agent Hub) + V2/V3 product forks (Reports, OTTO, API) | Trust erosion; doc/help confusion | One UI generation at a time; migrations complete behind flags |
| N3 | Agent (Atlas) is a slide-over with per-chat project binding, separate from the data UI | AI answers detached from screens; no continuity | Operator embedded in project context; screen-context handoff ("ask about this view") |
| N4 | Report view hides global nav entirely | Users stranded; back-button dependence | Persistent shell; full-screen modes keep an exit affordance |

## 2. Trust & evidence findings

| # | Finding | Our decision |
|---|---|---|
| T1 | Recommendation banners are template strings ("4.6K issues detected → use Authority Builder") with no evidence link | Every rec carries evidence chips; no CTA without a "why" |
| T2 | No SERP screenshots anywhere; rank history has silent multi-month gaps rendered as if continuous | SERP evidence service (Epic N); gap-honest charts with explicit "not collected" markers |
| T3 | Crawler ingested bot-challenge pages ("Robot Challenge Screen") as top-importance content; AI suggested titles for them | Data-confidence pipeline; quarantined rows never feed AI or scores; confidence visible |
| T4 | Metric zoo (DP + DR + DA + TF/CF + Spam Score) with zero provenance | Fewer metrics, each with source/method/collected-at tooltip; estimates labeled |
| T5 | Weekly-crawl staleness: fixed issues stay flagged; scores outdated; help docs apologize | Per-URL/issue instant re-check; freshness labels; staleness-aware operator answers |
| T6 | "AI ROI $0 / Time saved –" gamification counters with no methodology | Outcome ledger with method notes; no vanity counters |

## 3. Safety & control findings

| # | Finding | Our decision |
|---|---|---|
| S1 | One binary Autopilot toggle; "Deploy all in category" one click; no approval workflow, no reviewer roles | Levels 0–4 × category; approval matrices; typed confirmations scaled to risk |
| S2 | Un-deploy wipes third-party plugin fields; OTTO robots meta overrode Yoast noindex | Snapshot-restore semantics; third-party field preservation tests; conflict detection pre-deploy |
| S3 | Hidden content injection (NLP modules, hidden headings, FAQ blocks, community-backlink divs) documented in their own help center | Platform guardrail: nothing hidden, ever; policy engine hard-block + audit |
| S4 | Link exchange (2:1 ratio), cloud-stack purchased links, self-award press releases | Excluded by policy; refusals explain why; ethical-authority workflows only |
| S5 | Deep Freeze: cancel and your optimizations survive only on their CDN | CMS-native writes persist for the customer; clean offboarding is a marketed feature |
| S6 | Auto-replies to 100% of GBP reviews possible without approval | Reply drafts default to approval; auto-rules narrowly scoped (e.g., 5★ no-text) |

## 4. Workflow findings

| # | Finding | Our decision |
|---|---|---|
| W1 | Fix lists are per-issue-type only; no cross-type batch, no assignee, no status beyond deployed/not | Change batches (multi-type), owners, statuses, comments; task linkage |
| W2 | Suggestions blank until quota/Autopilot generates them; empty cells unexplained | Generation states explicit (queued/generating/failed+retry/needs-quota with CTA) |
| W3 | Review-queue backpressure exists for content ("clear the review queue before generating more") — good | Adopt: WIP limits per stage, configurable |
| W4 | Approval = only content statuses (manual dropdowns); nothing enforces them | Enforced transitions by role; audit trail |
| W5 | Per-category "Refine Prompt" (1000 chars, sync-to-all) is their whole rules system | Layered rules engine with versioning, dry-run, in-context "locked by rule R-12" indicators |
| W6 | Alerting: email only, 5 alerts max, fixed daily cadence | Unlimited rules, multi-channel, severity routing, real-time critical |

## 5. UI-craft findings

| # | Finding | Our decision |
|---|---|---|
| U1 | Dead buttons (Brand Vault, Domain Report) fail silently | Interaction contract: every control responds <100 ms w/ feedback; dead-control lint in E2E |
| U2 | Endless skeletons (SERP table), blank white page during heavy scroll | Loading budgets + progress w/ cause; virtualization; degradation ladder |
| U3 | "Hi, ." / "Welcome back," with empty name | Copy fallbacks required for every variable; content-QA pass |
| U4 | Onboarding tooltip tour blocks header controls until dismissed | Tours never intercept functional controls; dismiss-all; resume later |
| U5 | Good: side-by-side ORIGINAL vs AI FIX with char counts + edit/regenerate | Adopt as universal Diff Card, plus lint flags + evidence + comments |
| U6 | Good: named rank buckets, movement chips, per-column filters, Manage Columns, watchlists | Adopt in table system |
| U7 | Good: install-method comparison, "Email my developer", share-connect links, read-only trust copy | Adopt in onboarding |
| U8 | Good: quota cost preview on heatmap scans | Generalize: cost preview on every metered action |
| U9 | Preview modal renders SERP-snippet + simulated browser, but live page shows 403 with no explanation | Preview fallbacks: explain why render failed + alternative (cached snapshot) |
| U10 | Upsell noise everywhere (banner, toast, badges, embedded videos) | No promotions inside workflows; learning content in help panel only |

## 6. Portal & collaboration findings
Competitor has no client portal, no comments, no mentions, no assignments (beyond a content assignee column), no approval inbox. → Our collaboration layer (tasks, comments, approvals, client portal) is a category differentiator, specced in Epics L/O and [21](21-screens-dashboards.md).

## 7. Summary: the ten UX bets
1) Project-first IA · 2) Operator embedded in context · 3) Universal Diff Card · 4) Evidence chips everywhere · 5) Approval queue ≤2 clicks · 6) SERP visual evidence · 7) Gap-honest analytics · 8) Risk-proportional friction + kill switch · 9) Enterprise table system · 10) Never-empty states that teach.
