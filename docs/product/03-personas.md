# 03 · Detailed User Personas

Ten personas across enterprise, agency, and SMB contexts. Each includes goals, pains (grounded in competitor observation), platform needs, permissions posture, and success measures. Draft §9 personas are retained and deepened.

---

## P1 · Enterprise SEO Director — "Dana"
**Context:** VP/Director at a company with 40–3,000 web properties across markets; team of 5–50; reports to CMO.
**Goals:** Portfolio-wide organic growth; predictable process; defensible reporting to execs; risk control.
**Pains today:** Point tools per team; no standard workflow; agencies/vendors opaque; tools with two roles and no audit trail are unapprovable by security; AI tools act without accountability.
**Needs:** Portfolio dashboard with health/deltas/criticals; standardized policies pushed to all projects; approval matrices; cross-project comparison; executive narrative reports; usage & cost visibility; SSO.
**Permissions:** Org Admin (not Owner); approves high-risk deploys on flagship domains.
**Success:** Non-branded click growth per market; issue-resolution SLA; % projects at target health; audit pass.

## P2 · Technical SEO Manager — "Tomás"
**Context:** Owns crawlability/indexation/CWV for large sites; works with engineering.
**Goals:** Find root causes, not symptom lists; ship fixes through engineering or CMS safely; prove impact.
**Pains:** Auditors re-flag fixed issues until next weekly crawl; false positives erode trust; JS-overlay tools break sites (blank cached pages, corrupted inline JS); un-deploys that wipe plugin fields; no per-URL re-check.
**Needs:** Full crawls with render verification and data-confidence flags; root-cause grouping (template vs page); instant re-validate per URL; change batches with staging/canary; verified deploys; rollback; Jira handoff with diffs; deployment-annotated timelines.
**Permissions:** Project Manager on technical projects; Approver for technical risk tier.
**Success:** Crawl-error reduction; CWV pass rate; fix lead-time; zero broken deploys.

## P3 · Content Strategist — "Priya"
**Context:** Leads content for a brand or several clients; manages writers.
**Goals:** Plan clusters that win; briefs writers can execute; keep brand voice; prove content ROI.
**Pains:** Ideas tools ignore what already exists (cannibalization); AI drafts go off-brand or make claims legal must scrub; content tools with "review queue" but no real approval flow; no revision history.
**Needs:** Topical maps tied to inventory; keyword-to-URL map with conflict flags; briefs with audience/intent/entities/structure/links/schema/conversion goal; generation under layered rules (tone, banned claims, legal locks); section-level accept; editorial workflow with approvals + revision restore; decay alerts.
**Permissions:** Content Editor + Approver for content tier on her projects.
**Success:** Cluster coverage, content-decay recovery, time-to-publish, % drafts passing review first time.

## P4 · Agency Owner / Account Director — "Marco"
**Context:** Agency with 30–400 client projects; sells outcomes; margins depend on automation.
**Goals:** Scale delivery without scaling headcount; client-safe transparency; white-label reporting; defensible upsells.
**Pains:** Client data isolation is scary in flat-role tools; "2/1 seats used"; quota games (deleted projects that still consume quota); can't give clients read-only + approve-only access; reporting is manual.
**Needs:** Workspaces per client; client role (view + approve + comment only); white-label reports & portal; scheduled reports; bulk policies; per-client usage/cost attribution; connect-links so clients grant GSC/GA without dashboard access; separate memories per client (no cross-contamination).
**Permissions:** Org Owner of agency org; Workspace Admin per client team.
**Success:** Projects per account manager; client retention; report time saved; margin per client.

## P5 · Website Administrator / Developer — "Sasha"
**Context:** Owns the CMS/infra; accountable for uptime and integrity.
**Goals:** Nothing changes on the site without a trail; changes are reversible; no third-party script risks.
**Pains:** Pixel scripts that inject hidden content, break forms (Cache-Control/nonces), corrupt JS; schema invisible to validators; vendor lock-in ("changes disappear if you cancel").
**Needs:** CMS-native connector with scoped credentials; read-only vs read-write modes; staging-first; per-change preview and diff; verified deploys with external validator checks; instant revoke; full audit trail; export of all changes; clean offboarding (all changes persist in CMS after cancellation).
**Permissions:** Developer/Implementer + Approver for infrastructure tier; can revoke connectors.
**Success:** Zero incidents from platform changes; 100% reversibility; instant credential revocation drills.

## P6 · Executive Stakeholder — "Elena (CMO)"
**Context:** Sponsors the platform; asks questions monthly; doesn't use SEO tools.
**Goals:** Understand what happened, why, what's next, and what it's worth — in minutes.
**Pains:** Dashboards without narratives; jargon; reports that go empty when a connector breaks.
**Needs:** Executive narrative report (what/why/impact/next/risks) with drill-down evidence; ability to ask the project operator direct questions ("Why did traffic fall in June?") and get a sourced answer; portfolio trends.
**Permissions:** Viewer (org-wide read + comment).
**Success:** Trusts the numbers; renews budget.

## P7 · Local SEO Manager — "Jordan"
**Context:** Manages 5–500 GBP locations (franchise/multi-location brand or agency local team).
**Goals:** Map-pack visibility per location; reviews handled fast and on-brand; local pages that rank.
**Pains:** Grid tools with surprise quota bills; AI tools that auto-reply to every review with generic text (brand risk); no approval flow for replies/posts.
**Needs:** Multi-location GBP; grid scans with cost preview & schedules; review inbox with AI reply drafts requiring approval (or per-location auto-approve rules); post scheduling; local keyword tracking incl. Local Pack; location-page & schema recommendations; per-location reporting.
**Permissions:** Project Manager on local projects; approval rights for review replies.
**Success:** Grid share-of-voice; review response time/coverage; calls/directions conversions.

## P8 · SEO Specialist / Analyst — "Ravi"
**Context:** IC executing audits, research, tracking; power user in tables all day.
**Goals:** Fast answers; bulk operations; exports; keyboard-fast UI; trustworthy data.
**Pains:** Endless skeleton loaders; missing SERP evidence; filters that reset; exports that truncate; historical gaps in rank data.
**Needs:** Dense tables with per-column filters, saved views, Manage Columns; bulk select/edit; CSV/Sheets export; keyword drawer with day-by-day history incl. ranking URL + SERP screenshot; annotations; API access.
**Permissions:** Member with project grants; no deploy rights.
**Success:** Analysis turnaround time; report prep time.

## P9 · Compliance / Security Officer — "Noor"
**Context:** Reviews vendors for a regulated enterprise (finance/health).
**Goals:** Approve the platform; keep it compliant in operation.
**Pains:** Vendors with plaintext API keys, no audit log, no data-residency answers, AI that can publish claims.
**Needs:** SSO/MFA/SCIM; RBAC with separation of duties; immutable audit log + export; data residency & retention controls; DPA/subprocessor list; content rules with legal locks and restricted-topic policies; kill-switch (pause all automation org-wide); evidence of encryption & isolation; SOC 2/ISO roadmap.
**Permissions:** Security Admin (governance controls, no SEO actions).
**Success:** Vendor approval; zero policy violations in audit.

## P10 · Client Reviewer (agency's customer) — "Bill"
**Context:** Marketing manager at the agency's client; non-SEO; reviews work monthly.
**Goals:** See progress in plain language; approve changes/content quickly; feel in control.
**Pains:** Getting PDFs he can't interrogate; approving via email threads; tools that expose other clients' names (isolation fear).
**Needs:** Client portal: white-label, single project scope, plain-language reports, approval queue with previews ("here's the old title, here's the new one, here's why"), comments, SERP screenshots as proof; zero visibility into other tenants.
**Permissions:** Client role: view + comment + approve assigned items only.
**Success:** Approval turnaround < 48h; renewal.

---

## Persona → module priority matrix

| Module | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Command Center / Operator chat | ●● | ●● | ●● | ● | ● | ●● | ● | ●● | – | ● |
| Portfolio | ●●● | ● | – | ●●● | – | ●● | ● | ● | ● | – |
| Crawl & Technical | ● | ●●● | – | ● | ●● | – | – | ●● | – | – |
| Keywords & Rank (+SERP evidence) | ●● | ● | ●● | ●● | – | ● | ●● | ●●● | – | ● |
| Content | ● | – | ●●● | ●● | – | – | ● | ● | ● (rules) | ●● |
| Change Mgmt / Deploys | ●● | ●●● | ● | ●● | ●●● | – | ● | ● | ●● | ●● |
| Local | – | – | – | ●● | – | – | ●●● | ● | – | ● |
| AI Visibility | ●● | – | ●● | ●● | – | ●● | – | ● | – | ● |
| Reports | ●●● | ● | ●● | ●●● | – | ●●● | ●● | ●● | ● | ●●● |
| Governance (RBAC/audit) | ●● | ● | – | ●●● | ●● | – | – | – | ●●● | – |
