# Cloudflare migration

The app is moving from Vercel + Supabase to a Cloudflare-native stack. This branch holds the
Workers hosting scaffold; the remaining pieces are blocked on Cloudflare credentials and the
production database connection string (see "Required secrets" below).

## Done

- Cloudflare Workers hosting via OpenNext (`wrangler.jsonc`, `open-next.config.ts`).
- Next.js upgraded to 16.4.5 — the minimum version supported by `@opennextjs/cloudflare`.
- Scripts: `npm run cf:build`, `npm run cf:preview`, `npm run cf:deploy`.

## Still to do

1. **Database → D1.** Prisma's `String[]` columns (`User.subjects`, `TutorProfile.courseCodes`)
   and the `has` filters in `src/app/tutors/page.tsx` must become JSON/relations because D1 is
   SQLite. Export Supabase data and import it into D1.
2. **Realtime → Durable Objects.** Four Supabase Realtime channels must be replaced:
   `src/components/session/WebRtcVideoCall.tsx`, `RealtimeWhiteboard.tsx`,
   `CollaborativeCodeEditor.tsx`, `LiveRoom.tsx`.
3. **Email.** `src/lib/mailer.ts` uses Gmail SMTP via nodemailer, which cannot run on Workers.
   Replace it with an HTTP email API (Resend).
4. **Cutover.** Point DNS at the Worker, set Clerk's production keys and the D1 binding, then
   remove the Vercel deployment.

## Required secrets

Add these from the app's Secrets page before the cutover:

- `CLOUDFLARE_API_TOKEN` — Workers Scripts:Edit, D1:Edit, R2:Edit, Account Settings:Read.
- `CLOUDFLARE_ACCOUNT_ID` — Workers & Pages sidebar.
- `DATABASE_URL` — Supabase direct connection string, for the one-time data export.
- `RESEND_API_KEY` — replaces Gmail SMTP.

## Local development

Unchanged: `docker compose -f docker-compose.base44.yml up -d` runs Next.js against the local
Postgres service.
