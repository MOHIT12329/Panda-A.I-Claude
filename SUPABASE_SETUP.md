# Supabase Setup

## 1. Create a project

1. Go to [supabase.com](https://supabase.com) → **New project**.
2. Choose an organization, name it (e.g. `panda-ai`), set a strong database password (save it somewhere safe — you won't see it again), pick a region close to your users.
3. Wait ~2 minutes for provisioning.

## 2. Run the database schema

1. In the Supabase dashboard, open **SQL Editor** → **New query**.
2. Open `supabase/schema.sql` from this project, copy the entire contents, paste into the editor.
3. Click **Run**.

This creates:
- `public.profiles` — one row per user, holding full name, email, avatar URL, login provider, account creation date, and last login date.
- Row Level Security policies so users can only read/update their own profile.
- A trigger that auto-creates a profile row the moment a new user signs up (email or Google).
- A trigger that updates `last_login_at` on every sign-in.

Verify it worked: **Table Editor** → you should see a `profiles` table.

## 3. Get your API keys

**Project Settings → API**:
- `Project URL` → goes in `NEXT_PUBLIC_SUPABASE_URL`
- `anon` `public` key → goes in `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `service_role` `secret` key → goes in `SUPABASE_SERVICE_ROLE_KEY` (only needed if you later add server-side admin scripts — not used by the app's normal flows)

Paste these into `.env.local` (copy `.env.example` first).

## 4. Configure email templates (optional but recommended)

**Authentication → Email Templates**. Supabase's default templates work out of the box for:
- Confirm signup
- Reset password

You can customize the subject/body to match Panda.ai's branding. The `{{ .ConfirmationURL }}` variable is what carries the user to `/auth/callback`.

## 5. Configure redirect URLs

**Authentication → URL Configuration**:
- **Site URL**: `http://localhost:3000` for local dev (change to your real domain in production)
- **Redirect URLs**: add `http://localhost:3000/auth/callback` (and your production equivalent, e.g. `https://panda.ai/auth/callback`)

Without this, Supabase will reject the redirect after email confirmation, password reset, and Google OAuth.

## 6. Enable Google as an auth provider

**Authentication → Providers → Google** → toggle **Enable**. You'll need a Client ID and Client Secret from Google Cloud — see `GOOGLE_OAUTH_SETUP.md` for that part, then come back and paste them here.

## 7. (Production) Configure a custom SMTP provider

Supabase's built-in email sending is intended for development and has a low rate limit (a few emails/hour). Before going live:

**Project Settings → Auth → SMTP Settings** → enable custom SMTP and connect a provider like Resend, Postmark, or SendGrid. This affects verification emails and password reset emails — both required by this spec.

## 8. Test it

With `.env.local` filled in and `npm run dev` running:
1. Go to `/signup`, create an account with email/password → check your inbox for the verification email.
2. Click the link → should land on `/dashboard`.
3. Check **Table Editor → profiles** in Supabase — you should see your new row with `provider = 'email'`.
