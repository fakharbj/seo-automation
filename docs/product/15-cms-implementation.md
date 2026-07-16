# 15 · CMS Implementation Strategy

Requirement: CMS access via direct APIs, WordPress plugin, pixel/script, and a secure connector system — with read-only/read-write modes, staging/production targets, controlled deployment, verification, revision history, rollback. Competitor evidence shapes this hard: their JS-overlay default breaks sites, hides content, and locks customers in. **Our default is CMS-native, visible, reversible.**

## 1. Connector tiers (per site, mix-and-match)

| Tier | Mechanism | Capabilities | Default use |
|---|---|---|---|
| **T-A CMS-native API** | WordPress plugin + REST (MVP); Shopify/Webflow/Drupal/Magento/headless adapters (later) | read inventory/fields; write meta, headings, alt, schema (server-side), canonicals, redirects, content, internal links; revisions mapped to CMS revisions where supported | **primary write path** |
| **T-B Secure connector agent** | site-side connector (plugin/daemon) with outbound-only channel | same as T-A for custom CMSes; file-level ops excluded v1 | enterprise custom stacks |
| **T-C Script/edge layer** | JS snippet or edge worker | read (render check, bot telemetry); **fallback** overlay for meta/schema when no write access; every overlay change labeled "overlay" in UI + reports; parity warnings; nothing hidden | last resort, explicit |
| **T-D Read-only** | crawl + APIs read scope | audits, recommendations, tickets (Jira/GitHub handoff with diffs) | when write not authorized |

Per-project connector policy: allowed tiers, allowed write scopes (field-level: e.g., meta yes, content no), staging vs production targets, deploy windows, canary rules.

## 2. WordPress plugin (MVP) specification
- Auth: application password/OAuth to platform; site key pairing with project (UUID mismatch detection — competitor suffers duplicate/wrong-UUID pixels).
- Scopes: granular toggles (read inventory; write meta; write content; write schema; manage redirects; read plugin fields).
- **Third-party coexistence:** reads/maps Yoast, RankMath, AIOSEO fields; writes via their APIs where applicable; never blind-overwrites; restore preserves their values (competitor un-deploy wipes them — we test against this exact case).
- Staging support: separate site target flagged staging; batch can require staging-verify before prod.
- Health heartbeat (plugin version, connectivity, conflicts detected e.g. aggressive caches); cache integration hooks (purge after deploy for common cache plugins).
- Local ops safety: disabled for logged-in visitors option; zero front-end injection by default (plugin is an API bridge, not an overlay).

## 3. Deployment semantics (shared across tiers)
- Change batches only ([08 W5]); item-level results; idempotent (safe re-run), resumable mid-batch.
- Pre-deploy: field-conflict detection (other pending batches, third-party fields), robots/canonical effect simulation, schema validation (internal + external validator), length/dup lints.
- Verification: post-deploy live fetch + rendered check + validator confirmation + (T-C) overlay-visibility check; verified state required to close batch; verify-fail policy: auto-rollback or hold+alert (org choice).
- Revision history: platform-side immutable before/after per item + CMS-side revision link; export of full change log per site.
- Rollback: full/partial, restores exact snapshots incl. third-party fields; works after connector re-auth; never requires vendor support.
- **Offboarding guarantee:** cancel/export leaves all CMS-native changes intact in the customer's CMS (no Deep-Freeze dependency); overlay-tier changes are clearly reported as expiring with pixel removal.

## 4. Capability map & graceful degradation
Connector handshake publishes capability map (fields × read/write × revision support). UI/rec engine consume it: recommendations that can't be implemented on this stack say so and offer ticket-handoff instead ("what we can/can't change here" — visible in project settings).

## 5. Multi-environment & change windows
Staging-first pipelines (batch: staging deploy → staging verify → prod approval unlock); scheduled windows with timezone awareness; canary subsets (deploy to N URLs, monitor guard metrics, auto-continue/halt); freeze windows (org calendar, e.g., Black Friday) enforced by policy engine.

## 6. Security posture
Scoped credentials in vault; least CMS privileges documented per connector; outbound-only agent (no inbound ports); signed plugin releases + update channel; instant revoke (≤60 s); every deploy attributable (user or AI-with-policy) in audit log; SSRF-safe fetchers.

## 7. Test matrix (feeds [13])
WP versions × common themes × Yoast/RankMath/AIOSEO × cache plugins (WP Rocket, W3TC) × page builders (Gutenberg, Elementor) fixture farm; SPA fixture for T-C parity warnings; chaos: mid-deploy connector loss (resume), cache-stale verification, plugin-conflict simulation.
