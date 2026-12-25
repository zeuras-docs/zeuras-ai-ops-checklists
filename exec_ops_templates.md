# AI Operations & Least-Privilege Governance Checklists

## 1. Pre-Deployment Agent Access Audit
- [ ] Service accounts scoped to read-only unless mutation explicitly required
- [ ] Credentials vaulted with rotation schedule <= 90 days
- [ ] Hard circuit-breaker cap on external API spend / publish rate
- [ ] Immutable audit log of tool invocations and outputs

## 2. Backup-Before-Mutation Runbook
- [ ] Timestamped snapshot created before schema or production config edits
- [ ] Rollback command verified syntactically before applying change
- [ ] Canary validation performed against 1 non-critical endpoint first
- [ ] Alerting monitors HTTP 5xx, latency, and queue depth for 15 minutes post-deploy
