# Month 6+: Self-hosted Stack

CMS OPTION C — SELF-HOSTED FREE STACK (RECOMMENDED LONG-TERM)
COST: Server hosting only — ₹800–1,200/month on Hetzner Cloud (4 vCPU, 8GB RAM, 80GB SSD).
All software is open source, free, and self-hosted. Zero SaaS licensing fees.
SETUP TIME: 6–8 hours initial. Docker Compose deployment. TM with basic DevOps comfort required.

FOUR-COMPONENT STACK:

NEXTCLOUD (files + collaboration) — Google Drive equivalent
Deploy: docker run nextcloud (or [nextcloud.com](http://nextcloud.com/) hosted free tier for <5 users)
Features: File versioning · granular sharing permissions · activity log · mobile app
Compliance: Data stays on Ariviti-controlled server — full DPDPA data sovereignty

OUTLINE (knowledge base + wiki) — Notion equivalent, open source
Deploy: docker-compose with Postgres. outline.dev hosted free for ≤5 users.
Features: Real-time collaboration · rich content · nested pages · semantic search · API
USE FOR: Marketing OS · ICPs · playbooks · SOPs · DCC onboarding materials
WHY: The "brain" of the DCC. Everything codified, versioned, searchable, accessible.

GITEA (version control) — GitHub equivalent for marketing copy assets
Deploy: [gitea.io](http://gitea.io/) single binary. 512MB RAM minimum. Extremely lightweight.
USE FOR: Email sequence copy · ad copy · website content · LinkedIn scripts
WHY: Full diff history. See exactly what changed between v1.0 and v1.3 of the Insurance sequence.
"Which line drove the 40% open rate improvement?" is answerable with Gitea. Not with Drive.

MEILISEARCH (instant full-text search) — elastic search equivalent
Deploy: docker run meilisearch. Indexes Nextcloud + Outline automatically via API.
USE FOR: "Find the Insurance battle card" in <200ms across ALL assets across ALL systems.
WHY: At 200+ assets, Drive search degrades. Meilisearch does not.

TOTAL ARCHITECTURE BENEFIT:
· Zero ongoing SaaS cost beyond server hosting.
· Full data sovereignty — client data never leaves Ariviti-controlled infrastructure.
· Audit trail for every asset change — Principle 06 compliance by default.
· Credibility signal: a company leading with "Compliance Is Architecture" runs its own stack.

LIMITATIONS: Requires DevOps-comfortable TM for initial setup and monthly maintenance.
Monthly update cadence required. Backup verification monthly (30 min).
BEST FOR: Ariviti from Month 6 onwards, when team has DevOps capacity established.