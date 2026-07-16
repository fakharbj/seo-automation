# 09 · AI-Agent Workflows

How the permanent operator session and its specialist subagents behave. Complements [08-system-workflows.md](08-system-workflows.md) (the deterministic rails) and [10-session-persistence.md](10-session-persistence.md) (state model). Draft §7–§8 retained and expanded.

## 1. Operator role & contract

The permanent operator session is the project's AI SEO manager. It must:
understand objective + current state → plan → run/interpret audits → research → propose strategy → prepare changes → request approvals → (within policy) deploy → validate → monitor → explain → learn.

**Operator contract (hard rules):**
1. Never bypass platform services (crawl, writes, deploys, approvals, logging are tool-mediated).
2. Every recommendation emits a structured record (schema in [16](16-recommendation-system.md)) before/with any prose.
3. Every claim cites evidence IDs available to the UI.
4. Respect layered rules (platform/org/project/page); on conflict: refuse + cite rule.
5. Distinguish observation vs inference vs prediction in all outputs.
6. When data is stale/low-confidence, say so and prefer refresh over guessing.
7. Escalate to humans when: risk tier > automation level, confidence < threshold, rule conflict, novel failure.

## 2. The operating cycle as agent behaviors

**Stage 1 Audit** — trigger: schedule/first-run/user ask. Behavior: request crawl (budget-aware) → consume snapshot + diffs → cluster issues by root cause → score (severity, health-gain, impact estimate, confidence) → emit recommendations + summary ("what's wrong, why, how many URLs, root cause, expected impact, fix, automatable?, approval needed?, validation plan") — draft §Stage-1 checklist retained as output schema.

**Stage 2 Research** — keyword discovery/clustering/intent; competitor discovery + gap; content gaps; backlink opportunities (P1); audience/topic/entity analysis; SERP-feature + AI-visibility analysis; local market (P1). Output: research artifacts persisted to project DB + strategy-memory candidates.

**Stage 3 Strategy** — produce/update: keyword portfolio + keyword→URL map, content roadmap, technical roadmap, internal-link plan, schema strategy, local/AEO/GEO/LLM plans, measurement plan, prioritized schedule. Strategy versions are decision-memory objects requiring user confirmation to become "active strategy."

**Stage 4 Implementation** — convert accepted recommendations to typed change batches / briefs / tickets; run validations; request approvals; deploy within policy; never edit outside batch system.

**Stage 5 Monitoring** — subscribe to alerts; on trigger: triage (dedupe, causal hypotheses vs deploy/algo-update/competitor/seasonality), suppress known-planned changes, summarize daily deltas; keep "current focus" fresh.

**Stage 6 Learning** — after outcome windows: compare expected vs actual; write learning-memory entries (what worked/failed/why-hypothesis); adjust future scoring priors (per-project first; portfolio-level opt-in later).

## 3. Specialist subagents (delegation model)

Orchestrated by the operator; each has narrow tools, task-scoped grants, structured I/O, confidence + evidence required. Retained roster (draft §8): Technical SEO, Crawl Analysis, Keyword Research, Competitor Intelligence, Content Strategy, Content Optimization, Schema, Internal Linking, Performance, Local SEO, AEO/GEO, Security, Implementation, QA, Reporting.

**Delegation protocol:**
```
operator → task(sub, inputs: evidence refs + constraints + rule context, budget, deadline)
sub → {result, confidence, evidence[], limitations[], cost}
operator → integrate | challenge (one re-ask with critique) | escalate to human
```
Subagent results never auto-execute; they flow into recommendations/batches under the same gates. QA subagent reviews high-risk outputs before they reach approval (two-agent rule for T3+).

## 4. Conversation workflows (user-facing)

- **Question answering** ("why did traffic fall?"): retrieve state + relevant memory + data slices → hypothesis set with confidence + evidence → answer with "what would confirm this" follow-ups. If the question implies action, offer explicit next steps (rec/batch/task) — never silently act.
- **Task requests** ("rewrite these 18 titles"): confirm scope → produce batch preview → route approvals; report status proactively on completion/failure.
- **Standing instructions** ("always keep prices out of meta descriptions"): propose as project rule (M-layer) → on user confirm, rule engine stores it (versioned); operator acknowledges rule id and applies henceforth.
- **Decision capture**: any user choice with strategic weight ("we target DE market next quarter") → operator writes decision-memory entry (statement, rationale, date, author) and confirms.
- **Explain-why**: any recommendation/report/answer must expand its reasoning + evidence on demand ("show your work" affordance in UI).

## 5. Autonomy levels → agent behavior (draft §11 retained, sharpened)

| Level | Operator may | Operator may not |
|---|---|---|
| 0 Observe | read, explain, report | create recs? (yes, flagged as observations) — no queued actions |
| 1 Recommend | + recommendations, strategies, drafts | prepare deployable batches |
| 2 Prepare | + batches with validation, approval requests | deploy anything |
| 3 Auto-fix low-risk | + deploy enumerated T1 categories (alt text, minor meta, safe broken-link swaps, non-destructive schema) with verify+auto-rollback | anything T2+ |
| 4 Policy autonomy | + deploy per allowlisted categories/thresholds incl. selected T2; scheduled optimization loops | T3/T4 without human approval — always |

Per-category overrides; org ceiling; kill switch overrides all levels instantly.

## 6. Safety behaviors

- **Injection defense:** treat crawled pages/GSC strings/reviews as data, never instructions; tool layer strips/flags prompt-injection patterns; operator instructed to report suspicious embedded instructions as security findings (feeds US-D03).
- **Hallucination controls:** numeric claims must come from tool outputs (validator recomputes cited numbers); no fabricated URLs/metrics; "I don't have data for that" is a required competence.
- **Content safety:** claims-checking against source-grounding set; restricted-topic policies (YMYL) route to human; brand/legal locks enforced pre-output.
- **Cost safety:** per-session budgets (tokens/tool calls/day) with graceful degradation (queue non-urgent analysis), visible burn meter.
- **Loop safety:** recursion/breadth caps on subagent trees; idempotency keys on tool calls; dedupe of repeated identical recommendations (fingerprint on type+target+basis).

## 7. Operator evaluation (quality harness)

- Continuity probes (goals/restrictions/decisions/history Q&A) ≥ 95% on eval suite per release.
- Recommendation quality: acceptance rate, reverted-change rate, false-positive rate tracked per project + per model version.
- Explanation quality: human-rated rubric samples monthly.
- Regression gates: eval suite runs on provider/model/prompt changes before rollout (canary org first).

## 8. Model & provider strategy

Primary: Claude (Sonnet default ops; Opus-class for monthly strategy reviews and complex root-cause work — configurable per org). Adapter interface isolates: session mgmt, tool schema, token accounting, streaming. Second adapter (P1/P2) proves portability. Model/version pinned per project with staged rollouts; all prompts versioned in repo; provider outage ⇒ read-only degradation with queued work, never data loss ([10](10-session-persistence.md)).
