# 20 · Navigation & Information Architecture

## 1. IA model

Three nested contexts, always visible in the shell:

```
GLOBAL (org)          →  PROJECT (default working context)     →  OBJECT
Portfolio             Command Center (home)                     Recommendation
Approvals (org inbox) Recommendations                            Change batch / Deployment
Tasks (my/org)        Audits & Issues                            Content item
Reports (org)         Keywords & Rankings (incl. SERP evidence)  Keyword
Clients (agency)      Content                                    Report
Admin (IAM, rules,    Internal Linking & Architecture            Alert / Task
  connectors, usage,  Local (GBP)                                Memory/Decision entry
  audit log, billing) AI Visibility
                      Competitors
                      Deployments & Revisions
                      Monitoring & Alerts
                      Reports (project)
                      Project Settings (integrations, rules,
                        automation, policies, memory, session)
```

**Rules:**
- URL scheme mirrors context: `/org/{o}/…`, `/p/{project}/{module}/{object}` — deep links stable, permission-checked.
- Project switcher (⌘K-style palette: projects, keywords, URLs, recs, decisions) available everywhere.
- The **Operator** is a persistent right-side surface in project context (collapsible), with "ask about this view" context handoff; full-screen chat exists but is the same session.
- Global Approvals/Tasks inboxes aggregate across projects (role-filtered); items deep-link into project context.
- Breadcrumbs always render context (Org › Workspace › Project › Module › Object); full-screen modes (report viewer, map) keep an exit chip.
- Left rail = project modules (max 12, grouped); top bar = global (switcher, search, approvals badge, notifications, help, account). No module owns a competing "create project" flow (single wizard).
- Agency mode adds Clients grouping layer in portfolio + client-portal preview toggle ("view as client").

## 2. Screen inventory (32 core screens)
Enumerated with purpose/primary persona in [21-screens-dashboards.md](21-screens-dashboards.md).

## 3. Navigation behaviors
- Saved views per table (name, filters, columns, sort; shareable) surface as sub-tabs within modules.
- Recently-visited projects/objects in switcher; pinned projects.
- Keyboard: `g p` portfolio, `g c` command center, `g a` approvals, `/` search, `?` shortcuts.
- Notifications deep-link to object with context restored (filter state encoded in URL).
- Empty modules show teach-states, never hide from nav (discoverability > minimalism), except by permission.

## 4. Permission-aware IA
Nav renders only permitted modules (server-driven manifest); direct URL to unauthorized object → 403 state with "request access" flow to project manager; client portal is a separate shell (subset IA: Overview, Reports, Approvals, Comments) on the same objects.

## 5. Mobile/responsive posture
Responsive web first: monitoring, approvals, reports, chat are mobile-critical (approve on the go); dense analyst tables degrade to card lists with essential columns; no separate mobile app in scope through GA (revisit post-GA).
