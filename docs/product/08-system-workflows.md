# 08 · Main System Workflows

Deterministic platform workflows (state machines + sequences). AI-agent behavioral workflows are in [09-ai-agent-workflows.md](09-ai-agent-workflows.md). The platform enforces every transition; the AI can only request them.

## W1 · Project creation & provisioning
```
Wizard(domain, scope, market, language, CMS-detect, integrations, policies, level)
  → validate domain ownership signal (DNS/GSC/plugin heartbeat, any one)
  → create Project + capability slots (audit/rank/content/local/aivis/report)
  → provision Operator Session (provider adapter) + Memory Store + Workspace files
  → apply policy layers (platform→org→project)
  → schedule: initial crawl (budget preview accepted), GSC/GA backfill (16 mo where available),
              rank baseline + SERP screenshot baseline, CWV baseline
  → operator onboarding interview → business memory v1
  → First-Value Brief job (T+≤24h)
States: draft → provisioning → active | provisioning_failed(retryable, visible cause)
```

## W2 · Session resume & state injection (every open/interaction)
```
open(project) → gateway.resolve(session)
  → if healthy: inject CURRENT PROJECT STATE (crawl date, issue totals, deltas,
    approvals pending, recent deploys, focus, alerts, quota posture — all timestamped)
  → if degraded/lost: rehydrate from Memory Store (10-session-persistence.md §5)
  → log resume event (latency, injection payload hash)
Guards: injection payload ≤ token budget (summarize overflow); stale sources flagged;
        high-risk actions disabled when critical data stale (policy).
```

## W3 · Crawl lifecycle
```
scheduled|manual → queue(budget, scope, robots, JS%, speed, exclusions)
  → fetch fleet → render sample → parse → issue rules → data-quality guards
    (challenge/CAPTCHA quarantine, error-shell detection, confidence scoring)
  → snapshot(immutable) → diff(prev) → issue lifecycle updates (new/resolved/reopened/regressed)
  → alerts per rules → operator summary comment
Partial results stream to UI; failures resumable; per-URL on-demand recheck path (fast lane).
```

## W4 · Recommendation lifecycle (details: 16-recommendation-system.md)
```
evidence(sources) → draft rec (type, severity, confidence, impact, effort, risk,
  affected set, root cause, action, validation plan, automation eligibility)
  → state: proposed → triaged → accepted | rejected(reason→learning) | deferred
  → accepted → task | change-batch | brief (typed handoff)
  → after execution: outcome measurement window → outcome recorded → learning memory
Every transition logged; every rec carries evidence IDs; user feedback (👍/👎 + reason) captured.
```

## W5 · Change batch: prepare → validate → approve → deploy → verify → monitor
```
create batch(type, items[before/after], source rec(s))
  → validation pipeline:
      lint (lengths, duplicates, stuffing, schema validity + external validator,
            robots/canonical effects simulation)
      conflict checks (other pending batches touching same URLs; third-party
            plugin fields; CMS field mapping)
      risk classification (T1–T4) + expected benefit + blast radius
  → approval routing per matrix (07): request → (multi)approve/reject/comment
      author ≠ approver enforced; approval records diff-hash
  → deploy (window optional): staging-first (if configured) → canary subset →
      full; idempotent, resumable; per-item results
  → post-deploy verification: live fetch + render + validators + snapshot compare
      pass → status deployed_verified; fail → policy: auto-rollback | hold+alert
  → revision records (before/after, deployer, batch, rollback handle)
  → monitoring hooks: annotate timelines; outcome window opens
States: draft → validating → ready_for_approval → approved → deploying →
        verified | verify_failed → rolled_back | partially_deployed(item-level)
```

## W6 · Rollback (full/partial)
```
select deployment|items → dependency check (later batches touching same fields?)
  → confirm (permission batch.rollback; T-tier respected)
  → restore snapshots (incl. third-party plugin fields) → verify restoration
  → annotate timelines; incident note optional; learning memory entry
SLA: p95 < 5 min ≤1k URLs. Rollback never requires vendor support (contrast: competitor).
```

## W7 · Content editorial workflow
```
idea|roadmap item → brief(rules-aware) → draft (human|AI-under-rules)
  → claims/lint pass (banned claims, locked spans, stuffing, reading level)
  → review chain per config (editor → PM → legal? → client?) with section-level accepts
  → approved → scheduled → published via CMS connector (as change batch of type=content)
  → verified live → monitoring (rank/decay) → revision history forever; restore any version
```

## W8 · Monitoring & alerting
```
signals: crawl diffs, rank moves, GSC/GA anomalies, CWV, verification regressions,
         connector health, quota thresholds, security findings
  → rules engine (thresholds, severities, planned-change suppression windows)
  → route (in-app, email, Slack, Teams, webhook) per user/org prefs
  → alert object links to evidence + suggested next action; ack/assign/resolve states
```

## W9 · Approval routing & notifications
```
approval request → resolve approvers (matrix, scope, tier) → notify (deep link)
  → approve/reject/comment (portal-capable for Client role)
  → expiry/escalation (configurable) → outcome recorded (who/when/diff-hash)
```

## W10 · Report generation & delivery
```
schedule|manual → collect(project data, deltas, outcomes, screenshots, decisions)
  → narrative composer (operator) with evidence citation validation (17-reporting-system.md)
  → role-view rendering (exec/client/SEO/dev/content) → review (optional) → deliver
    (portal, email, Slack, PDF/presentation) → archived in project history
Missing data ⇒ explicit "connect X to unlock" blocks (never silent empty).
```

## W11 · Integration lifecycle
```
connect (OAuth/keys/plugin/share-link) → permission preview → scoped credential vault
  → health monitor (freshness, quota, errors → alerts) → rotate/repair flows
  → revoke: ≤60 s propagation, dependent features degrade gracefully with guidance
```

## W12 · Org governance workflows
- Policy/rule change: draft → dry-run report → (approval for org rules) → activate → audit.
- Kill switch: engage → all AI writes + deploy queues halted ≤30 s → banner org-wide → resume gated.
- User lifecycle: invite → accept → grants; deactivate → sessions revoked, seat freed, attribution retained.
- Data export/deletion: request → scoped bundle | deletion with legal-hold checks → audit.

## W13 · Quota & metering
```
action request → cost preview (where material) → reserve → execute → ledger entry
  → failure ⇒ auto-refund reservation → thresholds/budgets → alerts | soft-stop
Ledger is user-visible (every debit explainable) — anti-pattern observed at competitor: hidden debits.
```

## W14 · Session lifecycle admin
```
replace: freeze old → rehydrate new from Memory Store → continuity probes → swap → archive old
fork (P1): copy memory refs at snapshot → divergent experiment session (labeled)
archive: project paused → session archived; resume re-provisions on demand
All lifecycle ops: permission session.lifecycle + audit events.
```

## Cross-cutting rules
1. No AI path may skip W5 validation/approval gates (server-enforced).
2. Every workflow emits telemetry: duration, outcome, error class (13-qa doc ties SLOs).
3. Every user-facing failure state carries: cause, retry affordance, correlation ID, support path.
4. Timestamps + actor on every transition; timezone-aware scheduling everywhere.
