# Structure Valuation Management System

React + Vite + Supabase + ExcelJS. The Excel export uses the included `public/template.xlsx` workbook template.

## GitHub Pages deployment (configured for your Supabase project)

1. Extract this ZIP file.
2. Create a **public** GitHub repository. Use the repository name `structure-valuation-app` if you want the URL shown below.
3. Upload **all files and folders inside** the extracted folder to the repository root. Include the hidden `.github` folder. Do not upload `node_modules` or a real `.env` file.
4. In GitHub, open **Settings → Pages** and set **Source** to **GitHub Actions**.
5. Open **Actions**. The workflow deploys automatically after the files are committed to the `main` branch. If it does not start, open the workflow and choose **Run workflow**.
6. When the workflow succeeds, the site URL is `https://<your-github-username>.github.io/<repository-name>/`.

The GitHub Actions workflow already contains this project's Supabase Project URL and **publishable** key, so you do not need to create GitHub Actions secrets for these two public client settings. A Supabase publishable key is intended for browser use; database access must still be protected by Row Level Security (RLS).

## Required one-time Supabase setup

1. Open the Supabase project used by this app.
2. Go to **SQL Editor** and run the complete `supabase/schema.sql` file.
3. In **Authentication → Users**, create your login user with an email and password. This app has no sign-up screen.
4. In **Authentication → Providers → Email**, turn off public user sign-ups if only invited users should access the app.
5. Confirm the `valuations` and `app_settings` tables have RLS enabled and the `photos` private storage bucket/policy exists. Do not disable RLS.

## Run locally (optional)

1. Copy `.env.example` to `.env`.
2. Run `npm install`.
3. Run `npm run dev`.

`.env` is ignored by Git and should not be uploaded.

## Valuation rules

11 Amount = Volume × Rate · 12 Electrification 15% · 14 Total = 11+12+13 · 15 Salvage 6% PUCCA / 4.01% SEMI PUCCA · 17 Net = 14+15+16 · 18 Say = rounded Net.

Template cell addresses are in `src/cellmap.json`. Settings can be adjusted in the app.

## Photos and Excel

Structure photos and property photos are stored in the private Supabase Storage bucket `photos`. Photos are resized before upload. Excel export downloads a workbook based on the included template.
