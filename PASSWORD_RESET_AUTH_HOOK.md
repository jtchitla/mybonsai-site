# Password Reset via Send Email Auth Hook (Resend)

The app uses Supabase’s **Send Email** Auth Hook so password reset emails are sent by **Resend** instead of Supabase’s built-in email (which can fail with “Error sending recovery email” on the free tier).

Follow these steps once to fix the persistent “Error sending recovery email” message.

---

## 1. Deploy the `send-email` Edge Function

From the project root:

```bash
npx supabase functions deploy send-email --no-verify-jwt
```

(Or use the deploy script; see step 4.)

---

## 2. Set Edge Function secrets

You need:

- **RESEND_API_KEY** – from [Resend](https://resend.com) (e.g. `re_...`).
- **SEND_EMAIL_HOOK_SECRET** – from the Supabase Dashboard when you create the Send Email hook (step 3). It looks like `v1,whsec_<base64>`.

Set them:

```bash
npx supabase secrets set RESEND_API_KEY="re_your_key" SEND_EMAIL_HOOK_SECRET="v1,whsec_xxx"
```

Optional (for “From” address):

```bash
npx supabase secrets set RESEND_FROM="MyBonsai <onboarding@resend.dev>"
```

---

## 3. Create the Send Email hook in Supabase Dashboard

1. Open your project: **Supabase Dashboard** → your project.
2. Go to **Authentication** → **Hooks**.
3. Under **Send Email**, click **Create a new hook** (or **Enable**).
4. **HTTP Endpoint**: set the URL of your `send-email` function:
   - `https://<project-ref>.supabase.co/functions/v1/send-email`
   - Replace `<project-ref>` with your project reference (from Project Settings → General).
5. Click **Generate secret** and **copy the secret** (format `v1,whsec_...`). Use this as `SEND_EMAIL_HOOK_SECRET` in step 2.
6. Save the hook.

**Important:** Email provider must be enabled so the hook is used:

- **Authentication** → **Providers** → **Email** → ensure **Enable Email provider** is ON.

---

## 4. (Optional) Use the deploy script

To deploy both `send-email` and other functions and set Resend + hook secret in one go:

```bash
# Set hook secret from Dashboard (Auth → Hooks → Send Email → Generate secret)
export SEND_EMAIL_HOOK_SECRET="v1,whsec_xxx"
export RESEND_API_KEY="re_xxx"

./scripts/deploy-password-reset.sh
```

Ensure the script deploys `send-email` and sets `SEND_EMAIL_HOOK_SECRET` (see script contents).

---

## 5. Redirect URL for the reset link

In **Authentication** → **URL Configuration**:

- **Site URL**: your app URL (e.g. `https://your-app.netlify.app` or Expo app URL).
- **Redirect URLs**: add the exact URL where users land after clicking the reset link (e.g. `https://your-app.netlify.app/reset-password`).

The `send-email` function uses Supabase’s `redirect_to` from the hook payload when building the reset link.

---

## 6. Test

1. In the app: **Settings** → **Account**.
2. Enter your email, tap **Forgot password?**.
3. You should see: “Check your email for a link to reset your password…”
4. Check inbox (and spam) for the email from Resend.

If you still see “Error sending recovery email”:

- Confirm the Send Email hook is **enabled** and the URL is exactly `https://<project-ref>.supabase.co/functions/v1/send-email`.
- Confirm **Email** provider is **enabled** under Auth → Providers.
- Confirm `SEND_EMAIL_HOOK_SECRET` matches the secret shown in the hook (copy again from Dashboard and run `supabase secrets set SEND_EMAIL_HOOK_SECRET="v1,whsec_..."` then redeploy).
- Check **Edge Function logs** in the Dashboard for `send-email` (e.g. verify errors, Resend errors).

---

## Summary

| Step | What |
|------|------|
| 1 | Deploy `send-email`: `npx supabase functions deploy send-email --no-verify-jwt` |
| 2 | Set secrets: `RESEND_API_KEY`, `SEND_EMAIL_HOOK_SECRET` (from Dashboard) |
| 3 | Auth → Hooks → Send Email: set URL, generate secret, save; ensure Email provider enabled |
| 4 | Optional: use `./scripts/deploy-password-reset.sh` with env vars |
| 5 | Auth → URL Configuration: set Site URL and Redirect URLs |
| 6 | Test Forgot password? in the app |
