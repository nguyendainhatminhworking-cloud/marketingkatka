# Katka Marketing Workspace

Internal PWA for the Katka marketing team: scripts, production workflow, channel management, role-based admin, and KPI dashboards.

## Run Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

Default super admin:

```text
username: superadminkatka
password: superadmin@123
```

The current app runs with a local browser data store so the team can test flows immediately. Use the reset button in the sidebar to restore seeded demo data.

## Included

- Next.js 14 App Router, TypeScript, Tailwind CSS
- Mobile-first PWA manifest and service worker
- Local persisted workspace state for demo/MVP testing
- Role hierarchy: super admin, enterprise admin, branch admin, content/planner, media, editor
- Script workflow guards for approval, cancellation, final video link, posted date, and schedule health
- Block-based script editor with fixed blocks, custom blocks, view modes, and per-user preferences
- Channel pages with Kanban, table, calendar, mini KPI
- Admin console for users, channel groups, channels, assignments, metric source config, and task input
- Supabase migration with enums, tables, indexes, RLS policies, workflow triggers, and seed super admin

## Supabase Setup

1. Create a Supabase project.
2. Apply `supabase/migrations/0001_marketing_workspace.sql`.
3. Copy `.env.example` to `.env.local` and fill:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

The migration includes password/PIN hashes for the required super admin. In production, authenticate through Supabase Auth or an Edge Function that verifies `password_hash` / `pin_hash` and issues a session. Keep the service role key server-only.

## Useful Commands

```bash
npm run typecheck
npm run lint
npm run build
```
