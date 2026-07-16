# 18 · Main UX Strategy

The UX thesis: **an accountable operator you can trust in ten seconds.** Users must always know: what changed, why, what the AI wants to do next, and how to stop or approve it. The competitor's UX collapses under module sprawl, upsell noise, and unaccountable AI; ours is organized around the project, the operator, and the approval loop.

## 1. Experience principles

1. **Project-first, operator-forward.** One project context; the operator (chat + suggested actions) is a persistent surface, not a bolted-on drawer bound per-chat (competitor's "Select project" chat model).
2. **Evidence at arm's reach.** Every number/claim/rec expands to its evidence (rows, screenshots, sources, freshness) in ≤ 1 interaction. "Show your work" is a universal affordance.
3. **Approval loop as the spine.** Preview → diff → approve → verify → outcome is one continuous, legible visual language (same diff components everywhere: meta, content, schema, links, GBP).
4. **Progressive depth.** Skimmable summaries → tables → row detail → raw evidence. Executives stop at layer 1; analysts live at layer 3–4. No dead-end summaries.
5. **State honesty.** Freshness labels, gap-honest charts, explicit loading/empty/error/partial states ([22](22-ui-states.md)); no silent staleness, no fake precision, estimates labeled.
6. **Calm, safe automation.** Automation level always visible; kill switch reachable; destructive/irreversible actions get friction proportional to risk; undo everywhere it's true (and only where true).
7. **Density with control.** Enterprise tables: per-column filters, saved views, manage-columns, bulk ops, keyboard navigation — power without clutter (adopted from competitor's better tables).
8. **No growth-hack pollution.** Zero upsell interstitials inside workflows; quota/cost surfaces are informative, not promotional (anti-pattern: competitor's banner/toast/badge noise).
9. **Consistency is a feature.** One design system, one interaction grammar (same filter bar, same diff, same approval card everywhere); no coexisting UI generations.
10. **Accessible + international** by default (WCAG 2.2 AA; externalized strings; RTL-safe).

## 2. Signature UX patterns (the product's identity)

- **Command Center**: state banner (freshness, automation level, session health) → "Top 3 now" (operator-picked, evidence-chipped) → activity stream (changes/alerts/approvals) → chat with pinned context. The daily 10-minute surface.
- **Diff Card**: universal before/after component (text/meta/schema/link/content variants) with char counts, lint flags, evidence chips, comment thread, approve/reject inline. Used in batches, content review, GBP replies, portal.
- **Evidence Chip/Panel**: source icon + freshness; opens side panel (crawl rows, GSC slices, SERP screenshot viewer with position highlight, validator output).
- **Approval Queue**: cross-object inbox (batches, content, replies, rules) filterable by tier/project; 2-click approve from notification deep link; portal variant for clients.
- **Timeline with annotations**: every performance chart carries deploy/content/algo markers; hover = what shipped; click = the batch.
- **SERP Screenshot Viewer**: date slider, side-by-side compare, our-result highlight, attach-to-report action.
- **Freshness/State Banner** grammar: `as of {t} · next update {t} · [refresh (cost)]`.
- **Plan-of-action cards** from the operator: goal, steps, risk tier, expected impact, [approve] [edit] [decline+reason] — declines feed learning.

## 3. Information density modes
Comfortable (default) / Compact (analyst) toggle per user; tables remember view state per user+project (saved views shareable to team).

## 4. Trust micro-copy standards
- AI outputs labeled ("Proposed by operator · based on crawl #723 + GSC");
- Confidence shown as words+number ("High · 0.92");
- Correlation language enforced ("correlates with", never "caused" without test);
- Refusals explain the governing rule and the path to change it (rule id + owner role).

## 5. Notification & interruption budget
Severity-routed; digests by default for non-critical; critical = immediate multi-channel; per-user quiet hours; every notification deep-links to an actionable object; no marketing inside product notifications.

## 6. Onboarding UX
Guided wizard (≤10 min) with skip/resume; capability preview per integration ("connecting GSC unlocks: …"); first-value brief moment (24 h) designed as the activation aha; empty states double as tutorials (every module's empty state shows a 3-step "how this becomes useful"); sandbox project for safe exploration.

## 7. Design system & quality gates
Token-based system (light/dark), 4/8px spacing grid, chart library with gap-honest defaults and annotation support; Figma library mirrors code components 1:1; UX review + a11y audit + state-completeness check ([22]) are release gates (G-STATE); usability test cadence: 5 users/persona-critical flow per quarter; UX health metrics: task success, time-to-approve, time-to-triage, rage-click rate, abandoned-wizard rate.

## 8. Anti-patterns register (enforced in review)
Dead buttons; skeletons >10 s without progress/cause; tooltip overlays that block controls; empty "No data available"; modal-on-modal; hidden costs; irreversible actions without typed confirmation; charts interpolating across data gaps; jargon without glossary link; approval actions >2 clicks from notification. (Each observed in competitor; each has a linted or review-checklist guard here.)
