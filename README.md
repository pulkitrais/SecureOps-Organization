# SecureOps Organization — Northbridge Systems

A fictional enterprise SOC and identity management training laboratory. It never interacts with real corporate identity providers or performs real security attacks. All identities use northbridge.example, all network response records are simulated and restricted to reserved indicators.

## Stack
Next.js (App Router), React, TypeScript, Tailwind CSS integration, Supabase hosted PostgreSQL and owner authentication, Vercel. The lab stores a versioned JSONB snapshot in one isolated PostgreSQL row. Optimistic compare-and-swap writes protect concurrent approvals and audit state. Row Level Security and revoked client grants keep the database server-side. This is a small training lab, not a production enterprise IAM service.

## Start
1. Create a dedicated Supabase project, run `supabase/001_initial.sql` in its SQL editor.
2. Configure the four server-only environment variables in `.env.example` with your project values. Do not commit the populated environment file or any key.
3. Create an owner-only Supabase Auth account matching LAB_ADMIN_EMAIL. Use an owner-controlled password (do not include it in any code).
4. Run `npm ci`, `npm test`, `npm run build`, and `npm run dev`.
5. On first authenticated request, 100 fictional employee records are initialized. From Employees, onboard a test identity, generate an alert, request a response and review it in Approvals.

## Live site
https://secureops-organization.vercel.app/

Portals: /#admin, /#employee, /#soc, /#api. Slack incident links use `/#incident=INC-XXXXXXXX-XXX`; authentication and existing access controls remain required.

## Implemented
- Landing page, administrator and employee portal, dark/light theme, responsive layout
- 100 fictional profile records; searchable directory; employee creation, profile details, protected test login, sessions, devices, sign-ins and risk history
- 20 synthetic alert types; incident correlation, severity, assignments, notes, lifecycle and timeline
- Approval-gated identity changes, password reset via explicit re-onboarding, session revocation and idempotent remediation
- Scoped credentials for Tines and Make.com; REST API read operations and limited incident comment / approval-request permissions
- Reserved simulated network indicators only; audit history and JSON export
- PostgreSQL RLS, hashed sandbox passwords and API keys, HTTP-only cookies, owner-only admin, rate limit for synthetic employee login and writes

## Testing
`npm test`: 12 isolated model and incident-link tests covering profiles, correlation, approvals, password/session invalidation, duplicate prevention, authorization and reserved indicators. `npm run typecheck` and `npm run build` passed. Hosted database health and owner login verified; automated Tines incident retrieval and AI summaries confirmed with synthetic incidents.

## Intentionally disconnected / outstanding
Tines incident polling, deduplication, severity routing and AI summary are being assembled by the owner; Slack delivery and Make.com remain unverified. Outbound webhooks remain disconnected. Delivery outbox, retry/DLQ, scheduled generation, full OpenAPI, complete enterprise RBAC roles and relational normalization are not implemented in this release. No real-world remediation is possible. Never expose this as a real enterprise identity service.
