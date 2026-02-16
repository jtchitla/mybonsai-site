# Password reset with Resend (recommended)

This setup sends password reset emails via **Resend** instead of Supabase's built-in email, so you avoid Supabase's limits (e.g. "authorized addresses only", rate limits).

## What you need

1. A free [Resend](https://resend.com) account and an API key.
2. Your Netlify reset page URL (e.g. `https://gentle-buttercream-11eb42.netlify.app`).
3. Supabase project with the `send-password-reset` Edge Function deployed.

---

## Step 1: Get a Resend API key

1. Go to [resend.com](https://resend.com) and sign up (free).
2. In the dashboard, go to **API Keys** and create a new key.
3. Copy the key (starts with `re_`). You'll add it in Step 3.

---

## Step 2: Deploy the Edge Function

From your project folder:

```bash
cd /Users/joeychitla/mental-performance-journal
npx supabase functions deploy send-password-reset
```

(If you use a linked project: `npx supabase functions deploy send-password-reset --project-ref YOUR_REF`.)

---

## Step 3: Add secrets in Supabase

1. Open [Supabase Dashboard](https://supabase.com/dashboard) → your project.
2. Go to **Edge Functions** in the left sidebar.
3. Click **send-password-reset** (or open it from the list).
4. Open **Secrets** (or **Function secrets**).
5. Add:
   - **RESEND_API_KEY** = your Resend API key from Step 1.
   - **SITE_URL** = your Netlify reset page URL (e.g. `https://gentle-buttercream-11eb42.netlify.app`), no trailing slash.
6. Save.

---

## Step 4: Test

1. In the app: **Settings → Account** → enter your email → tap **Forgot password?**
2. You should see: "Check your email for the reset link..."
3. Check your inbox (and spam) for the email from Resend.
4. Click the link and set a new password on your Netlify reset page.

---

## Optional: custom "From" address

By default the function sends from `MyBonsai <onboarding@resend.dev>` (Resend's test sender). To use your own domain:

1. In Resend, add and verify your domain.
2. In Supabase Edge Function secrets, add **RESEND_FROM** = `Your App <noreply@yourdomain.com>`.

---

## Summary

| Step | Action |
|------|--------|
| 1 | Get API key from resend.com |
| 2 | `npx supabase functions deploy send-password-reset` |
| 3 | In Supabase → Edge Functions → send-password-reset → Secrets: add RESEND_API_KEY and SITE_URL |
| 4 | Test Forgot password? in the app |

After this, the app uses the Edge Function to send reset emails via Resend and no longer depends on Supabase's built-in email.
