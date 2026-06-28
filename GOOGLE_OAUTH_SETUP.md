# Google OAuth Setup

This connects "Continue with Google" to a real Google Cloud OAuth client. Takes about 5 minutes.

## 1. Find your Supabase callback URL first

Before touching Google Cloud, grab this from Supabase:

**Supabase Dashboard → Authentication → Providers → Google** — it shows a **Callback URL (for OAuth)** that looks like:

```
https://YOUR_PROJECT_REF.supabase.co/auth/v1/callback
```

Copy it — you'll paste it into Google Cloud in step 4.

## 2. Create a Google Cloud project (if you don't have one)

1. Go to [console.cloud.google.com](https://console.cloud.google.com).
2. Top bar → project dropdown → **New Project** → name it (e.g. `Panda AI`) → Create.

## 3. Configure the OAuth consent screen

1. Left sidebar → **APIs & Services → OAuth consent screen**.
2. User type: **External** (unless you're on Google Workspace and only want internal users) → Create.
3. Fill in:
   - App name: `Panda.ai`
   - User support email: your email
   - App logo (optional)
   - Developer contact email: your email
4. **Scopes** step: add `userinfo.email` and `userinfo.profile` (these give you the user's name, email, and avatar — exactly what `profiles.full_name` and `profiles.avatar_url` need).
5. **Test users** step: while the app is in "Testing" mode, add your own Google account here so you can log in during development.
6. Save through to the summary and finish.

## 4. Create the OAuth Client ID

1. Left sidebar → **APIs & Services → Credentials**.
2. **Create Credentials → OAuth client ID**.
3. Application type: **Web application**.
4. Name: `Panda.ai Web`.
5. **Authorized JavaScript origins**:
   - `http://localhost:3000`
   - your production domain, e.g. `https://panda.ai`
6. **Authorized redirect URIs** — paste the Supabase callback URL from step 1:
   - `https://YOUR_PROJECT_REF.supabase.co/auth/v1/callback`
7. Click **Create**. A modal shows your **Client ID** and **Client Secret** — copy both.

## 5. Paste credentials into Supabase

Back in **Supabase Dashboard → Authentication → Providers → Google**:
- Paste the **Client ID**
- Paste the **Client Secret**
- Toggle **Enabled** on
- Save

## 6. Test it

1. Run the app locally (`npm run dev`), go to `/login`.
2. Click **Continue with Google**.
3. You should see Google's real account picker / consent screen (not a mock).
4. After approving, you're redirected back through `/auth/callback` → `/dashboard`.
5. Check **Supabase → Table Editor → profiles** — a new row should exist with `provider = 'google'` and `avatar_url` populated from your Google profile photo.

## Moving to production

While the OAuth consent screen is in **Testing** mode, only the test users you explicitly added can log in — everyone else gets blocked by Google. Before launch:

**OAuth consent screen → Publish App**. For consumer-facing scopes like `userinfo.email`/`userinfo.profile`, Google typically approves this quickly; sensitive/restricted scopes require a longer verification review (not needed for this app, since we only request basic profile info).

## Troubleshooting

| Error | Cause |
|---|---|
| `redirect_uri_mismatch` | The Supabase callback URL in Google Cloud doesn't exactly match (check for trailing slashes, http vs https). |
| Stuck on Google's "app not verified" screen | Expected in Testing mode for non-test-user accounts — add the account as a test user, or publish the app. |
| Redirects back to `/login?error=...` | Check Supabase logs (**Logs → Auth Logs**) for the underlying GoTrue error. |
