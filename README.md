# D365 CRM Field Guide — Full-Stack App

A course/reference app for Microsoft Dynamics 365 CRM: 15 modules, 4 projects,
quizzes, MCQs, interview questions, a comments section per page, and an
admin-only "add topic" tool — backed by a real Cloudflare Worker + D1 database.

```
frontend/   React + Vite app        -> deploy to Cloudflare Pages
backend/    Worker + D1 database    -> deploy to Cloudflare Workers
```

I can't deploy this for you from here (no outbound network access in this
environment), but everything is ready to run — this is a normal two-part
Cloudflare deployment.

---

## Part 1 — Backend (Workers + D1)

```bash
cd backend
npm install -g wrangler        # if you don't have it already
wrangler login

wrangler d1 create d365-crm-db
# copy the printed database_id into wrangler.toml, replacing
# REPLACE_WITH_YOUR_DATABASE_ID

wrangler d1 execute d365-crm-db --remote --file=./db/schema.sql
wrangler d1 execute d365-crm-db --remote --file=./db/seed.sql

wrangler secret put ADMIN_TOKEN
# paste in your own long random string when prompted — this protects the
# "add topic" admin feature and comment moderation endpoint

wrangler deploy
```

This prints your live API URL, e.g. `https://d365-crm-api.<subdomain>.workers.dev`.

## Part 2 — Frontend (Pages)

1. Open `frontend/src/App.jsx` and set:
   ```js
   const API_BASE = "https://d365-crm-api.<subdomain>.workers.dev";
   ```
2. Build and deploy:
   ```bash
   cd frontend
   npm install
   npm run build
   ```
3. Deploy the `dist/` folder to Cloudflare Pages — either:
   - `npx wrangler pages deploy dist` (from the `frontend` folder), or
   - drag-and-drop `dist/` in the Cloudflare dashboard → Pages → Create project → Direct upload

If you skip step 1 (leave `API_BASE` blank), the app still works using its
bundled content — comments just won't persist, and the admin panel will say
so.

---

## Features

- **15 modules + 4 projects**, all with real content (objectives, topics,
  worked examples, best practices, common mistakes, quizzes, MCQs, interview
  questions)
- **Comments** — anyone can leave a comment on any module or project page
  (stored in D1, public read/write — see "Security notes" below)
- **Admin: add topic** — a hidden "Admin" link at the bottom of each module
  page lets you (with your `ADMIN_TOKEN`) append new topics to a module
  without redeploying code
- **Graceful fallback** — if the API is unreachable, the frontend serves its
  bundled copy of all content so the app never shows a broken page

## Editing content

`backend/db/content.json` is the single source of truth for all module and
project content. To change it:

```bash
cd backend/db
# edit content.json
python3 gen_seed.py               # regenerates seed.sql
wrangler d1 execute d365-crm-db --remote --file=./seed.sql
```

Then update `frontend/src/App.jsx`'s embedded `LOCAL_CONTENT` constant to
match (this is what powers the offline fallback) — or ask me to regenerate
it from the updated `content.json`.

## Security notes (read before charging money for this)

- **Comments are currently unmoderated and public** — anyone can post
  anything. There's a basic length cap but no profanity/spam filtering. Before
  putting this in front of paying users, consider adding: a moderation queue,
  rate limiting (Cloudflare has a built-in rate-limiting rule you can add in
  the dashboard, no code needed), and a report/delete flow beyond the raw
  admin DELETE endpoint already in the Worker.
- **The admin token is a single shared secret**, not per-user auth — fine for
  one or two admins, not for a team. If you need real user accounts (logins,
  roles), that's a bigger addition — say the word and I'll scope it.
- Nothing here handles payments, subscriptions, or gating content behind a
  paywall — that's a separate integration (e.g. Stripe) if monetization is
  the plan.
