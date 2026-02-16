# Step-by-step: What to do (Terminal, Netlify, Supabase)

Do these in order. Each step tells you exactly what to type and where to click.

---

## Part A: Password reset website (so "Update password" works)

### Step A1 — Build the reset page (Terminal)

1. Open **Terminal** (Mac: Spotlight → type "Terminal" → Enter; or in VS Code: **Terminal → New Terminal**).

2. Go to your project folder. Paste this and press **Enter**:

```bash
cd /Users/joeychitla/mental-performance-journal
```

3. Build the password reset page. Paste this and press **Enter**:

```bash
npm run build:reset-page
```

4. You should see: **`Done. Built password-reset-site/index.html from your .env`**  
   - If you see an error about `.env`, make sure the file exists and has `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` in it.

---

### Step A2 — Put the reset page on Netlify (browser)

1. Open your **browser** (Chrome, Safari, etc.).

2. Go to this URL (paste in the address bar and press Enter):

   **https://app.netlify.com/drop**

3. If Netlify asks you to **log in** or **sign up**, do it (free account is fine — Email or GitHub).

4. You should see a page that says something like **"Want to deploy a new site?"** with a **big dashed box** (drag-and-drop area).

5. On your Mac, open **Finder**. Go to:
   - **Users** → **joeychitla** → **mental-performance-journal**
   - You should see a folder named **`password-reset-site`**.

6. **Drag that whole folder** (`password-reset-site`) from Finder **onto the dashed box** on the Netlify page.  
   - Drag the folder that **contains** `index.html` (don’t drag just the file).

7. Netlify will upload. When it’s done, you’ll see a URL at the top, like:
   - **https://gentle-buttercream-11eb42.netlify.app**  
   (yours might be different.)

8. **Copy that full URL** (select it, Cmd+C). You’ll need it in the next steps.  
   - If you already have a Netlify site for this (e.g. gentle-buttercream-11eb42), you can use that same URL — just drag the folder again to update the site.

---

### Step A3 — Tell Supabase to use that URL (browser)

1. In your browser, go to:

   **https://supabase.com/dashboard**

2. **Log in** if you’re not already.

3. Click **your project** (the one this app uses — e.g. the one with your journal data).

4. In the **left sidebar**, click **Authentication** (key/user icon).

5. Under Authentication, click **URL Configuration**.

6. **Site URL**  
   - Set it to the **exact Netlify URL** you copied in Step A2 (e.g. `https://gentle-buttercream-11eb42.netlify.app`).  
   - No trailing slash.

7. **Redirect URLs**  
   - Click **"Add URL"** (or similar).  
   - Paste the **same** Netlify URL (no trailing slash).  
   - If that URL is already in the list, you’re good.

8. Click **Save** (bottom of the page or next to the section).

---

### Step A4 — Tell your app the reset URL (.env)

1. On your computer, open your project in **VS Code** (or any editor).

2. In the project root (`mental-performance-journal`), open the file **`.env`**.  
   - If you don’t see it, it might be hidden; in VS Code you can open it from the file list.

3. Look for a line that says **`EXPO_PUBLIC_APP_URL`**.  
   - If it exists, set it to your Netlify URL from Step A2, for example:
     ```bash
     EXPO_PUBLIC_APP_URL=https://gentle-buttercream-11eb42.netlify.app
     ```
   - If it doesn’t exist, add that line at the end of the file (use your real URL).

4. **Save** the `.env` file.

5. If your app (Expo) is running, **restart it**:  
   - In the terminal where Expo is running, press **Ctrl+C** to stop it.  
   - Then run:
     ```bash
     cd /Users/joeychitla/mental-performance-journal
     npx expo start
     ```

**Password reset is now set up.** When someone taps "Forgot password?" in the app, the email link will open your Netlify page and "Update password" will work.

---

## Part B: Delete account (so "Delete All" works in Settings)

The app calls a Supabase **Edge Function** to delete the account. You have to deploy that function once (and again if you change it).

### Step B1 — Log in to Supabase in Terminal

1. Open **Terminal** (same as before).

2. Go to your project folder (if you’re not already there):

```bash
cd /Users/joeychitla/mental-performance-journal
```

3. Run:

```bash
npx supabase login
```

4. Your **browser** will open and ask you to log in to Supabase.  
   - Log in with the **same account** that owns the Supabase project you use for this app.

5. When it says you’re logged in, you can close that browser tab and go back to the terminal.  
   - You only need to do this once (until you log out or your token expires).

---

### Step B2 — Link this folder to your Supabase project (one-time)

1. In the **same terminal**, still in the project folder, run:

```bash
npx supabase link --project-ref YOUR_PROJECT_REF
```

Replace **`YOUR_PROJECT_REF`** with your project’s reference ID.

- To find it: go to **https://supabase.com/dashboard** → click your project → look at the **URL**. It will look like:
  **https://supabase.com/dashboard/project/abcdefghijklmnop**
- The **project ref** is the last part: **`abcdefghijklmnop`** (yours will be different).

Example (use your real ref):

```bash
npx supabase link --project-ref gigdmdxzzglbcyxamllv
```

2. If it asks for a **database password**, use the password you set when you created the Supabase project.  
   - If you don’t remember it, you can reset it in Supabase Dashboard → Project Settings → Database.

3. When it says **"Linked project successfully"** (or similar), you’re done with linking.  
   - You only need to do this once per project.

---

### Step B3 — Deploy the delete-account function

1. In the **same terminal**, still in `/Users/joeychitla/mental-performance-journal`, run:

```bash
npx supabase functions deploy delete-account --no-verify-jwt
```

2. Wait for it to finish. You should see something like **"Deployed function delete-account"**.

3. If you see **"Access token not provided"**, run **Step B1** again (`npx supabase login`).

4. If you see **"Project not linked"**, run **Step B2** again with your real project ref.

**When this succeeds, the "Delete All" button in Settings will work** (after the user enters their password).

---

## Quick reference — copy/paste

| What you’re doing | Where | Command or action |
|-------------------|--------|-------------------|
| Build reset page | Terminal | `cd /Users/joeychitla/mental-performance-journal` then `npm run build:reset-page` |
| Put reset page online | Browser | Go to **https://app.netlify.com/drop** → drag folder **password-reset-site** → copy the URL |
| Allow that URL in Supabase | Browser | **https://supabase.com/dashboard** → your project → **Authentication** → **URL Configuration** → set **Site URL** and **Redirect URLs** to your Netlify URL → **Save** |
| Set reset URL in app | .env file | Add or set: `EXPO_PUBLIC_APP_URL=https://YOUR-NETLIFY-URL.netlify.app` → Save → restart Expo |
| Log in to Supabase CLI | Terminal | `npx supabase login` (browser will open) |
| Link project (one-time) | Terminal | `npx supabase link --project-ref YOUR_PROJECT_REF` |
| Deploy delete-account | Terminal | `npx supabase functions deploy delete-account --no-verify-jwt` |

---

## Troubleshooting

- **"Update password" still does nothing**  
  - Make sure you did **Step A1** (`npm run build:reset-page`) and **Step A2** (drag the **updated** `password-reset-site` folder to Netlify again).  
  - Clear the browser cache or try the reset link in a private/incognito window.

- **"Account deletion service not available" or 404**  
  - You need to complete **Part B** (login, link, deploy delete-account).

- **"Access token not provided"** when deploying  
  - Run `npx supabase login` again and finish the browser login.

- **"Project not linked"** when deploying  
  - Run `npx supabase link --project-ref YOUR_PROJECT_REF` with the correct project ref from the Supabase dashboard URL.
