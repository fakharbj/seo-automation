# 16 · Recommendation-System Design

The recommendation is the platform's atomic unit of value: evidence-based, scored, explainable, linked, lifecycle-managed, and learning-driven. Draft §13 structured-output example retained as the schema seed.

## 1. Recommendation record (canonical schema)

```jsonc
{
  "id": "rec_8f2…",
  "project_id": "proj_94825",
  "session_id": "session_acme_com",           // originator (AI) or user id
  "origin": "audit|monitor|research|strategy|user|learning",
  "type": "canonical_conflict",                // taxonomy key
  "title": "Fix canonical logic on category template",
  "severity": "high",                          // issue-side
  "scores": {
    "impact": 78,          // predicted benefit (traffic/revenue-weighted where GA connected)
    "confidence": 0.96,    // evidence strength + model certainty
    "effort": "M",         // T-shirt (auto-estimated, editable)
    "risk": "medium"       // blast radius + reversibility class
  },
  "priority": 91,          // computed rank (see §3), org-tunable weights
  "affected": { "urls": 1284, "url_set_ref": "set_...", "keywords": ["…"], "locations": [] },
  "evidence_ids": ["crawl_723#rows", "gsc_211#slice", "serp_snap_9912", "cwv_88"],
  "root_cause": "Incorrect canonical logic in category template",
  "recommended_action": "Update category template to output self-referencing canonicals",
  "automation": { "eligible": false, "level_required": 2, "risk_tier": "T3" },
  "requires_approval": true,
  "validation_plan": ["staging deploy", "crawl affected templates", "verify canonicals",
                       "confirm indexability", "monitor GSC 14d"],
  "links": { "tasks": [], "batch": null, "brief": null, "ticket": null,
              "competitors": ["…"], "decisions": [] },
  "lifecycle": "proposed",   // proposed→triaged→accepted|rejected|deferred→in_progress→done→verified→outcome_recorded
  "rejection": { "reason": null, "note": null },
  "outcome": { "window_days": 28, "expected": "recover ~15% category clicks",
                "actual": null, "verdict": null },  // improved|neutral|regressed
  "rule_context": ["org.brand.v3", "proj.rules.v7"],
  "created_at": "…", "updated_at": "…"
}
```
Natural-language explanations are *generated from* this record (draft principle retained). Every score exposes its inputs on hover/expand ("why 78?" → factor breakdown).

## 2. Sources → recommendation types
Audit rules (technical taxonomy) · monitor anomalies (rank drop, CTR drop, decay, CWV regression, link loss) · research artifacts (gaps, striking distance, cannibalization, internal-link opportunities) · AI-visibility gaps (missing citations/mentions) · local (GBP completeness, review SLA, grid weak zones) · strategy reviews (roadmap deltas) · learning engine (repeat-pattern suggestions) · user-created (manual recs join the same lifecycle).

## 3. Prioritization model
`priority = f(impact, confidence, effort⁻¹, risk_fit, business_weight)`
- Impact estimates value-weighted when GA4 connected (conversions/revenue per affected page set); else traffic-proxy (GSC clicks × position-CTR curves); always labeled with method.
- `business_weight`: org/project weights (e.g., money-page multiplier, market priority) — editable, versioned.
- Risk_fit: penalize actions above current automation level (they queue for approval anyway).
- Deduplication by fingerprint (type+target+basis) — repeat findings update, never duplicate (competitor re-flags weekly).
- Explainability requirement: every priority factor visible; sort stable and reproducible.

## 4. Lifecycle & handoffs
proposed → triaged (auto-grouping by root cause; bulk triage UI) → accepted (→ task | change batch | brief | ticket — typed handoff carries evidence + validation plan) | rejected (reason enum + note → **learning memory**) | deferred (snooze until date/event) → in_progress → done → verified (post-deploy verification or manual confirm) → outcome_recorded (after window: metrics delta + verdict).
SLA hooks: stale-proposed alerts; approval-expiry escalation ([08 W9]).

## 5. Learning loop
Inputs: accept/reject + reasons, outcome verdicts, rollback events, false-positive reports, thumbs feedback, edit-distance between suggested and shipped copy.
Effects: per-project scoring priors (e.g., this org rejects title-case changes → suppress), suppression lists, threshold tuning, template-level pattern memory ("this theme repeatedly generates duplicate H1s"), portfolio patterns (opt-in, anonymized) feeding default priors.
Guardrails: learning adjusts *ranking and generation defaults*, never bypasses approvals; all adjustments inspectable ("why is this ranked lower for us?" shows prior).

## 6. UX surfaces
Project recommendation inbox (filters: type/severity/status/assignee/impact; bulk ops; root-cause grouping toggle) · rec detail (evidence panel with previews incl. SERP screenshots, factor breakdown, validation plan, history, comments) · Command Center top-3 · portfolio rollups (criticals by org) · digest notifications. Empty/loading/error states per [22]; feedback affordance (👍/👎 + reason) on every rec.

## 7. Quality metrics
Acceptance rate; time-to-triage; verified-fix rate; outcome-positive rate; false-positive rate (<2% target); rec→deploy lead time; learning-effect audit (quarterly review that suppressions/priors remain correct).
