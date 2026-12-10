# Growth Media CRM

**Growth Media CRM** is a WhatsApp CRM built on Next.js 16 and Supabase — featuring a shared team inbox, contacts, sales pipelines, broadcasts, visual conversation flows, automations, and an optional BYOK AI reply assistant.

## Key Features

- **Shared Team Inbox** — Real-time WhatsApp messaging with media, voice notes, reactions, quick replies, and multi-agent presence.
- **Contacts & Pipelines** — Contact profiles, tags, custom deal stages, and pipeline tracking.
- **Broadcasts & Templates** — Meta-approved template syncing, CSV audience targeting, and delivery status tracking.
- **Automations & Visual Flows** — No-code keyword/event triggers, wait steps, and interactive message flows.
- **AI Assistant (BYOK)** — Bring your own OpenAI, Anthropic, or OpenAI-compatible API key for inbox drafts, auto-replies, and a knowledge base.
- **Public API & Webhooks** — REST API (`/api/v1`) with scoped API keys and signed webhook deliveries.

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4
- **Database & Auth:** Supabase (PostgreSQL, Auth, Storage, Realtime)
- **Messaging:** Meta WhatsApp Cloud API

## Deploying to Vercel + Supabase

### 1. Set up Supabase
1. Create a new Supabase project.
2. Apply all SQL migrations in `supabase/migrations/` (`001_initial_schema.sql` through `069_private_storage_buckets.sql`) via the Supabase CLI (`supabase db push`) or the Supabase SQL Editor in order.
3. In **Supabase Dashboard → Authentication → URL Configuration**, set your **Site URL** and add your Vercel domain (e.g., `https://your-app.vercel.app/**`) to **Redirect URLs**.

### 2. Configure Vercel Environment Variables
When importing the repository on Vercel, set these required environment variables (see `.env.example` for full details):

- `NEXT_PUBLIC_SUPABASE_URL` — Supabase Project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` — Supabase anon/public key
- `SUPABASE_SERVICE_ROLE_KEY` — Supabase service role key (server-side only)
- `ENCRYPTION_KEY` — 64-character hex string (32 bytes) for encrypting WhatsApp & AI keys (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`)
- `META_APP_SECRET` — Meta App Secret for verifying inbound WhatsApp webhook signatures
- `NEXT_PUBLIC_SITE_URL` — Your canonical Vercel URL (e.g., `https://your-app.vercel.app`)

Optional variables:
- `AUTOMATION_CRON_SECRET` — Required if using Wait steps in automations with scheduled `/api/automations/cron` and `/api/flows/cron` calls.
- `META_APP_ID` — Required if submitting message templates with `IMAGE` headers.

### 3. Connect WhatsApp Cloud API
After deploying, configure your Meta App webhook URL to point to:
`https://your-app.vercel.app/api/whatsapp/webhook`

## Local Development

```bash
cp .env.example .env.local
# Fill in your Supabase and Meta credentials in .env.local
npm install
npm run dev
```

## License

MIT — see [LICENSE](./LICENSE).
