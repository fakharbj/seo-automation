# 22 · Empty, Loading, Error & Edge-Case States

Release gate G-STATE: every screen/component ships all applicable states below, reviewed in design QA. Grounded in observed competitor failures (dead buttons, endless skeletons, "No data available", blocked headers, "Hi, ." greetings).

## 1. State taxonomy (12 states, standard behaviors)

| State | Standard | Example spec |
|---|---|---|
| **First-run empty** | Teach + act: what this is, 3-step path to value, primary CTA; may include sample/demo data toggle | Keywords module: "Track your first keywords — import from GSC (1 click), paste a list, or let the operator propose a starter set." |
| **Post-filter empty** | Distinguish from first-run: "No results for these filters" + clear-filters chip + nearest-match hint | Never render the first-run teach-state when data exists |
| **Unlockable empty** (missing integration/quota) | Name the unlock, its cost, its value; deep-link to connect | Report section: "Connect GA4 to unlock conversion attribution — read-only, 2 minutes" |
| **Loading (fast <1 s)** | Inline shimmer, no layout shift | KPI strip placeholders sized to content |
| **Loading (slow/job)** | Progress + stage + ETA + cause + cancel where safe; skeleton max 10 s before upgrade to progress narrative | Crawl: "Fetching 1,240/50,000 · rendering samples · ~18 min" |
| **Partial data** | Render what exists + explicit coverage note + retry affordance for the gap | "Showing 9/11 data sources · GSC unavailable (retry)" |
| **Stale data** | Freshness label + refresh affordance (with cost if metered) + operator awareness | Banner grammar: `as of Jul 14 · next crawl Jul 21 · [Re-crawl now · 100 URLs]` |
| **Error (recoverable)** | Plain-language cause + retry + correlation ID + support path; never raw exception text | "We couldn't reach your site (timed out). Retry · Check connector · ID 8F2A" |
| **Error (blocked/permission)** | 403 state: who can grant, request-access action; no data leakage in message | "You need Approver (T3) for this. Request from J. Doe." |
| **Degraded (provider outage)** | System banner + per-feature fallback behavior + queued-work note | "AI provider degraded: analysis queued; data views unaffected" |
| **Gap-in-series** | Charts mark not-collected ranges explicitly; tooltips say "not checked" ≠ "no ranking" | Rank chart hatched region: "tracking paused Mar 3–Apr 1" |
| **Success/confirmation** | What changed + count + next action + undo where true | "Batch deployed to 89 URLs · all verified ✓ · View timeline / Roll back" |

## 2. Component-level requirements

- **Buttons/controls:** respond <100 ms (pressed state); async actions show inline spinner + disable double-submit; failures return the control to actionable state with error context. Dead controls are release blockers (E2E asserts every rendered control has a handler/route).
- **Forms:** inline validation on blur; server errors mapped to fields; unsaved-changes guard; drafts autosaved where content-bearing.
- **Tables:** empty/filter-empty/error rows patterns; per-column filter no-match hints; bulk-action partial failures itemized ("87 succeeded · 2 failed — view").
- **Charts:** no interpolation across gaps; zero ≠ missing; annotation markers keyboard-accessible.
- **Modals/drawers:** never stack >1 modal; drawers for detail, modals only for confirm/commit; ESC-safe with dirty-state guard.
- **Tours/tooltips:** never block functional controls; dismiss-all persists; resumable from help menu.
- **Variables in copy:** every interpolation has a fallback ("Hi there" not "Hi , ."); copy lint in CI for empty-variable patterns.

## 3. Cross-cutting edge cases (must be specced per feature)

1. **Quota exhausted mid-job** → job pauses safely, partial results kept, clear resume path + cost; never silent truncation.
2. **Connector revoked mid-flight** → dependent jobs halt gracefully; affected views show unlockable-empty; operator informed (stops citing that source).
3. **Two users edit the same object** → optimistic-lock conflict UI (diff of both edits; merge or take-mine/theirs).
4. **Approval granted after batch content changed** → approval invalidated automatically (diff-hash mismatch) with re-request flow.
5. **Rollback target already changed again** → dependency warning with option to restore-through or cancel.
6. **Project archived while jobs queued** → jobs cancelled with ledger refunds; restore re-enables.
7. **Very large sites** (≥1M URLs) → sampling notices, budget prompts, virtualized everything.
8. **Zero-keyword / zero-traffic new site** → onboarding variants avoid nonsense deltas ("baseline being established" instead of ↓100%).
9. **Timezones/DST** → schedules display org + user timezone; DST shifts logged.
10. **Multi-currency/locale numbers** in value estimates → org locale; explicit currency labels.
11. **Deleted upstream objects** (keyword removed but referenced in report) → tombstone chips ("keyword removed Apr 2") not broken links.
12. **AI refusal** (policy) → structured refusal card: rule id, owner role, path to appeal/change; logged.
13. **AI uncertainty** → "insufficient data" answers with what's missing + how to get it; never fabricated precision.
14. **Session rehydration in progress** → operator surface shows "restoring context (~40 s)" and answers with reduced-context disclaimer until probes pass.
15. **Offline/poor connectivity** → retry queues for comments/approvals; read-only cached views where safe.

## 4. State QA checklist (per screen, in Definition of Done)
`[ ] first-run · [ ] filter-empty · [ ] unlockable · [ ] loading-fast · [ ] loading-job · [ ] partial · [ ] stale · [ ] error-recoverable · [ ] error-permission · [ ] degraded · [ ] gaps · [ ] success/undo · [ ] a11y pass on all states · [ ] copy fallbacks`
