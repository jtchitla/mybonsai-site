# Delete account and reusing the same email

## If "An account with this email already exists" after you deleted

The **delete-account** Edge Function must be deployed for "Delete account" in the app to actually remove your user from Supabase. If it wasn’t deployed, the user still exists.

**To use the same email again right now:**

Supabase blocks "Delete user" in the Dashboard if the user has rows in `journal_entries` (foreign key). Delete that data first, then the user.

1. Open [Supabase Dashboard](https://supabase.com/dashboard) → your project.
2. Go to **SQL Editor** and run this (replace the email with the one you want to free):

```sql
-- Delete journal entries for this user so the auth user can be deleted
DELETE FROM public.journal_entries
WHERE user_id IN (SELECT id FROM auth.users WHERE email = 'jtchitla@gmail.com');
```

3. Click **Run**. Then go to **Authentication** → **Users**.
4. Find the user (e.g. `jtchitla@gmail.com`), open the **⋮** menu → **Delete user** and confirm.
5. In the app, go to **Create your account** and sign up with that email again.

---

## Deploy delete-account so app "Delete account" works

If you haven’t deployed the **delete-account** function, in-app "Delete account" will show an error and won’t remove the user.

From the project folder (and with Supabase CLI logged in):

```bash
npx supabase functions deploy delete-account
```

Or run your full deploy script (it now deploys both `send-password-reset` and `delete-account`).

After that, when users tap **Delete account** in Settings and confirm, their auth user and journal data are removed from Supabase.
