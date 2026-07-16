# 14 · Scalability Requirements

Draft §16 scalability retained as targets; this adds architecture strategy and capacity models.

## 1. Scale targets

| Dimension | GA target | Enterprise target |
|---|---|---|
| Organizations | 5k | 50k+ |
| Projects per org | 500 | 5,000+ |
| Concurrent permanent sessions | 10k registered / 500 active | 100k registered / 10k active |
| URLs per project | 50k (MVP crawl cap) | 5M+ (distributed crawl) |
| Tracked keywords per project | 2k | 50k |
| SERP screenshots | 1/keyword/day tiers | burst + on-demand fleets |
| Rank checks/day (fleet) | 5M | 100M |
| Time-series retention | 13 mo hot / 5 y cold | custom |
| Portfolio dashboard | p95 <2 s @5k projects | same @50k (aggregates) |
| Alert fan-out | 100k/day | 5M/day |

## 2. Architecture strategy

- **Multi-tenant core** with cell-based scale-out: tenants sharded into cells (app + OLTP + queue per cell); global control plane for identity/billing/routing. Enterprise single-tenant cells possible (residency + isolation premium).
- **Workload isolation by fleet:** crawler fleet, renderer fleet, screenshot fleet, deploy/verify workers, AI orchestration workers, analytics ingesters — independently autoscaled queues; noisy-neighbor caps per tenant (fair-share schedulers, per-tenant concurrency budgets).
- **Storage:** OLTP Postgres (RLS, partition by tenant/project); columnar analytics store for time series (ranks, GSC, crawl metrics) with project+date partitioning; object storage for snapshots/screenshots/artifacts (lifecycle tiering to cold); search index for cross-project search; Redis-class cache for state injections & dashboards.
- **Event backbone:** durable log (Kafka-class) for domain events (crawl.completed, rec.created, batch.approved, deploy.verified, alert.fired) powering monitoring, webhooks, learning loops, and audit fan-in.
- **AI session scaling:** sessions are registry entries + memory bundles (cheap at rest); active compute only during interactions/jobs; per-org token budgets & concurrency ceilings; batch scheduling for fleet-wide recurring reviews (staggered windows to smooth provider rate limits); provider-quota pooling with per-tenant fairness.
- **Crawler scaling:** frontier sharding per host; politeness by host (adaptive rate); JS rendering sampled by template class (not every URL) with escalation rules; resumable checkpoints; per-project budgets (URL + time + render quotas) with cost preview.
- **Screenshot service:** headless fleet with device/location profiles via proxy pools; queue with SLA classes (tracked-daily vs on-demand); dedupe within capture window; storage dedupe by perceptual hash where identical.

## 3. Performance engineering rules
- Every list virtualized/paginated server-side (10k+ rows); aggregates precomputed (portfolio health, issue counts) via materialized rollups updated by events — dashboards never scan raw facts.
- Diff computations are background jobs with progress, never request-path.
- State-injection payload assembly cached with invalidation on relevant events (crawl complete, deploy verified…).
- N+1 guards + query budgets in CI (fail PR if endpoint exceeds query/latency budget on fixture scale packs).
- Graceful-degradation ladders defined per view (full → cached → partial-with-notice) — no blank white screens under load (observed competitor failure).

## 4. Capacity & cost governance
- Per-tenant metering feeds capacity models (cost per crawl-URL, per rank check, per screenshot, per AI action); unit economics dashboards; budget alarms.
- Quota enforcement at admission (reserve → execute → ledger), not after the fact; failed jobs auto-refund ([08 W13]).
- Load tests with staging scale packs (300-project agency, 3k-project enterprise, 1M-URL site) each release train ([13 §1]).

## 5. Availability & operations
Multi-AZ default; cell evacuation runbooks; zero-downtime migrations (expand/contract); backpressure + circuit breakers on all external providers (Google APIs, AI, SERP vendors); job checkpointing so restarts never lose work; DR per [12 §9].
