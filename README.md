# SBSL Mail Service

Internal team messaging workspace built with React, TypeScript, Vite, Supabase and Lucide SVG icons. `@sbsl.ksa` is an internal Supabase Auth identifier only; it is not an internet email domain and messages are delivered only inside this application.

## Implemented in this package
- Responsive pastel workspace UI with SVG icons (no emoji icons)
- Supabase password sign-in using `username@sbsl.ksa`
- Internal message creation through a database RPC addressed by unique 4-digit user ID
- Inbox data loading from Supabase, mark-as-read updates and realtime recipient refresh
- Meetings loaded from Supabase and meeting creation
- Profile area for storage display, theme selection, dark appearance and notification/read-receipt preferences UI
- Admin dashboard view and schema/Edge Function foundation
- Supabase RLS schema and private attachment bucket definition
- Vercel SPA rewrite configuration

## Requirements
- Node.js 20 or newer
- A Supabase project
- Supabase Auth user accounts provisioned by an administrator. The internal `username@sbsl.ksa` identifier is not a deliverable email address; do not rely on email-based verification or recovery for it.

## Configure
The supplied `.env.local` and `.env.example` are prefilled with your Supabase project URL and publishable key. Keep `.env.local` on your own machine and do not commit it to GitHub. If needed, copy `.env.example` to `.env.local`:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
```

Never put the Supabase `service_role` key in Vite environment variables or browser code.

## Database
Run the complete `supabase/schema.sql` in Supabase Dashboard → SQL Editor. This includes tables, RLS, the `send_internal_message` RPC, and the private `mail-attachments` bucket.

Create the first auth user through a trusted admin provisioning flow with:
- Auth email: `admin@sbsl.ksa`
- User metadata: `{ "username": "admin", "display_name": "SBSL Administrator" }`

Then promote the profile in SQL:

```sql
update public.profiles set role='admin' where username='admin';
```

For subsequent users, use the included `admin-create-user` Edge Function from an authenticated administrator session. Do not enable public signup with arbitrary internal IDs.

## Run and build

```bash
npm install
npm run dev
npm run build
npm run preview
```

## Deploy to Vercel
1. Push this project folder to a private GitHub repository.
2. Import it at https://vercel.com/new.
3. Framework preset: Vite; build command `npm run build`; output directory `dist`.
4. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel Project Settings → Environment Variables.
5. Deploy.

## Important scope and production checklist
This is an internal messaging app, not SMTP/IMAP email hosting. It does not send to or receive from public email addresses. `@sbsl.ksa` is never a deliverable address. The present UI still has areas requiring completion before production: full user provisioning UX, robust account recovery, attachment upload/download flow, authoritative storage quota reconciliation, fully editable meeting invitations, complete admin CRUD, and automated security/accessibility tests. Profile storage figures should not be treated as authoritative until storage object accounting is connected. Review all RLS policies and test with separate normal/admin accounts before inviting users.
