# 04 · Detailed User Journeys

Ten end-to-end journeys with steps, system behavior, states, and exit criteria. Screens referenced from [21-screens-dashboards.md](21-screens-dashboards.md); workflows detailed in [08-system-workflows.md](08-system-workflows.md).

---

## J1 · Organization onboarding (Dana, Org Admin) — Day 0
1. Sign up → create Organization → (optional) SSO later; MFA prompted.
2. Create Workspace ("EMEA Brands"), invite teammates with roles; seats metered visibly.
3. Org defaults wizard: automation ceiling (e.g., Level 2 max), approval matrix by risk tier, brand library stub, legal/compliance blocks, retention, tool allowlist, notification channels (connect Slack).
4. Exit: org ready; empty portfolio screen with "Create your first project" CTA + sample project offer (sandbox).
**System:** audit-log entries for every governance change; defaults become inherited policy layers.

## J2 · Project creation & operator onboarding (Ravi + Dana) — Day 0–1
1. "New Project" wizard: domain → scope (domain/subdomain/path) → market+language → CMS auto-detect (WordPress found) → integration checklist (GSC, GA4, Clarity, GBP, keyword provider), each with scoped-permission preview and "email my developer"/share-connect-link options → policy review (inherited org rules shown, project overrides) → automation level (default L1 Recommend) → confirm.
2. System provisions: project record, **permanent operator session**, memory store, workspace files, initial instructions (org+project layers), baseline monitors, initial crawl job (budget preview shown), SERP baseline for seed keywords, screenshot baseline.
3. Operator onboarding interview (async chat + form hybrid): business, audience, markets, money pages, competitors, conversions, restrictions, existing penalties/history. Answers → structured **business memory** (user-editable, versioned).
4. First-value moment (<24h): "Initial Audit & Opportunity Brief" — top issues w/ evidence, quick wins, strategy skeleton, suggested next actions; delivered in Command Center + email/Slack.
**Exit:** project Active; baseline snapshot stored; operator has current-state context.

## J3 · Daily triage (Ravi, then Tomás) — recurring
1. Open project Command Center: state banner (last crawl, data freshness), overnight changes (new issues, rank moves w/ SERP thumbnails, alerts), operator's suggested top-3 actions with evidence.
2. Ravi asks operator: "What changed since yesterday and what should I do first?" → sourced answer citing crawl diff, GSC deltas, SERP screenshots.
3. One-click: convert suggestion → task (assign Tomás) or → change batch (goes to approval).
**Exit:** triage < 10 min; actions tracked.

## J4 · Traffic-drop investigation (Elena asks; operator answers; Tomás fixes)
1. Elena (Viewer) asks in Command Center: "Why is organic traffic down this month?"
2. Operator correlates: GSC clicks by page/query cluster, crawl diffs (canonical change deployed June 28), CWV regression on template, SERP screenshots showing competitor feature gains; produces explanation with confidence + evidence links; distinguishes correlation vs causation.
3. Proposes remediation plan → creates prioritized recommendations; Dana approves batch; Tomás reviews technical items; deploy via CMS; verification passes; monitoring annotates timeline.
4. Two weeks later, operator posts outcome note: recovery %, what worked; learning memory updated.
**Exit:** documented incident → resolution → outcome, all linked.

## J5 · Content production (Priya + writer + Bill the client)
1. Topical map from seed topics tied to inventory → select cluster → roadmap items (new/update/merge).
2. Brief generated (rules-aware); Priya edits, assigns writer; writer drafts in editor (or AI draft under rules); section-level suggestions; claims checker flags unsupported claims; legal locks protected.
3. Review workflow: writer → Priya (edit) → Bill (client approve, portal) → scheduled publish via CMS connector; revision history kept; old version restorable.
4. Post-publish: internal-link suggestions batch; rank + decay monitoring; content scorecard.
**Exit:** published content traceable brief→draft→approvals→deploy→outcome.

## J6 · Technical fix through approval to verified deploy (Tomás + Sasha) — the core loop
1. Audit finds canonical conflict cluster (root cause: category template) — one recommendation, 1,284 URLs, evidence rows, impact estimate, risk=medium, validation plan auto-attached.
2. Tomás converts to change batch → previews exact before/after per URL (sampled) → validation passes (no robots conflicts, no plugin-field overwrite) → requests approval (matrix: technical tier needs Tomás + Sasha).
3. Sasha reviews diff + staging deploy → approves → production deploy in window → **post-deploy verification** (live fetch, render, validator) → verified ✅; revision snapshot stored; rollback armed.
4. Monitoring: indexation + rankings tracked; timeline annotated; outcome recorded to learning memory.
**Failure branch:** verification fails → auto-rollback per policy → incident note → operator revises plan.
**Exit:** fixed, verified, reversible, attributed.

## J7 · Monthly strategy review (operator-generated; Dana consumes)
1. Operator compiles: completed work, issue deltas, rank/traffic/conversion changes, competitor moves, AI-visibility changes, next-month priorities with expected impact; every claim evidence-linked.
2. Dana adjusts priorities (drag/approve); decisions recorded to decision memory with rationale.
3. Report published to stakeholders (role views); client version white-labeled.
**Exit:** stored review; strategy memory updated; next cycle seeded.

## J8 · Agency client reporting & portal (Marco + Bill)
1. Marco sets report schedule (monthly, white-label, client view) per project; portal invite to Bill (Client role).
2. Bill sees: plain-language summary, before/after examples, SERP screenshots as proof, approval queue (2 pending), comment threads.
3. Bill approves title-tag batch; deploy proceeds; portal shows verified state.
**Exit:** client engaged in-platform; no email-thread approvals.

## J9 · Local campaign (Jordan)
1. Connect GBP (org-level auth, location mapping); import 40 locations to project.
2. Configure grid scans (radius/drive-time, layers) — **cost preview** before save; schedule monthly.
3. Review inbox: AI reply drafts queued for approval (auto-approve rule allowed only for 5★ + no-text reviews); posts calendar; local landing-page recommendations with schema.
4. Per-location report; franchise rollup.
**Exit:** locations tracked, reviews on SLA, local pages shipping.

## J10 · Incident: bad change / rollback / trust recovery (Sasha)
1. Alert: deployed meta batch correlates with CTR drop on 40 URLs (monitor rule) OR verification regression detected on re-crawl.
2. Sasha opens deployment record: diff, approvals, verification history; clicks **Rollback (partial: 40 URLs)** → snapshots restored → verification confirms → timeline annotated; operator drafts incident summary (cause hypothesis, prevention rule suggestion).
3. Policy engine suggestion: add rule "CTR-sensitive template titles require A/B canary first" → Dana approves rule; learning memory records failure pattern.
**Exit:** reversible in minutes; institutional learning captured.

---

## Journey-level UX requirements (rolled into [18](18-ux-strategy.md)/[22](22-ui-states.md))
- Every journey has an empty state (first-run), loading state (skeleton ≤ 3 s or progress with ETA), error state (cause + retry + support path), and success state (what changed + next action).
- No journey step may dead-end: every screen names the next action.
- All approvals reachable in ≤ 2 clicks from notification (email/Slack deep link).
- Data freshness visible on every analytical view (as of {timestamp}; refresh affordance with cost preview when applicable).
