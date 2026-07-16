# 25 · Risks, Assumptions, Dependencies & Open Decisions

Draft §22 risks retained (marked ↻) with controls; new items ⟡ from competitive/technical analysis.

## 1. Risks & controls

| # | Risk | Likelihood/Impact | Controls |
|---|---|---|---|
| R1 ↻ | Permanent session becomes stale | M/H | per-interaction state injection; facts in DB not chat; timestamps; stale-data action blocks; fresh-crawl requirement for high-risk actions |
| R2 ↻ | Session context becomes noisy | M/M | summary ladder; compaction; retrieval over hoarding; cheap safe session replacement (drilled) |
| R3 ↻ | Incorrect automated changes | M/H | risk tiers; approvals; validation pipeline; staging/canary; verification; revision history; auto-rollback policies; guard metrics before Level-3/4 expansion |
| R4 ↻ | Cross-project/tenant leakage | L/Critical | scoped tools/credentials; RLS + app guards; per-request identity; isolation probes in CI; audit + alerts |
| R5 ↻ | AI-generated inaccurate content | M/H | source grounding; claims checker; brand/legal locks; human review defaults; restricted-topic routing; section-level approval |
| R6 ↻ | Search-policy violations | L/H | platform guardrails (no schemes/hidden/fake); policy engine hard blocks; refusal UX; tactic audits |
| R7 ⟡ | Garbage crawl data poisons AI outputs (competitor evidence: challenge pages as top content) | M/H | data-quality pipeline, quarantine, confidence gating of AI inputs, render verification |
| R8 ⟡ | AI provider dependency (pricing, quotas, outages, model drift) | M/H | OperatorRuntime abstraction; second adapter; queued degradation; eval gates on model changes; per-org budgets |
| R9 ⟡ | Google API instability (GSC/GA/GBP quotas, deprecations) | M/M | connector health monitoring; version chasing budget; cached backfills; degradation ladders |
| R10 ⟡ | SERP capture blocking/anti-bot escalation | M/M | provider redundancy (build+buy), capture SLA monitoring, retention of successful captures, cost previews |
| R11 ⟡ | CMS ecosystem variance breaks deploys (themes/plugins/caches) | H/M | fixture farm matrix; capability maps; conflict detection; verification; partial-failure itemization |
| R12 ⟡ | Enterprise sales blocked on compliance maturity | M/H | SOC2 program early (Ph6 E3); security whitepaper; audit-log/SSO prioritized; design-partner security reviews pre-GA |
| R13 ⟡ | Scope sprawl (matching competitor breadth too early) | H/M | MVP boundaries doc; explicit non-goals; roadmap gates; "depth before breadth" review each phase |
| R14 ⟡ | AI cost per project exceeds price point | M/H | token budgets per workflow; task-class model routing (small models for mechanical steps); caching; unit-economics dashboards from Phase 2 |
| R15 ⟡ | Prompt injection via crawled content/reviews | M/H | tool-layer data tagging; injection red-team suite; server-side gate enforcement; no secrets in session context |
| R16 ⟡ | Trust incident (one bad public deploy) outweighs 100 wins | L/H | verification+auto-rollback defaults; incident comms runbook; outcome ledger honesty; insurance-grade audit trail |

## 2. Assumptions (validate continuously)
A1: Claude-class models can sustain operator-quality reasoning with our tool scaffolding (eval suite validates per release).
A2: Customers will grant CMS write access when scoping/verification/rollback are visible (design partners confirm; fallback = ticket handoff mode).
A3: SERP screenshot capture at needed scale is legally/technically sustainable via vendors + own fleet (dual-sourcing).
A4: 16-month GSC backfill + daily ranks provide enough signal for outcome attribution windows (28d default).
A5: Agencies value governance/portal enough to switch (design-partner cohort tests willingness).
A6: One unified project model can cover enterprise multi-domain structures via workspaces + project groups (validate with 2 enterprise design partners).
A7: Provider terms permit persistent operational use with zero-retention options (legal review per provider).

## 3. External dependencies
Anthropic API (primary AI) · Google APIs: GSC, GA4 Data, GBP, PSI/CrUX · keyword/SERP data vendor(s) (e.g., DataForSEO-class) + screenshot capability (build/buy) · backlink data vendor (post-MVP) · WordPress ecosystem (plugin review, app passwords) · Slack/Teams/Jira APIs · cloud infra (multi-AZ, EU region for residency) · payments (billing phase).

## 4. Open decisions (owner: product; target: before Phase-1 build)

| ID | Decision | Options / lean |
|---|---|---|
| D-01 | Product name/brand | placeholder "ORBIT"; naming sprint pre-GA |
| D-02 | Rank/keyword/SERP data vendor(s) | DataForSEO-class vs multi-vendor blend; lean: primary + fallback, provenance-labeled |
| D-03 | SERP screenshots: build fleet vs vendor | lean: vendor for MVP, build for scale/cost control later |
| D-04 | Analytics store | ClickHouse vs BigQuery-per-tenant vs TimescaleDB; lean: ClickHouse cluster, object-storage tiering |
| D-05 | Session compute topology | always-warm per active project vs on-demand rehydrate; lean: on-demand + warm cache for active projects |
| D-06 | Second AI provider for portability proof | OpenAI vs Gemini vs open-weights; decide at Track-A A9 gate |
| D-07 | Content editor build vs embed (TipTap/ProseMirror base) | lean: ProseMirror-based custom with locked-span support |
| D-08 | White-label depth (domain-level vs theme-level) | decide with agency design partners at E2 |
| D-09 | Pricing metric mix (projects vs usage vs seats) | model during Phase 5 with metering data |
| D-10 | EU residency timing | demand-driven at E3; architecture keeps region abstraction from Phase 0 |
| D-11 | Bing/other engines in rank tracking | post-GA demand check |
| D-12 | Disavow-file support (analysis-only vs generation) | lean: analysis-only, human executes in GSC |
| D-13 | In-product AI usage of customer data for cross-tenant learning | opt-in only, anonymized; legal review before A8 |
| D-14 | Mobile app | not before GA+2 quarters; responsive web must satisfy approve-on-the-go |

## 5. Kill criteria (honesty checkpoints)
- If continuity probes can't hold ≥95% by end of Phase 1 hardening → pause and redesign memory/rehydration before building further AI surface.
- If verified-deploy rate <95% on WordPress fixture matrix by Phase-4 exit → hold GA; expand fixture coverage.
- If design partners won't grant write access despite scoping/verification (A2 fails) → pivot MVP value prop to "evidence + ticket handoff" mode and re-time deploy engine.
