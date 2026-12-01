# Recalro

Recalro is a responsive learning workspace built with semantic HTML, CSS and vanilla JavaScript. Learners can create subjects and study materials, review flashcards, track learning activity, and use the AI Tutor.

## Run locally

1. Install Node.js 20.12 or newer.
2. Copy `.env.example` to `.env` in the project root and configure the required services below.
3. Run `npm run dev` from the project root, then open `http://localhost:8000` in your browser.

The project has no frontend build step. Opening `index.html` directly does not provide the server APIs required for authentication and AI features.

## Features

- Supabase email/password sign-up, sign-in, password reset, profile storage and learner-state sync.
- Subjects, study materials, flashcards, summaries, quick practice and exam simulation.
- Spaced-repetition reviews, readiness insights, community pages, challenges and rewards.
- AI Tutor, voice and file-analysis APIs served by the included Node.js server.
- Responsive layout, light/dark/system themes and a first-run workspace ready for a learner's own subjects.

The marketing landing page includes its interactive flashcard preview, product tour, scroll story and feature demos. Activity in those previews is not saved to a learner account.

Study groups and learner progress are private to the signed-in learner. Study goals sync to the learner's account and are cached locally; shared membership, peer collaboration, shared leaderboards and league payouts are not available yet. Analytics and rewards use the learner's recorded activity.

## Supabase and AI setup

The OpenAI API key is read only by the server. Never add it to browser JavaScript or commit it to source control.

1. Set `OPENAI_API_KEY` in `.env`.
2. Set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`. `SUPABASE_ANON_KEY` is also accepted for older projects. Do not use a Supabase secret/service-role key in the browser config.
3. In Supabase, enable email/password sign-up with email confirmations. Add `http://localhost:8000/**` to the Auth redirect URL allowlist for local development; set the production Site URL and add its exact redirect URL before deploying.
4. Apply `supabase/migrations/0001_profiles_and_learning_state.sql`, then `0002_usernames.sql`, then `0003_ai_daily_usage.sql` in the Supabase SQL Editor. AI endpoints remain unavailable until the quota migration is installed.
5. Run `npm run dev`.

Migration `0003` starts with per-account daily caps of 50 tutor requests, 10 voice sessions, 20 transcriptions and 60 speech requests, resetting at 00:00 UTC. Change the function's limits before applying it if these launch caps do not fit your expected usage.

New sign-ups create a Supabase account. Supabase sends its configured confirmation link to the learner's email; after confirmation, the learner can sign in. The application does not provide a demo or arbitrary-credential sign-in path.

Signed-in learner state is synced to `public.user_app_state`; profile and onboarding data are stored in `public.profiles`. Browser local storage is used as the offline cache. Existing local learner state is not cleared by the launch cleanup.

The AI Tutor and related server endpoints require a valid Supabase access token and a working OpenAI configuration. The OpenAI key must remain server-side. The app loads `supabase-js` v2 from jsDelivr only when Supabase is configured.

Set `SUPABASE_SERVICE_ROLE_KEY` only in the server environment to enable account deletion. It is never used in the browser. Optional model overrides: `OPENAI_TUTOR_MODEL` (default `gpt-4.1-mini`), `OPENAI_TRANSCRIBE_MODEL` (default `gpt-4o-mini-transcribe`) and `OPENAI_TTS_MODEL` (default `gpt-4o-mini-tts`). Attachments and recorded audio are limited to 3 MiB so Base64 requests fit under Vercel's standard function body limit. DOCX extraction reads the main document body; complex layout, headers, footers and embedded images may not be preserved.

Tutor requests keep the latest conversation turns and at most two older turns relevant to the new question. TXT, Markdown and DOCX uploads send a small set of relevant excerpts; PDFs and images are still sent as full attachments. Short learning modes use lower output limits, with one higher-limit retry if the model reports a truncated answer. Usage counters are written to server logs without prompts or transcripts; Realtime voice totals are reported after five replies or when the voice session ends.

## Vercel production setup

- Set the Vercel Root Directory to this repository root. There is no frontend build step; keep the Build Command and Output Directory unset, and keep the `api/` directory included so Vercel creates the Node functions.
- Add `OPENAI_API_KEY`, `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` as server environment variables for Production. Add `SUPABASE_SERVICE_ROLE_KEY` as a server Secret for Production to enable account deletion; never expose it in browser code. For Preview, use a separate test Supabase project and its own server keys rather than production credentials. Add model overrides only when needed.
- Apply migrations `0001`, `0002` and `0003` to the hosted Supabase project. The Vercel function checks the daily quota through migration `0003` and fails closed if the migration is missing.
- In the hosted Supabase Auth settings, set the Site URL to `https://recalro.vercel.app` and allow `https://recalro.vercel.app/**` as a redirect. `supabase/config.toml` is for local Supabase CLI configuration; changing it does not update the hosted project's dashboard settings.
- Configure a custom SMTP provider for production confirmation and password-reset email. Test the complete email confirmation and password reset flow with a production deployment before inviting learners.
- Before launch, sign up a test account, confirm the email, sign in, add a subject, save progress, try an AI feature, export data, and delete that test account. Review Vercel function logs and Supabase Auth settings after the flow.

## Project structure

- `index.html`, `marketing.css`, `auth.css` — landing page, authentication views and shared styling.
- `app/` — signed-in workspace, local learner state, UI pages, Supabase client and cloud sync.
- `auth/` — sign-up wizard, form components and option data.
- `marketing/` — landing-page navigation, motion, story and feature-demo components.
- `server.js` — static server and authenticated API routes for AI-related features.
- `supabase/migrations/` — profile, learner-state and username tables with row-level security policies.
- `assets/` — local brand assets and favicon.

Run `npm run check` for the project's server and entry-point JavaScript syntax checks.
