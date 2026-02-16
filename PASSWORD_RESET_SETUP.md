# Password reset — exact steps

**For a full step-by-step (Terminal, Netlify, Supabase, delete-account deploy), see [DEPLOY_CHECKLIST.md](./DEPLOY_CHECKLIST.md).**

Do these in order. Copy-paste what’s in the boxes.

---

## Step 1: Terminal (on your computer)

1. Open **Terminal** (or VS Code’s terminal).
2. Go to your project folder. If you’re not there yet, run:

```bash
cd /Users/joeychitla/mental-performance-journal
```

3. Run this **exact** command (copy the whole line, paste in terminal, press Enter):

```bash
npm run build:reset-page
```

4. You should see: `Done. Built password-reset-site/index.html from your .env`  
   If you see an error about `.env`, make sure your project has a `.env` file with `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY`.

---

## Step 2: Netlify (put the reset page online)

1. In your project folder, confirm the folder **`password-reset-site`** exists and that **`password-reset-site/index.html`** exists (created in Step 1).

2. Open your **browser** and go to this URL (paste it in the address bar):

```
https://app.netlify.com/drop
```

3. If Netlify asks you to sign up or log in:
   - Click **Sign up** (or **Log in** if you have an account).
   - You can sign up with **Email** or **GitHub** — free.

4. You should see a page that says something like **“Want to deploy a new site?”** with a **dashed box** (drag and drop area).

5. On your computer, open **Finder** (Mac) or **File Explorer** (Windows) and go to:
   - **Mac:** `Users` → `joeychitla` → `mental-performance-journal` → **`password-reset-site`**
   - **Windows:** Your user folder → `mental-performance-journal` → **`password-reset-site`**

6. **Drag the whole folder** `password-reset-site` from Finder/File Explorer **onto the dashed box** on the Netlify page. (Drag the folder that **contains** `index.html`.)

7. Netlify will upload and then show a URL at the top, like:
   - `https://random-words-12345.netlify.app`
   **Copy that full URL** (click it or select it and copy). You will paste it in Step 3 and Step 4.

8. Write it down or keep it in a note — you need it twice more.

---

## Step 3: Supabase (allow that URL for password reset)

**You must set both Site URL and Redirect URLs**, or you’ll get “Error sending recovery email”.

1. Open your browser and go to:

```
https://supabase.com/dashboard
```

2. **Log in** if you’re not already.

3. Click **your project** (the one you use for this app — e.g. the one with your journal data).

4. In the **left sidebar**, click **Authentication** (the key/user icon).

5. In the Authentication sub-menu, click **URL Configuration**.

6. **Site URL** (at the top): Change it from `http://localhost:3000` to **the exact Netlify URL** from Step 2 (e.g. `https://random-words-12345.netlify.app`). No trailing slash.

7. **Redirect URLs** (further down):

   Click **Add URL**, then paste the same Netlify URL (no trailing slash).

8. Click **Save** (bottom of the page or next to Redirect URLs).

---

## Step 4: Your app’s .env file

1. On your computer, open your **project folder**:  
   `mental-performance-journal`

2. Open the file **`.env`** in a text editor (VS Code, Notepad, etc.).  
   If you don’t see `.env`, it may be hidden; in VS Code you can open it from the file list.

3. Go to the **end** of the file (after the last line).

4. Add a **new line** with this (replace the URL with **your** Netlify URL from Step 2):

```
EXPO_PUBLIC_APP_URL=https://YOUR-NETLIFY-URL-HERE.netlify.app
```

Example — if your Netlify URL was `https://happy-panda-abc12.netlify.app`, you would add:

```
EXPO_PUBLIC_APP_URL=https://happy-panda-abc12.netlify.app
```

5. **Save** the `.env` file.

6. **Restart your app:**
   - Stop the current dev server (in the terminal where Expo is running, press **Ctrl+C**).
   - Start it again by pasting this in the terminal and pressing Enter:

```bash
npx expo start
```

---

## You’re done

After these 4 steps:

- In the app: **Settings → Account** → enter email → tap **Forgot password?**
- The user gets an email with a link.
- The link opens **your** Netlify page where they set a new password.
- They can then sign in in the app with the new password.

---

## Copy-paste summary

| Step | Where | What to do |
|------|--------|------------|
| **1** | Terminal | `cd /Users/joeychitla/mental-performance-journal` then `npm run build:reset-page` |
| **2** | Browser | Go to `https://app.netlify.com/drop` → drag folder `password-reset-site` → **copy the URL** Netlify gives you |
| **3** | Browser | Go to `https://supabase.com/dashboard` → your project → **Authentication** → **URL Configuration** → set **Site URL** and **Redirect URLs** to your Netlify URL from Step 2 → **Save** |
| **4** | .env file | Add line: `EXPO_PUBLIC_APP_URL=https://YOUR-NETLIFY-URL.netlify.app` (your real URL) → Save → restart app with `npx expo start` |
