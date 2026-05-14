# MTracker — Delivery Dashboard

A Next.js + Supabase + Anthropic Claude application for tracking consulting / delivery projects, derived from `Delivery_Dashboard_MTracker.xlsx`.

This deployment runs **in parallel with Sypshield**, sharing your Supabase / Netlify / Anthropic accounts but never linking to Sypshield's code, data, or domain.

---

## What you get

- **22 projects** and **14 standard phases** pre-loaded from the Excel file
- **Dashboard** with project KPIs and a trend chart
- **Projects list** + **detail page** with click-to-cycle phase status
- **Action items** view
- **Comments** thread per project
- **Ask Claude** widget that answers questions against live project data
- A daily-snapshot API endpoint for the trend chart

---

## File map

```
mtracker-app/
├── README.md                          ← you are here
├── netlify.toml                       ← Netlify build config (separate site)
├── package.json
├── next.config.js
├── tsconfig.json
├── tailwind.config.js
├── postcss.config.js
├── .env.example                       ← env-var template
├── .gitignore
├── supabase/
│   ├── migrations/
│   │   └── 001_initial_schema.sql     ← run first
│   └── seed.sql                       ← run second
├── app/
│   ├── layout.tsx                     ← shell + nav
│   ├── globals.css
│   ├── page.tsx                       ← Dashboard
│   ├── projects/
│   │   ├── page.tsx                   ← list
│   │   └── [id]/page.tsx              ← detail
│   ├── action-items/page.tsx
│   └── api/
│       ├── chat/route.ts              ← Claude assistant
│       └── snapshot/route.ts          ← daily aggregate (cron)
├── lib/
│   ├── supabase.ts                    ← browser/server/admin clients
│   └── types.ts
└── components/
    ├── ProgressBar.tsx
    ├── StatusBadge.tsx
    ├── PhaseTracker.tsx               ← click-to-cycle status
    ├── CommentsThread.tsx
    ├── TrendChart.tsx
    └── AskClaude.tsx
```

---

## Step 1 — Supabase setup

> **Recommended**: keep MTracker in the *same* Supabase project as Sypshield. All MTracker tables are prefixed `mtracker_` so they cannot collide with Sypshield. If you want hard isolation (separate billing, separate keys, totally independent), create a brand-new Supabase project for MTracker instead.

1. Sign in to Supabase. Open the project you want to use (or create a new one).
2. Open **SQL Editor → New query**.
3. Paste the contents of `supabase/migrations/001_initial_schema.sql` and click **Run**. This creates:
   - `mtracker_projects`
   - `mtracker_phases`
   - `mtracker_project_phases`
   - `mtracker_action_items`
   - `mtracker_comments`
   - `mtracker_daily_snapshots`
   - View `mtracker_project_summary`
   - RLS policies (authenticated full access)
4. Open another new query, paste `supabase/seed.sql`, click **Run**. This inserts the 14 phases, 22 projects, and the 22×14 phase-status grid. The seed is idempotent.
5. **Project Settings → API**: copy the **Project URL**, the **anon public** key, and the **service_role** key. Keep these handy.

Verify in **Table editor**: you should see all six `mtracker_*` tables alongside any Sypshield ones, untouched.

---

## Step 2 — Anthropic API key

1. Go to https://console.anthropic.com → **API keys** → **Create Key**. Name it `mtracker-netlify`.
2. Copy the key (`sk-ant-…`). You'll paste it into Netlify in Step 4.

The app uses Claude as the model in `app/api/chat/route.ts`. The model name comes from `ANTHROPIC_MODEL`; default is `claude-sonnet-4-5`. You can change it to `claude-opus-4-5` or `claude-haiku-4-5` depending on what your Anthropic plan supports.

---

## Step 3 — Push the code to GitHub

```bash
cd mtracker-app
git init
git add .
git commit -m "Initial MTracker app"
# create a NEW repo on GitHub (separate from Sypshield's repo), then:
git remote add origin git@github.com:YOUR-ACCOUNT/mtracker.git
git branch -M main
git push -u origin main
```

Important: this is its own repository. Do not push into the Sypshield repo.

---

## Step 4 — Deploy to Netlify as a SEPARATE site

1. Log in to Netlify.
2. **Add new site → Import an existing project**.
3. Choose **GitHub** and pick the `mtracker` repo you just pushed. **Do not pick the Sypshield repo.**
4. Build settings will be auto-detected from `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `.next`
   - Plugin: `@netlify/plugin-nextjs` (auto-installed)
5. **Site settings → Environment variables → Add**: paste these values. **Do not copy any env vars from the Sypshield site.**

   | Key                              | Value |
   |----------------------------------|-------|
   | `NEXT_PUBLIC_SUPABASE_URL`       | from Supabase Project Settings → API |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY`  | from Supabase Project Settings → API (anon public) |
   | `SUPABASE_SERVICE_ROLE_KEY`      | from Supabase Project Settings → API (service_role) |
   | `ANTHROPIC_API_KEY`              | from console.anthropic.com |
   | `ANTHROPIC_MODEL`                | `claude-sonnet-4-5` |
   | `SNAPSHOT_TOKEN`                 | a long random string of your choice |

6. **Deploys → Trigger deploy → Deploy site**.
7. Once green, open the site. You should see the dashboard with all 22 projects loaded.
8. **Site settings → Domain management**: set a unique subdomain (e.g. `mtracker.netlify.app` or a custom domain like `mtracker.yourcompany.com`). This domain is independent of Sypshield's domain.

### How the two sites stay independent on Netlify

- Each Netlify site has its own Site ID, its own build, its own env vars, and its own domain.
- They live in your Netlify account but never share environment variables, redirects, or deploys.
- A break in Sypshield's build does not affect MTracker, and vice versa.
- If you want to confirm: in Netlify, your sites list will show two distinct entries — `sypshield` and `mtracker`.

---

## Step 5 — Authentication (optional but recommended)

The RLS policies allow only authenticated users to read/write `mtracker_*` tables. To enable login:

1. In Supabase → **Authentication → Providers**, enable **Email** (and any others you want).
2. Add a basic login page to the app, or use Supabase's hosted UI. For the simplest path:
   - **Authentication → Users → Add user**: create an account.
   - Use that account to sign in via a small login form (not included by default — the app currently relies on the public anon key for read access, which won't pass RLS unless you also grant anon read permissions).
3. **Quick start without auth**: if you want anyone with the URL to read (not recommended for client data), temporarily relax RLS:

   ```sql
   create policy "mtracker_projects_anon_read" on public.mtracker_projects
     for select to anon using (true);
   -- repeat per table, only for SELECT, never for write.
   ```

A login flow can be added later — the schema and clients are already wired for it.

---

## Step 6 — Daily snapshots (for the trend chart)

The trend chart on the dashboard reads from `mtracker_daily_snapshots`. To populate it daily:

**Option A — Netlify Scheduled Functions** (easiest):
Create `netlify/functions/snapshot.ts`:

```ts
import type { Config } from "@netlify/functions";
export default async () => {
  await fetch(`${process.env.URL}/api/snapshot`, {
    method: "POST",
    headers: { Authorization: `Bearer ${process.env.SNAPSHOT_TOKEN}` },
  });
  return new Response("ok");
};
export const config: Config = { schedule: "0 18 * * *" }; // 18:00 UTC daily
```

**Option B — Supabase pg_cron**: schedule a small function that calls the route over HTTPS.

**Option C — GitHub Actions**: a daily workflow running `curl -X POST -H "Authorization: Bearer $TOKEN" https://your-site.netlify.app/api/snapshot`.

---

## Local development

```bash
cp .env.example .env.local   # fill in your real values
npm install
npm run dev
```

Then visit `http://localhost:3000`.

---

## Confirming separation from Sypshield

| Concern              | How MTracker stays separate                                       |
|----------------------|--------------------------------------------------------------------|
| Supabase tables      | All MTracker tables prefixed `mtracker_`. No FK references to any Sypshield table. |
| Supabase auth        | Optionally shares `auth.users` if you want SSO across both apps, otherwise nothing is shared. For total isolation, use a separate Supabase project. |
| Netlify              | Separate site (separate Site ID), separate build, separate env vars, separate domain. |
| GitHub               | Separate repository. |
| Anthropic            | One API key works fine; create a dedicated key for MTracker so you can track usage / rotate independently. |
| Code / runtime       | MTracker code does not import anything from Sypshield. Sypshield code does not import anything from MTracker. |

---

## Things I cannot do for you (and that you need to do)

This is a paste-and-deploy package; I generated the code and SQL but cannot reach into your accounts to provision things. You will need to:

1. Paste the SQL into Supabase yourself.
2. Push the repo to your GitHub and connect it to a new Netlify site.
3. Fill in the env vars in the Netlify UI.

Total time: ~15 minutes. If any step errors out, the most common cause is a missing env var or pasting the seed before the schema. Run the schema first, then the seed.
