# 10 · Claude Session Persistence Strategy

**Requirement (verbatim intent):** each SEO project has a dedicated Claude session, but the project must remain portable and must never depend on one Claude account. All important session data lives in **our database** and survives: account expiry/deletion, provider account changes, credential rotation, provider replacement, project moves between accounts, and future multi-provider support.

## 1. Principle: the session is a *projection*, not the source of truth

```
SOURCE OF TRUTH (our platform DB + object storage)
  Project Memory Store + Transcript Store + Artifact Store + Structured Project DB
        │  (rehydration bundle)
        ▼
LIVE OPERATOR SESSION (Claude Code session today; any provider tomorrow)
  — disposable, recreatable, provider-scoped
```
Anything the AI knows that matters must exist in the source of truth within seconds of being produced. The provider session is cache + compute, never storage.

## 2. What we persist (complete inventory)

| Store | Contents | Notes |
|---|---|---|
| **Transcript Store** | every user/operator message, tool call + result refs, per-turn metadata (model, tokens, latency) | append-only; large tool outputs stored once in Artifact Store, referenced |
| **Summary ladder** | rolling summaries: per-conversation → weekly → project epoch | regenerated deterministically from transcripts; used for rehydration |
| **Memory Store** (typed, versioned, editable) | **Business** (products/services/audience/markets/value props/conversion goals) · **Strategy** (keyword groups, clusters, competitor priorities, positioning, linking strategy, active strategy version) · **Decision** (accepted/rejected recs + reasons, approved exceptions, preferred patterns) · **Operational** (active tasks, pending approvals, recent/failed deployments, rollbacks, integration quirks) · **Learning** (what improved/failed, formats that work, problem templates, feedback on rec quality) | draft §14 taxonomy retained; each entry: id, type, statement, rationale, evidence refs, author (human/AI), created/updated, version chain, status (active/superseded) |
| **Structured Project DB** | crawls, issues, keywords, rankings, SERP screenshots, competitors, content, backlinks, integration data, recommendations, batches, approvals, deployments, revisions, reports, alerts, activity | the operational data the operator reasons over |
| **Project Workspace files** | CLAUDE.md-equivalent instruction layers, project.yaml, current-state.json, analysis artifacts | generated from DB; never hand-maintained only in provider |
| **Session Registry** | provider, account ref, external session id, model/version, status, health, created/rotated timestamps, rehydration checkpoints | maps project ↔ live session(s) |

Retention: transcripts/memories/decisions = life of project (export/delete per governance); artifacts per plan retention; SERP screenshots ≥ 13 months default (configurable).

## 3. Write path (capture)

1. Every operator turn → transcript row (sync) + async summarizer updates conversation summary.
2. Structured outputs (recommendations, strategies, tasks) are written by the operator *as tool calls* → land directly in Project DB (not parsed from prose).
3. Memory candidates: operator proposes typed memory writes (tool call `memory.write`); high-impact types (decision, strategy) require user confirm in-flow or during review; all versioned.
4. Tool outputs (crawl summaries, audit results, monitoring events, deployment records) always in Project DB by construction — the session only ever *references* them.
5. Nightly integrity job: verify transcript↔summary↔memory consistency; flag drift.

## 4. Instruction layers (CLAUDE.md model, draft §6 retained)

Layer files generated from DB and injected at session create/resume:
`platform-guardrails.md` (immutable) → `org-rules.md` → `project-instructions.md` (domain, CMS, market, language, business summary, goals, audience, permanent SEO rules, approved integrations, terminology) → `current-state.json` (fresh per interaction).
Enforcement note (retained): instructions guide the model; the backend policy engine *enforces*.

## 5. Rehydration (resume, recovery, replacement, migration)

**Rehydration bundle builder** assembles, within token budget:
1. instruction layers; 2. project epoch summary; 3. last-N conversation summaries + last-M raw turns; 4. active strategy + top decisions (by recency/weight); 5. operational memory (open work, pending approvals); 6. current-state snapshot; 7. index of retrievable memories (the operator can `memory.search` for the rest on demand).

**Flows:**
- **Resume (healthy):** inject current-state only (fast path).
- **Recovery (session lost/corrupt):** create new provider session → full bundle → continuity probes (automated Q&A checks: goals? restrictions? last 3 decisions? open work?) must pass ≥95% → swap registry pointer → archive old session record. Target ≤ 60 s.
- **Credential rotation / account change:** re-register adapter credentials; session continuity unaffected (registry re-points).
- **Provider replacement / project move:** same recovery flow against new adapter/account; provider-specific ids never referenced outside Session Registry.
- **Fork (P1):** snapshot bundle → labeled experimental session; merges are manual (decision-memory entries).

**Drills:** quarterly automated "provider-loss drill" per environment: delete live session, rehydrate, run probes, alert on failure (release-blocking metric; see 01 §8).

## 6. Context hygiene (draft risk "noisy/stale session" retained)

- State injected per-interaction, never trusted from chat history beyond freshness window.
- Compaction: conversations summarized + archived on thresholds; operator retrieves detail via search tools instead of hoarding context.
- Structured summaries curated (weekly job + human-editable pins).
- Session replacement is cheap and safe by design (see drills), so "reset when noisy" is an operational norm, not an incident.

## 7. Multi-provider abstraction

`OperatorRuntime` interface: `createSession(bundle)`, `resume(sessionRef, stateInjection)`, `send(turn, tools)`, `toolResult(...)`, `summarize(range)`, `close(ref)`; capability flags (context size, tool-call style, streaming). Claude adapter first; contract tests define semantics; second adapter (P1/P2) must pass identical continuity-probe suites. Model/prompt versions pinned per project; upgrades staged (canary projects → fleet) with eval gates ([09](09-ai-agent-workflows.md) §7).

## 8. Security & tenancy of session data

Memory/transcripts encrypted at rest; project-scoped access (session.viewMemory/editMemory permissions); AI provider sees only what the bundle injects (no cross-project bundles by construction); provider data-retention: use no-training/zero-retention API options where available; DPA + subprocessor listing ([12](12-security-governance.md)); full export (US-R04) gives customers their knowledge bundle (JSON+MD).

## 9. Failure modes & responses

| Failure | Response |
|---|---|
| Provider outage | queue non-urgent work; read-only operator answers from DB via fallback small-model or static views; banner; no data loss |
| Context overflow | auto-compaction; bundle rebuild; log |
| Contradictory memory | integrity job flags; operator raises "memory conflict" task for human resolution |
| Rogue/degraded outputs | eval canaries; per-project model pinning; kill switch; session replace |
| Account expiry/deletion | registry alarm → recovery flow on new credentials; zero knowledge loss (source of truth local) |
