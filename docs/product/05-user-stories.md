# 05 · Detailed User Stories (with per-story acceptance criteria)

Epics A–J retain the draft's stories (refined ⟡ where the competitor study exposed gaps). Epics K–T are new. Global acceptance standards, Definition of Ready/Done, and the traceability matrix live in [06-acceptance-criteria.md](06-acceptance-criteria.md). Priorities: P0 = MVP, P1 = fast-follow, P2 = enterprise/autonomy phases.

---

## Epic A · Permanent Project Session

**US-A01 · Create a permanent session (P0)** — As an org administrator, I want every project to receive one permanent operator session, so that each project has a continuous AI SEO operator.
AC: unique session created with project; session ID permanently linked to project ID; session cannot access other projects (enforced by gateway, tested); session loads layered instructions (platform+org+project); only authorized tools attached; creation audit-logged; status visible on project card. ⟡ AC-8: session record includes provider, model, created-by, and rehydration pointer to memory store.

**US-A02 · Resume the project session (P0)** — As an SEO user, I want the same session to resume whenever I open the project.
AC: gateway retrieves permanent session by project; **latest project state injected** before first response (crawl date, issue counts, pending approvals, recent deploys, focus, alerts — all timestamped); prior decisions retrievable; unresolved work listed on request; conversation continuity preserved; resume works after provider interruption (recovery path); resume p95 < 10 s.

**US-A03 · Maintain continuity (P0)** — As an SEO manager, I want the session to remember strategy and decisions.
AC: business goals, audience, terminology, restrictions retained across ≥ 90 days and ≥ 500 interactions (test fixture); accepted/rejected recommendations recorded with reasons; major decisions summarized to decision memory within 1 min of occurrence; "why did we decide X?" returns the decision record + rationale + link; memory edits are versioned and attributable.

**US-A04 · Refresh current state (P0)** — As a project user, I want the session to use current data, not stale chat context.
AC: state injection includes latest crawl status, issue totals, ranking/traffic deltas, pending approvals, recent deployments, current focus; every datum carries timestamp; stale (>7d) data flagged in operator answers; high-risk actions blocked on stale data per policy (⟡ from SearchAtlas weekly-crawl staleness pain).

**US-A05 ⟡ · Session health & replacement (P0)** — As an administrator, I want to see session health and safely reset/replace/fork/archive a session.
AC: health states (active/idle/degraded/unrecoverable) with heartbeat; replace = new provider session rehydrated from memory store with zero knowledge loss (checklist verified); fork creates sibling for experiments (P1); all lifecycle ops audit-logged and permission-gated.

## Epic B · Enterprise Project Management

**US-B01 · Manage thousands of projects (P1)** — As an enterprise admin, I want to manage thousands of projects/sessions.
AC: search/filter by name, domain, tag, client, market, team, health, status; grouping; bulk policy apply with preview + dry-run; usage per project; inactive sessions archivable (quota freed ⟡); portfolio p95 load < 2 s at 5k projects.

**US-B02 · Isolate project data (P0)** — As a security administrator, I want strict tenant/project isolation.
AC: every tool request carries org+project identity; queries project-scoped by construction (tested with cross-tenant probes); CMS credentials project-scoped; session tools cannot widen scope; cross-project attempts blocked + logged + alertable; isolation covered by automated security tests in CI.

**US-B03 · Configure autonomy (P0)** — As an org admin, I want to set what each session may do automatically.
AC: Levels 0–4 selectable per project; ⟡ per issue-category overrides (e.g., alt-text L3, robots always L2); org ceiling wins over project setting; high-risk actions always approvable regardless of level; level changes audit-logged + take effect immediately; current level visible in Command Center.

## Epic C · Website Discovery & Crawling

**US-C01 · Run a complete crawl (P0)** — AC: config reviewable (scope, budget, JS rendering, speed, exclusions, robots respect); progress visible with partial findings; results stored as immutable snapshot; operator summarizes findings with counts + evidence; crawl cost/budget shown before start; re-crawl of single URL on demand ⟡.

**US-C02 · Compare crawl snapshots (P0)** — AC: any two snapshots diffable; new/resolved/reopened issues identified; page-level changes listed; operator explains significant regressions; diffs feed monitoring alerts.

**US-C03 ⟡ · Crawl data quality (P0)** — As a technical SEO, I want the crawler to detect bot-challenges, error shells, and render failures, so that AI never works from garbage.
AC: challenge/CAPTCHA pages classified (not treated as content); HTTP 202/challenge titles ("Robot Challenge Screen") quarantined with data-confidence=low; render-verification sample per template; low-confidence rows excluded from AI suggestion generation and importance scoring; data-confidence visible per row/report.

## Epic D · Technical SEO Intelligence

**US-D01 · Detect all major technical issues (P0)** — AC (retained): broken links, redirect chains/loops, canonical conflicts, indexability, sitemap, robots, hreflang, structured-data, performance, JS-rendering issues detected; every finding carries evidence rows. ⟡ plus: per-issue "health gain"/impact estimate; severity; affected counts; false-positive feedback control on each finding.

**US-D02 · Diagnose root causes (P0)** — AC: findings grouped by likely root cause; template vs CMS vs page-level distinguished; confidence shown; reasoning viewable; root-cause fixes ranked above symptom fixes.

**US-D03 · Detect malicious changes (P1)** — AC: injected links/spam pages/suspicious redirects/unexpected template changes/cloaking indicators flagged; evidence snapshots saved; automatic deletion prohibited without approval; security-alert channel routing.

**US-D04 ⟡ · Instant re-validation (P0)** — As a user, I want to re-check a fixed URL/issue on demand, so fixed items don't stay flagged for a week.
AC: per-URL and per-issue "Re-check now" with rate limits; verification updates lifecycle (fixed → verified) and timestamps; re-check consumes visible quota; bulk re-check for a batch after deploy.

## Epic E · Keyword & Competitor Intelligence

**US-E01 · Keyword research (P0)** — AC (retained): multi-source, intent classified, volume/difficulty shown with provider provenance ⟡, business-relevance consideration, dedup, explainable selection/rejection; lists + CSV/Sheets import/export.

**US-E02 · Cluster keywords (P0)** — AC: semantic + SERP-overlap + intent clustering; user-adjustable clusters; primary/supporting assignment; conflicting URL targets flagged (cannibalization); clusters persist to keyword-to-URL map.

**US-E03 · Analyze competitors (P0)** — AC: search vs business competitors separated; shared/missing keywords; weak-content areas; SERP-feature comparison; backlink comparison (P1); findings convert to actions/recommendations.

**US-E04 ⟡ · Track rankings with evidence (P0)** — As an SEO, I want daily rank tracking with visual proof.
AC: daily checks (desktop+mobile, country/city); named buckets + movement summaries; per-keyword history with ranking URL per date; **SERP screenshot stored per check for tracked keywords**, retained ≥ 13 months, diff/compare viewer; screenshots attachable to recommendations/reports; missing-data gaps impossible to confuse with "not ranking" (explicit states) ⟡.

## Epic F · Content Strategy & Optimization

**US-F01 · Content roadmap (P0)** — AC (retained): new/update/merge/prune recommendations; cluster mapping; business value; owners & dependencies; roadmap exports; ties to inventory (nothing recommended that duplicates existing coverage without saying so ⟡).

**US-F02 · Content briefs (P0)** — AC (retained): audience, intent, primary/supporting keywords+entities, structure, internal links, schema, conversion objective; ⟡ rules-aware (brand tone/voice/positioning, banned claims, legal locks pre-inserted); brief versioned; writer-assignable.

**US-F03 · Rewrite content (P0)** — AC (retained): brand voice enforced; legal/approved text preserved (locked spans); unsupported claims flagged; side-by-side diff; section-level accept; old version recoverable. ⟡ every AI draft records rule-set version used.

**US-F04 · On-page optimization (P0)** — AC (retained): titles/descriptions/headings/alt/internal links/schema/canonicals prepared; keyword-stuffing prevention; all outputs flow into change batches (Epic H), never direct writes.

**US-F05 ⟡ · Editorial workflow (P0)** — As a content lead, I want statuses + approvals + revision history for every content item.
AC: states draft→in review→approved→scheduled→published→archived; role-gated transitions; comments/mentions; revision history with restore; approval required before publish (configurable); audit trail.

## Epic G · Architecture & Internal Linking

**US-G01 · Visualize structure (P1)** — AC (retained): page/folder views, depth, orphans, clusters, broken paths; filters by traffic/status/indexability; export.

**US-G02 · Internal-linking plan (P0)** — AC (retained): existing links considered; topical relevance; anchor variation; orphan priority; preview; bulk deployment via approval; ⟡ source-page diversity enforced (no single-source link farms — observed SearchAtlas defect); per-link accept/reject.

## Epic H · Local, AEO/GEO & AI Visibility

**US-H01 · Local SEO (P1)** — AC (retained): local keyword research; location-page audits; local schema; business-info validation; local rank tracking (grid + Local Pack); fake locations/claims prohibited (policy engine). ⟡ grid scans show cost preview; schedules timezone-aware.

**US-H02 · Answer-engine readiness (P1)** — AC (retained): question mining; direct-answer sections; entity coverage; structured formats; human usefulness prioritized; unsupported FAQ markup avoided.

**US-H03 · LLM visibility tracking (P1)** — AC (retained): configured prompts monitored per model; brand + competitor mentions recorded; citations captured where available; timestamps; observation vs prediction separated. ⟡ plus: answer screenshots archived; sentiment; answer position; source-gap analysis generating recommendations; visibility trend charts.

**US-H04 ⟡ · GBP operations (P1)** — As a local manager, I want reviews/posts/info managed with approvals.
AC: multi-location connect + mapping; review inbox with AI reply drafts gated by approval (configurable auto-rules per rating); posts calendar with approval; info-change tracking with rollback; per-location + rollup reporting.

## Epic I · CMS Implementation

**US-I01 · Connect the CMS (P0)** — AC (retained): read-only and read-write modes; encrypted, project-scoped credentials; domain-restricted tools; permission preview; instant revoke. ⟡ connector health monitor (last sync, error surfacing); staging target support (P1).

**US-I02 · Prepare change batch (P0)** — AC (retained): before/after per item; affected pages; risk class; expected benefit; validation results; approval status. ⟡ conflict detection with third-party SEO plugin fields (never wipe Yoast/RankMath values — restore-safe), external schema validator pre-check.

**US-I03 · Deploy approved changes (P0)** — AC (retained): only approved items deploy; permissions enforced; partial failures reported per item; live verification (fetch + render + validators); revision history created; rollback armed. ⟡ deploys idempotent + resumable; deploy windows schedulable.

**US-I04 · Roll back (P0)** — AC (retained): full and partial rollback; dependency checks; verified restoration; logged; permission-gated. ⟡ rollback restores third-party fields from snapshot (no data loss); rollback SLA p95 < 5 min for ≤ 1k URLs.

## Epic J · Monitoring & Learning

**US-J01 · Continuous monitoring (P0)** — AC (retained): scheduled crawls; critical alerts; new/resolved tracking; planned-change suppression; configurable thresholds; operator summarizes changes. ⟡ channels: email+Slack (MVP), Teams/webhook (P1); unlimited alert rules; severity routing.

**US-J02 · Connect actions to outcomes (P0)** — AC (retained): deployments annotated on performance timelines; before/after comparisons; rank/traffic/conversion deltas; correlation ≠ causation labeling; results influence future recommendations (learning memory write).

**US-J03 · Recurring reviews (P0)** — AC (retained): weekly/monthly reviews summarizing work, issues, performance, competitors, next priorities; stored in project history; ⟡ review decisions feed decision memory; client-facing variant.

## Epic K ⟡ · Unified Project & Portfolio (new)

**US-K01 · One project, all capabilities (P0)** — As any user, I want a single project entity so I never create per-module projects.
AC: creating a project provisions audit/rank/content/report capability slots automatically; no module has a separate "create project" flow; module data joins on project ID; navigation is project-scoped with a global project switcher.

**US-K02 · Portfolio health & comparison (P1)** — AC: portfolio table with health, deltas, criticals, approvals, usage; saved views; comparison view (N projects side-by-side); export.

## Epic L ⟡ · RBAC, Governance & Audit (new)

**US-L01 · Role-based access (P0)** — As an org admin, I want system roles with project-level scoping.
AC: roles per [07-roles-permissions](07-roles-permissions.md); grants at org/workspace/project levels; least-privilege defaults; UI hides unauthorized actions (and API enforces); permission changes take effect ≤ 1 min; all changes audit-logged.

**US-L02 · Approval matrices & separation of duties (P0)** — AC: approval requirements per risk tier configurable at org level; author ≠ approver enforceable; multi-approver (N-of-M) for high risk (P1); approvals recorded with diff hash, approver, timestamp.

**US-L03 · Immutable audit log (P0)** — AC: append-only log of auth events, permission changes, rule changes, approvals, deployments, rollbacks, credential/connector events, session lifecycle, exports; filterable UI; CSV/JSON export (P1); retention configurable (enterprise).

**US-L04 · Client role & portal (P1)** — AC: client sees only assigned project(s); can view reports, comment, approve assigned items; zero cross-tenant leakage (tested); white-label portal skin.

**US-L05 · Org-wide kill switch (P0)** — As a security admin, I want to pause all automation instantly.
AC: one action pauses deploys+autonomy org-wide or per project; running jobs halt safely; state banner shows paused; resume permission-gated; drill documented.

## Epic M ⟡ · Rules & Policy Engine (new)

**US-M01 · Layered rules (P0)** — As an org admin, I want platform/org/project/page rule layers with clear precedence.
AC: platform guardrails immutable; org rules (brand library, legal blocks, approval matrix, tool allowlists); project rules (tone/voice/audience/positioning, URL protections, robots/canonical locks, keyword governance, automation per category); page locks (legal text spans); precedence documented + shown in-context ("this field is locked by org rule R-12").

**US-M02 · Rule authoring & testing (P1)** — AC: rules versioned with author + reason; dry-run mode ("what would this block in current backlog?"); rule diffs; effective-rules preview per project; rule changes audit-logged.

**US-M03 · Policy-safe tactics enforcement (P0)** — AC: link-scheme, hidden-content, fake-review/award/location, doorway, deceptive-schema actions are unexecutable (server-side), with clear refusal messaging citing policy; refusals logged; policy list published in product docs.

## Epic N ⟡ · SERP Evidence Service (new)

**US-N01 · Capture & store SERP screenshots (P0)** — As an SEO, I want scheduled + on-demand SERP captures.
AC: capture per tracked keyword per check (device × location); on-demand capture with cost preview; storage with retention policy (≥ 13 months); screenshots linked to keyword+date+ranking record; position highlighted in image where result found ⟡; capture failures visible with retry.

**US-N02 · Compare & attach (P0)** — AC: side-by-side/date-slider comparison; attach to recommendations, reports, incidents; share link with access control; export to PDF/report.

## Epic O ⟡ · Notifications & Tasks (new)

**US-O01 · Notification center + channels (P0)** — AC: in-app inbox; email + Slack (MVP); per-user preferences by event type/severity/project; deep links to the exact object (approval, alert, report); digest option.

**US-O02 · Task management (P0)** — AC: tasks with assignee, due date, status, comments, links to recommendations/batches/content; my-tasks view; project board (P1); activity history; @mentions notify.

## Epic P ⟡ · Metering, Quotas & Billing readiness (new)

**US-P01 · Usage metering (P0)** — AC: metered units (crawled URLs, tracked keywords, SERP captures, AI actions/tokens, seats, projects) recorded per org/workspace/project; usage dashboard; export.
**US-P02 · Fair quota rules (P0)** — AC: cost preview before expensive actions; failed jobs auto-refund; deleting/archiving frees quota immediately; no hidden debits (every debit visible in usage ledger).
**US-P03 · Plans & entitlements (P1)** — AC: entitlement checks server-side; upgrade paths; enterprise custom limits; billing provider integration behind interface.

## Epic Q ⟡ · Reporting (new; details in [17](17-reporting-system.md))

**US-Q01 · Narrative project report (P0)** — AC: sections what happened / why / what changed / improved / declined / fixes / next / expected impact / evidence / risks / priorities / progress / results; every claim evidence-linked; freshness labels; never-empty (missing data ⇒ explicit "connect X to unlock" block).
**US-Q02 · Role views & scheduling (P1)** — AC: exec/client/SEO/dev/content variants from same data; schedules (weekly/monthly); share links with access control; white-label (P2); presentation/PDF export.

## Epic R ⟡ · Session Persistence & Portability (new; details in [10](10-session-persistence.md))

**US-R01 · Everything persisted in our DB (P0)** — AC: transcripts, summaries, memories, decisions, strategies, tasks, recommendations, approvals, tool outputs, audit results, deployment + monitoring history stored in platform DB independent of AI provider; loss of provider session ⇒ zero knowledge loss (drill test).
**US-R02 · Rehydration (P0)** — AC: new provider session bootstraps from memory store to answer continuity probes (goals? restrictions? last decisions? open work?) with ≥ 95% fidelity on eval set; rehydration ≤ 60 s.
**US-R03 · Provider abstraction (P1)** — AC: operator runtime interface (create/resume/inject/tool-call/summarize) with Claude adapter; second adapter proves portability in staging; per-org provider/model policy (P2).
**US-R04 · Export & ownership (P1)** — AC: full project knowledge export (JSON + MD bundle); import into new org/instance; documented schema.

## Epic S ⟡ · Data Quality & Provenance (new)

**US-S01 · Provenance on every metric (P0)** — AC: each metric shows source (provider/API/crawl), collected-at, and method tooltip; estimates labeled as estimates; conflicting sources reconciled with explanation.
**US-S02 · Freshness & gap honesty (P0)** — AC: charts render explicit gap markers (no interpolation across missing days); "not ranking" ≠ "not checked" states distinct; stale panels carry refresh affordances.

## Epic T ⟡ · Onboarding & In-product guidance (new)

**US-T01 · Guided project setup (P0)** — AC: wizard completes in ≤ 10 min; integration steps skippable + resumable; "email my developer" and share-connect-links; checklist persists until done; sandbox/demo project available.
**US-T02 · First-value brief (P0)** — AC: within 24 h of setup (given crawl completes), operator posts Initial Audit & Opportunity Brief; measured activation event.

---

### Traceability
Requirement-source → story mapping and the acceptance-test matrix are in [06-acceptance-criteria.md](06-acceptance-criteria.md). MVP story subset: all P0 above = release scope of [23-mvp-scope.md](23-mvp-scope.md).
