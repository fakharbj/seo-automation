# 07 · Role & Permission Requirements

Contrast target: SearchAtlas ships exactly two account-wide roles (Admin/Member) with no project scoping, no audit log, no client role — unacceptable for enterprise. This model is a first-class differentiator.

## 1. Principals & scopes

- **Principals:** human users, API keys/service accounts, the **project operator session** (AI), and specialist subagents. AI principals get the *narrowest* grants and are always attributable in audit logs.
- **Scopes:** Organization → Workspace → Project (grants cascade downward; deny overrides allow; org ceilings cap project grants).
- **Risk tiers** (for approval rights): T1 cosmetic (alt text, meta), T2 content (body content, internal links, schema), T3 structural (canonicals, redirects, robots, sitemaps, URL changes, pruning), T4 infrastructure (CMS config, connectors, DNS-level), plus **G** governance (roles, rules, retention, billing).

## 2. System roles

| Role | Scope | Summary |
|---|---|---|
| **Org Owner** | Org | Everything incl. billing, delete org; ≥ 2 recommended |
| **Org Admin** | Org | Manage workspaces/projects/users/policies; no billing unless granted |
| **Security Admin** | Org | IAM, SSO/SCIM, audit log, retention, kill switch, connector governance; no SEO actions |
| **Billing Admin** | Org | Plans, usage, invoices only |
| **Workspace Admin** | Workspace | Manage member grants + projects within workspace |
| **Project Manager** | Project(s) | Full project config, tasks, integrations (non-infra), automation level within org ceiling |
| **SEO Strategist** | Project(s) | Research, audits, recommendations, strategies, reports; prepare batches; no deploy |
| **Content Editor** | Project(s) | Content items, briefs, rewrites; submit for review |
| **Developer / Implementer** | Project(s) | CMS connectors, staging, deploy execution of approved batches, rollback |
| **Approver (T1–T4 flags)** | Project(s)/Workspace | Approval rights per risk tier; combinable with other roles; author≠approver enforceable |
| **Analyst / Viewer** | Org/WS/Project | Read + comment + export (export permission-gated) |
| **Client Reviewer** | Project(s) | Portal: view reports, comment, approve assigned items only; no raw-data access beyond assigned views |
| **API Service Account** | Scoped | Key-scoped permissions, expiry, IP allowlist (enterprise) |

Custom roles (enterprise, P2): clone a system role, edit permission bits; validated against org ceilings.

## 3. Permission domains (bit families)

`project.{create,archive,configure}` · `integration.{connect,revoke,view}` · `crawl.{run,configure}` · `audit.{view,recheck,ignore}` · `keyword.{research,track,configure}` · `serp.{capture,view,share}` · `content.{create,edit,review,approve,publish}` · `rec.{view,create,accept,reject}` · `batch.{create,validate,approve.T1..T4,deploy,rollback}` · `local.{connect,reply.approve,post.approve}` · `aivis.{configure,view}` · `report.{view,create,schedule,share,whitelabel}` · `task.{create,assign,close}` · `rules.{view,edit.org,edit.project,test}` · `automation.{setLevel}` · `session.{chat,viewMemory,editMemory,lifecycle}` · `iam.{users,roles,sso,scim}` · `auditlog.{view,export}` · `metering.{view,budget}` · `billing.{manage}` · `killswitch.{engage}`

## 4. Role × permission matrix (core excerpts)

| Permission | Owner | OrgAdm | SecAdm | WsAdm | PM | Strat | Editor | Dev | Approver | Viewer | Client |
|---|---|---|---|---|---|---|---|---|---|---|---|
| project.create | ✔ | ✔ | – | ✔ | – | – | – | – | – | – | – |
| integration.connect | ✔ | ✔ | ✔* | ✔ | ✔ (non-infra) | – | – | ✔ | – | – | – |
| batch.create | ✔ | ✔ | – | ✔ | ✔ | ✔ | ✔ (content) | ✔ | – | – | – |
| batch.approve.T1/T2 | ✔ | ✔ | – | ✔ | ✔ | flag | flag (T2 content) | flag | ✔ per flag | – | assigned items |
| batch.approve.T3/T4 | ✔ | ✔ | – | flag | flag | – | – | flag (T4) | ✔ per flag | – | – |
| batch.deploy | ✔ | ✔ | – | – | flag | – | – | ✔ | – | – | – |
| batch.rollback | ✔ | ✔ | ✔ | – | ✔ | – | – | ✔ | – | – | – |
| rules.edit.org | ✔ | ✔ | ✔ (legal/gov) | – | – | – | – | – | – | – | – |
| automation.setLevel | ✔ | ✔ | – | ✔ | ✔ ≤ ceiling | – | – | – | – | – | – |
| session.editMemory | ✔ | ✔ | – | ✔ | ✔ | ✔ (propose) | – | – | – | – | – |
| auditlog.view | ✔ | ✔ | ✔ | ws-scope | project-scope | – | – | – | – | – | – |
| killswitch.engage | ✔ | ✔ | ✔ | – | – | – | – | – | – | – | – |

\* SecAdm governs connector policy (allowed types, credential rotation), not day-to-day connects.

## 5. Approval matrix (default; org-configurable)

| Risk tier | Default requirement | Notes |
|---|---|---|
| T1 cosmetic | 1 approver (any) or auto at Level ≥3 | auto-fixes always logged + reversible |
| T2 content | 1 approver with T2 flag; client approval optional per project | section-level approval supported |
| T3 structural | 1–2 approvers (PM + Dev/Tech), author ≠ approver | staging/canary recommended default |
| T4 infrastructure | 2 approvers incl. Developer + Org/Ws Admin | change window + verified rollback plan required |
| Content publish | per editorial workflow config | legal-lock changes always require org legal approver |

## 6. AI principal rules

- Operator session inherits **at most** the project's configured automation level; its tool grants are a subset of a Project Manager minus approvals, deploys (except enumerated Level-3/4 categories), IAM, rules, billing.
- Subagents get task-scoped, time-boxed grants (e.g., crawl-analysis: read crawl store only).
- Every AI-executed action records: session ID, policy/level authorizing it, input evidence refs. AI can **request** approvals, never grant them.
- Kill switch instantly revokes AI write grants org-wide.

## 7. Session & identity requirements

MFA (TOTP/WebAuthn) available day one, enforceable org-wide; SSO SAML/OIDC (enterprise); SCIM provisioning/deprovisioning (enterprise); session timeout + device list; IP allowlists (enterprise); user deactivation preserves attribution history; seat = active user, deactivated users free seats immediately.

## 8. Auditability requirements

See G-AUDIT in [06](06-acceptance-criteria.md) and [12-security-governance.md](12-security-governance.md): every permission/role/rule/approval/deploy/rollback/connector/session-lifecycle/export event is immutable, queryable, exportable; audit views themselves are permission-gated and logged.
