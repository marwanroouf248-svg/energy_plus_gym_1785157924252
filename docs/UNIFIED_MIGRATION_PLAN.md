# Energy Club Unified Platform — Safe Foundation

Status: foundation branch only. No production deployment, database migration, credential change, or existing-system replacement has been performed.

## Non-negotiable migration rules
1. Treat every current Energy Club application and database as production.
2. Do not overwrite, rename, drop, truncate, or migrate a production database before a verified backup and restore test.
3. Keep existing applications and domains online during discovery and parallel development.
4. Use read-only credentials for inventory wherever possible. Never commit secrets, API keys, passwords, database URLs, or personal member data.
5. Any cutover requires a written migration plan, tested rollback, owner approval, and reconciliation of member, payment, attendance, and payroll totals.

## Existing systems to inventory
- Member app: members.energyclubegypt.com
- Staff attendance/payroll: stuff.energyclubegypt.com (current known deployment: energy-staff-maro.vercel.app; repository: marwanroouf248-svg/energy-attendants-)
- Existing gym/sales app candidate repository: marwanroouf248-svg/energy_plus_gym_1785157924252
- Existing business workflows: membership sales, reception, attendance, staff shifts, payroll, finance, training/nutrition, member stories, and management reporting.

These are discovery leads, not verified current production mappings. Confirm deployment, hosting, database, and ownership before touching any system.

## Unified product domains
- Identity & access: owner, admin, branch manager, reception, sales, coach, accountant, HR.
- Member CRM: profiles, memberships, renewals, freezes, attendance, notes, consent.
- Sales & POS: leads, sales pipeline, packages, receipts, refunds, cashier shifts.
- Finance: cash/bank/wallet, income, expenses, dues, reconciliation, audit log.
- Staff: profiles, schedules, attendance, payroll, commissions, leave.
- Coaching: workout and nutrition plans, measurements, InBody history, progress check-ins.
- Engagement: announcements, member stories, notifications, support.
- Analytics: branch, membership, revenue, retention, attendance, payroll and coach KPIs.

## Architecture direction
- Preserve current Hostinger deployment as the target hosting environment.
- Build a modular Next.js application with a clear domain/service boundary.
- Use the currently verified production database only after inventory; do not assume Supabase or SQLite is authoritative.
- Prefer an adapter/strangler migration: integrate or mirror data first, then move one bounded workflow at a time.
- Add role-based access control, server-side authorization, audit events, input validation, rate limiting, and secure session handling.
- Keep payment provider credentials server-side; never store raw card data.

## Phase gates
### Gate 0 — Discovery and backup (must pass first)
- Confirm each live domain, repository, deployment, database engine, schema, storage location, and integrations.
- Export database snapshots and uploaded files; record timestamps, sizes, checksums, and retention location.
- Perform a restore into an isolated staging database and verify record counts and key totals.
- Document existing integrations and scheduled jobs.
### Gate 1 — Read-only unified shell
- Build authentication, role model, navigation, dashboard shell, audit foundation, and health checks.
- Connect read-only to approved staging copies only.
### Gate 2 — Domain modules
- Implement member CRM, subscriptions, POS/finance, staff, coaching, and analytics with tests.
### Gate 3 — Controlled data integration
- Reconcile source/target counts and totals; test idempotency and rollback.
### Gate 4 — Pilot and cutover
- Pilot with selected staff/branch, compare daily totals, obtain explicit approval, then cut over with rollback ready.

## Immediate blockers to production-safe implementation
- No verified access to Hostinger files/deployment or database backups in this workspace.
- Repository contents and deployment mapping are not yet fully inventoried.
- The admin password previously shared in chat must be rotated before any live operational use; do not reuse it in source code or documentation.
