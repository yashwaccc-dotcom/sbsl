# Deploy SBSL Mail Service to Vercel

1. Push the project folder to GitHub.
2. Import the repository at https://vercel.com/new.
3. Select **Vite** as the framework preset.
4. Build command: `npm run build`
5. Output directory: `dist`
6. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` under Project Settings → Environment Variables.
7. Deploy and test the production URL.

Run `npm run build` locally before deploying. The `@sbsl.ksa` suffix is an internal login identifier only, not an email domain. User provisioning, unique 4-digit IDs, and database setup are documented in `README.md` and `supabase/schema.sql`.
