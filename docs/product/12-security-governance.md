# 12 · Security & Governance Requirements

Target bar: pass enterprise vendor security review (persona P9). Draft §16 security/compliance retained and expanded. RBAC details in [07](07-roles-permissions.md); session-data security in [10 §8](10-session-persistence.md).

## 1. Identity & access
- MFA (TOTP + WebAuthn) from day one; org-enforceable.
- SSO SAML 2.0 / OIDC (enterprise); JIT provisioning; SCIM 2.0 user/group sync + deprovisioning.
- Session management: device list, revoke, idle + absolute timeouts (org-configurable); suspicious-login detection.
- Service accounts/API keys: scoped permissions, expiry, rotation, IP allowlists (enterprise); **hashed at rest, shown once on creation** (competitor shows keys in plaintext — never us).
- RBAC per [07]; separation of duties (author ≠ approver); least-privilege defaults; quarterly access-review export (enterprise).

## 2. Tenancy & data isolation
- Org-scoped data partitions; Postgres RLS + application guards (defense in depth); project scoping on every query path.
- Cross-tenant probe tests in CI (G-SEC); isolation regression = release blocker.
- Per-tenant encryption contexts for credential vault; project-scoped CMS/integration credentials — a project's tools cannot address another project's assets (enforced at tool-gateway layer, not just prompt).
- AI session bundles contain single-project data by construction ([10 §8]); cross-project analytics only via aggregate, permission-gated portfolio services.

## 3. Secrets & credential vault
- Central KMS-backed vault (envelope encryption, AES-256-GCM); automatic rotation support; access audited; break-glass procedure documented.
- No secrets in logs/traces/analytics (lint + scanner gates in CI); webhook signing secrets per endpoint.

## 4. Encryption & network
- TLS 1.2+ everywhere (HSTS, modern ciphers); encryption at rest for all stores incl. backups and object storage.
- Private networking between services; egress allowlists for crawler/connector fleets; SSRF protections on any user-supplied URL fetch (crawler, screenshot, connectors).
- WAF + rate limiting per tenant/IP/token; bot protection on auth endpoints.

## 5. Application security
- SDLC: threat modeling per epic; secure code review gates; SAST/DAST/dependency + container scanning in CI; secrets scanning; SBOM maintained.
- Pentest before GA and annually; public responsible-disclosure policy.
- Input hardening: crawler/renderer sandboxed (headless fleet isolated per tenant job, no shared browser profiles); HTML parsed defensively; screenshot service isolated.
- **Prompt-injection defense** (AI-specific): tool-layer content tagging (crawled text = data), instruction-pattern detection and neutralization, no tool grants beyond policy, server-side enforcement of all gates (model compliance is never the security boundary), injection red-team suite in CI ([09 §6]).
- Model output safety: schema-validated tool calls only; numeric-claim recomputation; content policy lint before anything user-visible is published externally.

## 6. Change safety (customer-asset protection)
- Every mutation: snapshot → validate → approve (per matrix) → deploy → verify → revision → rollback path (G-REV). No hidden content, ever (policy engine hard block).
- Third-party field preservation (never wipe other plugins' data; restore-safe).
- Kill switch: org/project instant automation halt (≤30 s) with audit.
- Deployment credentials: minimum CMS scopes documented per connector; read-only mode available everywhere.

## 7. Audit & monitoring
- Immutable audit log (append-only, hash-chained) for: authn/authz events, IAM changes, rule/policy changes, approvals, deploys, rollbacks, connector lifecycle, session lifecycle, exports/deletions, kill-switch. UI + API + export (SIEM-friendly JSON).
- Security telemetry: anomaly alerts (cross-tenant attempts, mass export, unusual deploy volume, AI budget spikes); on-call runbooks.
- Status page + incident communication policy; RCA published to affected orgs.

## 8. Privacy & compliance
- GDPR: DPA, SCCs, subprocessor registry + change notifications, DSR workflows (export/delete), privacy by default.
- Data residency: US/EU storage options (enterprise); regional processing documented per service (incl. AI provider region options where offered).
- Retention: per-data-class defaults + org overrides; legal hold.
- AI-provider governance: no-training/zero-retention API configurations where available; provider DPAs tracked; model/provider register per org ([10 §7]).
- Certification roadmap: SOC 2 Type I → Type II; ISO 27001 readiness; security whitepaper + questionnaire pack (CAIQ/SIG) maintained.

## 9. Resilience & continuity
- Backups: continuous WAL + daily snapshots, cross-region copies; quarterly restore drills (RTO ≤ 4 h, RPO ≤ 15 min targets).
- DR runbooks; chaos drills on queue/crawler fleets; provider-loss drill for AI sessions ([10 §5]).
- Availability SLOs: API 99.9%; status transparency.

## 10. Governance features shipped to customers (summary)
Org policies & ceilings · approval matrices · rules engine w/ legal locks · audit log UI/export · usage/cost ledgers & budgets · kill switch · data export (incl. AI knowledge bundle) · retention & residency (enterprise) · SSO/SCIM (enterprise) · client-scoped portal isolation.
