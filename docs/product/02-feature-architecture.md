# 02 · Complete Feature Architecture

Canonical decomposition of the platform into domains → capabilities → features. Each feature lists its analysis levels (per the requirement: domain/project/folder/page/URL/link/keyword/query/competitor/location/device/user/team/org) where relevant. MVP column references [23-mvp-scope](23-mvp-scope.md).

Legend: ● MVP · ◐ Fast-follow (GA+1/2) · ○ Enterprise/Autonomy phases

## A. Identity, Tenancy & Governance
| Feature | Notes | Phase |
|---|---|---|
| Organizations, Workspaces, Teams, Clients | Hierarchy + client entity for agency use | ● (org+workspace+project), teams ◐ |
| Users, invitations, seats | Seat metering, deactivation, last-login | ● |
| RBAC (system roles + custom roles) | Project-scoped grants; risk-tier approval rights | ● system roles; custom roles ○ |
| SSO (SAML/OIDC), MFA, SCIM | MFA ●; SSO/SCIM ○ | mixed |
| Audit log (immutable, exportable) | Every privileged/system action | ● core events; export ◐ |
| API keys (scoped, hashed, rotating) + Enterprise API | Never plaintext at rest/UI | ◐; full API ○ |
| Usage metering, quotas, budgets, cost preview | Fair rules: refund failed jobs, free quota on delete | ● metering; budgets ◐ |
| Billing readiness (plans, entitlements) | Stripe-compatible model; not charged in MVP | ● schema only |

## B. Project & Portfolio
| Feature | Notes | Phase |
|---|---|---|
| Unified Project (domain/subdomain/brand) | Single entity; all modules attach | ● |
| Project creation wizard | Domain validation, market/language, CMS detect, integration checklist, policy defaults, initial crawl | ● |
| Portfolio dashboard | Health, traffic/rank deltas, open criticals, pending approvals, session health; saved views; filters; grouping by brand/market/client/team | ● basic; comparisons ◐ |
| Bulk policies & bulk actions | Apply automation levels/rules across projects | ◐ |
| Project lifecycle | Active, paused, archived (+ restore); quota freed on archive/delete | ● |
| Cross-project search | Projects, pages, keywords, recommendations, decisions | ◐ |

## C. Permanent Operator (AI session layer)
| Feature | Notes | Phase |
|---|---|---|
| One permanent session per project | Provider-abstracted (Claude Code first) | ● |
| Session gateway | Resume, state injection, permission scoping, activity logging | ● |
| Project Memory Store (5 memory types) | business/strategy/decision/operational/learning; DB-persisted, versioned | ● |
| Transcript & summary persistence | Full conversation log + rolling summaries in our DB | ● |
| Session health & recovery | Heartbeats, stale detection, rebuild-from-memory, admin replace/fork/archive | ● core; fork ◐ |
| Specialist subagents | Technical, crawl-analysis, keyword, competitor, content-strategy, content-opt, schema, internal-linking, performance, local, AEO/GEO, security, implementation, QA, reporting | ◐ (behind orchestrator), full ○ |
| Operator task queue | Plans, delegates, tracks open work; visible to users | ● minimal (open tasks list); full ◐ |
| Multi-provider abstraction | Second provider adapter + portability drill | ○ (design ●) |
| Org/project AI instructions (CLAUDE.md equivalent) | Layered: platform → org → project; versioned; enforced backend-side | ● |

## D. Crawl & Site Intelligence
| Feature | Analysis levels | Phase |
|---|---|---|
| Distributed crawler w/ JS rendering | domain/folder/page/URL | ● (≤50k URLs) |
| Crawl scheduling, budgets, robots respect, exclusions | project | ● |
| Data-quality guards | bot-challenge detection, render verification, duplicate-shell detection, confidence flags | ● |
| URL inventory + per-column filters + saved views + Manage Columns | URL | ● |
| Crawl snapshots & diff (new/resolved/reopened) | project/page | ● |
| Site architecture visualization (depth, orphans, clusters) | domain/folder/page | ◐ |
| Log/bot telemetry (plugin/edge or log ingestion) | domain/URL | ◐ |
| Historical site archive (Wayback-style views) | page | ○ |

## E. Technical SEO
| Feature | Notes | Phase |
|---|---|---|
| Issue taxonomy (status, redirects, canonicals, robots, sitemaps, hreflang, duplicates, thin content, metadata, headings, images/alt, schema, CWV, mobile, JS rendering, security) | Severity + affected counts + evidence rows | ● |
| Health & impact scoring | "Health gain" + predicted-impact estimate; segment scores (entire site vs important pages) | ● score; predicted impact ◐ |
| Root-cause grouping | Template-level vs page-level vs CMS-level; confidence; reasoning | ● heuristics; AI-assisted ◐ |
| Malicious-change detection | Injected links/spam/cloaking/redirects; evidence snapshots; no auto-delete | ◐ |
| Issue lifecycle | new → acknowledged → fixing → fixed → verified → regressed; per-URL instant re-check | ● |
| Ignore/mute with audit trail | per issue/URL/rule | ● |
| Email/Slack/Teams/webhook alerts, severity routing | unlimited alert rules | ● email+Slack; rest ◐ |

## F. Keyword & Competitor Intelligence
| Feature | Analysis levels | Phase |
|---|---|---|
| Keyword research (provider-backed) + lists + import | keyword/query | ● |
| Clustering (semantic + SERP overlap + intent) | keyword→page | ● |
| Keyword-to-URL map w/ conflict (cannibalization) flags | keyword/URL | ● |
| Rank tracking (daily; desktop/mobile; country/city; Google + optional Bing) | keyword/location/device | ● |
| Named position buckets, movement summaries, intent chips | keyword | ● |
| **SERP screenshots** (capture, store, compare, attach) | keyword/date | ● tracked keywords |
| SERP feature tracking | keyword | ● basic |
| Competitor discovery & tracking (search vs business competitors) | competitor | ● |
| Gap analyses (keyword/content/backlink) | competitor/domain | ● keyword+content; backlink ◐ |
| Local rank grids | keyword/location | ◐ (with Local module) |

## G. Content Intelligence
| Feature | Notes | Phase |
|---|---|---|
| Content inventory & scoring | URL-level, from crawl + GSC | ● |
| Topical maps (seed → categorized ideas → plan funnel) | tied to existing coverage | ◐ |
| Content planner/roadmap (new/update/merge/prune) | owners, dependencies, business value | ● basic roadmap |
| Briefs (audience, intent, entities, structure, links, schema, conversion goal) | rules-aware | ● |
| Generation & rewriting w/ layered rules | org/project/page rules: tone, voice, positioning, audience, banned claims, legal blocks, terminology | ● rewrite assist; full generation ◐ |
| Editorial workflow | draft → review → approved → scheduled → published; section-level accept; revision history; old-version restore | ● |
| Cannibalization & decay detection | query/page | ◐ |
| AEO/GEO optimization (Q&A blocks, entity coverage, structured answers) | page | ◐ |

## H. On-Page & Implementation (Change Management)
| Feature | Notes | Phase |
|---|---|---|
| Change batches (typed: title/meta/heading/alt/schema/canonical/redirect/internal-link/content/robots/sitemap) | before/after, affected URLs, risk class, expected benefit | ● |
| Validation pipeline | Lint rules (lengths, duplication, keyword stuffing, schema validity incl. external validators, robots effects), conflict detection (other plugins/fields) | ● |
| Approval workflow | Single or multi-approver by risk tier; comments; partial approval; expiry | ● |
| Deployment engine | CMS-native writes; staging-first option; canary subsets; scheduled windows | ● WP; staging/canary ◐ |
| Post-deploy verification | Live fetch + render check + validator checks; auto-rollback on verify-fail policy | ● |
| Revision history & rollback | Full + partial rollback; snapshots immutable; restore never wipes third-party fields | ● |
| Overlay/edge fallback connector | Explicitly labeled; parity warnings; never hidden content | ○ |
| Developer handoff | Jira/GitHub tickets w/ diffs & acceptance criteria when no write access | ◐ |

## I. Local SEO
| Feature | Notes | Phase |
|---|---|---|
| GBP connect (multi-location), info sync & validation | location | ◐ |
| Local rank grids w/ cost preview; scheduled scans | keyword/location | ◐ |
| Reviews: monitoring, AI reply drafts **with approval**, response SLAs | location | ◐ |
| Posts: drafts, scheduling, approval | location | ◐ |
| Citations & NAP consistency | location | ○ |
| Location pages & local schema recommendations | page/location | ◐ |
| Local reporting & change tracking | location | ◐ |

## J. AI Visibility (LLM rank tracking)
| Feature | Notes | Phase |
|---|---|---|
| Prompt/topic portfolio per project | configurable prompt sets, topics, personas | ◐ |
| Multi-model tracking (ChatGPT, Gemini, Perplexity, Copilot, Google AI Overviews/AI Mode) | scheduled runs; response archiving | ◐ |
| Brand/competitor mention & citation extraction | sentiment, answer position, cited sources | ◐ |
| Source-gap analysis → recommendations | which citations competitors earn that we don't | ◐ |
| History & trends; screenshots of AI answers | evidence-grade archive | ◐ |
| AEO/GEO recommendation link-back | feeds content module | ◐ |

## K. Monitoring, Reporting & Learning
| Feature | Notes | Phase |
|---|---|---|
| Scheduled monitoring (crawl deltas, ranks, GSC/GA anomalies, CWV, uptime of deployed changes) | thresholds configurable; planned-change suppression | ● |
| Deployment-annotated performance timelines | change ↔ outcome correlation (never claimed as causation) | ● |
| Narrative reports (what/why/changed/improved/declined/next/impact/evidence/risks/priorities/progress) | role-based views: exec, client, SEO, dev, content | ● core; presentation export ◐ |
| Scheduled & white-label reporting | client portals, share links | ◐; white-label ○ |
| Recurring strategy reviews (weekly/monthly) | operator-generated, stored in history | ● monthly |
| Learning loop | accepted/rejected recs, outcome deltas, rollback causes → recommendation weighting + project memory | ● capture; weighting ◐ |
| Portfolio learning (cross-project patterns, opt-in) | anonymized pattern library | ○ |

## L. Recommendation Engine (cross-cutting)
See [16-recommendation-system.md](16-recommendation-system.md). Structured records: type, severity, confidence, impact, effort, risk, affected URLs/keywords, evidence IDs, root cause, proposed action, automation eligibility, approval requirement, validation plan, lifecycle state, outcome. ● core; learning-weighted ranking ◐.

## M. Rules & Policy Engine (cross-cutting)
Layered rules: **Platform guardrails** (non-overridable: no link schemes, no hidden content, no fake entities) → **Org rules** (brand library, legal/compliance blocks, approval matrices, tool allowlists, retention) → **Project rules** (tone/voice/positioning/audience, keyword governance, URL/robots/canonical protections, automation levels per category) → **Page/section locks** (legal text, approved claims). Versioned, auditable, testable (dry-run "what would this rule block?"). ● core layers; rule testing ◐.

## N. Integrations (Connector Hub)
See [11-data-integration-strategy.md](11-data-integration-strategy.md). GSC ●, GA4 ●, keyword/SERP provider ●, WordPress ●, SERP screenshot service ●, Slack ●, Clarity ◐, GBP ◐, backlink provider ◐, Jira ◐, Teams/webhooks ◐, Shopify/Webflow/Drupal/Magento/headless ○, BigQuery/warehouse export ○, Sheets ◐, Wayback ○, security scanners ○.

## O. Platform Services (deterministic core)
Crawler fleet · HTML parsing · robots/sitemap parsing · schema validation · screenshot capture fleet · queue/scheduler · rules evaluation · diff engine · deployment executors · verification workers · webhook bus · notification service · audit logger · metering service · export service. All AI-independent; all idempotent; all tenant-scoped. (Draft §12 list retained verbatim as a constraint.)

## P. Explicitly excluded (policy)
Link exchange networks · private blog/cloud-stack link networks · bulk PR self-award distribution · hidden NLP/keyword/FAQ injection · auto-publishing reviews/replies without approval · fake locations/reviews · doorway-page generators · deceptive schema.
