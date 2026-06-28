# Panda.ai — Authentication System

A complete, production-ready authentication system built with **Next.js 14 (App Router)** and **Supabase Auth**. No mock data, no fake sessions — every flow below talks to a real Supabase backend.

---

## What's included

| Requirement | Implementation |
|---|---|
| Email + password signup | `app/signup/page.tsx` → `supabase.auth.signUp()` |
| Email + password login | `app/login/LoginForm.tsx` → `supabase.auth.signInWithPassword()` |
| Google OAuth login | `signInWithOAuth({ provider: 'google' })` + `app/auth/callback/route.ts` |
| Persistent sessions | Supabase JWT session in HTTP-only cookies, refreshed by `middleware.ts` |
| Logout | `app/auth/signout/route.ts` (server-side `signOut()`) |
| Users table | `supabase/schema.sql` — `public.profiles`, synced from `auth.users` via trigger |
| Forgot password | `app/forgot-password/page.tsx` → `resetPasswordForEmail()` |
| Password reset | `app/reset-password/page.tsx` → `updateUser({ password })` |
| Password hashing | Handled entirely by Supabase Auth (bcrypt), never touched by app code |
| Protected routes | `middleware.ts` blocks `/dashboard` for unauthenticated requests |
| Dashboard | `app/dashboard/page.tsx` — real Server Component reading the live session |
| Validation | `lib/validation.ts` — email format + 5-point password strength |
| Error handling | `lib/auth-errors.ts` maps raw Supabase errors to user-facing copy |

---

## Architecture

```
panda-ai/
├── app/
│   ├── login/             Login page (email/password + Google)
│   ├── signup/             Signup page (validation, strength meter, verification email)
│   ├── forgot-password/    Request password reset email
│   ├── reset-password/     Set new password (after clicking email link)
│   ├── dashboard/          Protected page — real user + profile data
│   ├── auth/
│   │   ├── callback/       Exchanges OAuth/email code for a session (server route)
│   │   └── signout/        Clears session server-side
│   ├── components/         Shared BackgroundFX + icons
│   ├── layout.tsx
│   └── globals.css
├── lib/
│   ├── supabase/
│   │   ├── client.ts        Browser Supabase client
│   │   ├── server.ts        Server Component / Route Handler client
│   │   └── middleware.ts    Session refresh helper
│   ├── validation.ts       Email + password strength checks
│   └── auth-errors.ts      Friendly error message mapping
├── middleware.ts           Route protection (runs on every request)
├── supabase/
│   └── schema.sql           Database schema — run this in Supabase first
├── .env.example
└── package.json
```

### Why Supabase Auth instead of hand-rolled auth?

Supabase Auth (built on GoTrue) already correctly implements the hardest parts of this spec:
- Passwords are hashed with bcrypt server-side — this app never sees or stores a raw or weakly-hashed password.
- Sessions are real JWTs (access token + refresh token), stored in HTTP-only cookies via `@supabase/ssr`, not localStorage.
- Google OAuth uses Supabase's hosted OAuth flow — Google credentials are configured once in the Supabase dashboard, not handled manually in this codebase.
- Email sending (verification + password reset) is handled by Supabase's built-in email service (swappable for a custom SMTP provider — see setup guide).

Re-implementing any of this by hand would mean re-implementing bcrypt, JWT signing, refresh-token rotation, and a transactional email service — all places where a custom implementation is far more likely to introduce a real vulnerability. This is also why production apps overwhelmingly use a managed auth provider rather than rolling their own.

---

## Quickstart

1. **Set up Supabase** — follow `SUPABASE_SETUP.md`.
2. **Set up Google OAuth** — follow `GOOGLE_OAUTH_SETUP.md`.
3. Copy `.env.example` to `.env.local` and fill in your real keys.
4. Install and run:

```bash
npm install
npm run dev
```

5. Visit `http://localhost:3000` → redirects to `/login`.

---

## Security notes

- `SUPABASE_SERVICE_ROLE_KEY` is never imported into any client-facing file — only the anon key (which is safe to expose, because Row Level Security enforces access control) is used in `lib/supabase/client.ts`.
- `app/dashboard/page.tsx` calls `supabase.auth.getUser()`, **not** `getSession()`. `getUser()` re-validates the JWT against Supabase's servers on every load; `getSession()` only reads the local cookie and can be spoofed if a cookie were ever forged client-side. Always use `getUser()` to gate access on the server.
- `middleware.ts` is defense-in-depth, not the only gate — `dashboard/page.tsx` independently checks for a user and redirects if missing, in case middleware is ever bypassed or misconfigured.
- Row Level Security on `public.profiles` means even with the anon key, a user can only ever read/update their own row — verified in `supabase/schema.sql`.
- `forgot-password` always shows the same "check your email" success state whether or not the email exists, to prevent account enumeration.

---

## Production checklist

- [ ] Set `NEXT_PUBLIC_SITE_URL` to your real domain.
- [ ] Add your production domain to Supabase → Authentication → URL Configuration → Redirect URLs.
- [ ] Add your production domain to the Google Cloud OAuth Client's Authorized redirect URIs.
- [ ] Configure a custom SMTP provider in Supabase (the built-in email service is rate-limited and meant for development — see `SUPABASE_SETUP.md`).
- [ ] Review Supabase's rate limits on auth endpoints for your expected signup volume.
- [ ] Rotate the service role key if it's ever exposed.
