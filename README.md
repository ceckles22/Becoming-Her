# Becoming Her

A private family growth app: **Faith • Confidence • Growth • Purpose**.

## Architecture
- Static front end hosted with GitHub Pages.
- Supabase Auth for individual email/password accounts.
- Supabase Postgres with Row Level Security on every user-data table.
- Journal entries, saved items, daily check-ins, study progress, and profiles are scoped to the authenticated user's UUID.
- No profile chooser, shared journal, public profile, comments, or social feed.

## Privacy setup
The app has no public account-creation flow. Create/invite the three intended accounts from Supabase Dashboard → Authentication → Users. Do not share passwords. Configure the Supabase Auth Site URL and allowed redirect URL for the GitHub Pages address after deployment. Keep email confirmation enabled.

The Supabase publishable key in app.js is designed for public clients. Never add a secret/service-role key to this repository. RLS is the actual data boundary; UI hiding is not security.

## Deploy
The included GitHub Actions workflow publishes the repository root to GitHub Pages on pushes to main. In GitHub repository Settings → Pages, select **GitHub Actions** as the build and deployment source if it is not already selected.


Deployment check: GitHub Pages is configured to deploy from GitHub Actions.
