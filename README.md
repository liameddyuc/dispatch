# Dispatch — College Application Tracker

This is the project folder for your "Dispatch" college application tracker website.
Follow the steps below in order. No coding experience needed — just copying, clicking, and pasting.

---

## Step 1: Put this code on GitHub

GitHub is just a free place to store your code so other services (like the hosting
platform in Step 2) can find it.

1. Go to https://github.com and click **Sign up** (free).
2. Once logged in, click the **+** icon top-right → **New repository**.
3. Name it `dispatch` (or anything you like). Leave everything else default. Click **Create repository**.
4. On the next page, look for a link that says **uploading an existing file** (it's
   usually a small blue link in the instructions). Click it.
5. Drag this entire folder's contents into the upload box (everything inside
   `dispatch-site/`, not the folder itself — so `package.json`, `index.html`,
   `src/`, `vite.config.js` should all be visible at the top level after upload).
6. Scroll down, click **Commit changes**.

You now have your code on GitHub.

---

## Step 2: Deploy it live with Vercel

Vercel is a free hosting service that turns your GitHub code into a live website
automatically, and gives you a real URL.

1. Go to https://vercel.com and click **Sign Up**. Choose **Continue with GitHub**
   so the two are connected.
2. Click **Add New...** → **Project**.
3. Find your `dispatch` repository in the list and click **Import**.
4. Vercel should auto-detect this as a **Vite** project. Leave all settings as
   default.
5. Click **Deploy**. Wait about a minute.
6. You'll get a live link like `dispatch-yourname.vercel.app` — that's your
   real, working website. Open it and try it.

---

## Step 3: Connect your own domain (optional, costs ~$10–15/year)

1. Buy a domain at a registrar like https://namecheap.com or https://domains.google
   (search for the name you want, e.g. `dispatchapp.com`, and buy it).
2. In Vercel, go to your project → **Settings** → **Domains**.
3. Type in your domain and click **Add**.
4. Vercel will show you 1–2 DNS records (usually an "A record" or "CNAME") —
   just values to copy.
5. Go back to your domain registrar, find **DNS settings** (sometimes called
   "Manage DNS" or "Advanced DNS"), and paste in the values Vercel gave you.
6. This can take up to an hour to activate. Vercel will show a green checkmark
   next to your domain once it's live.

---

## Making changes later

Whenever you want a new feature or a fix, just ask Claude. Claude will edit the
files directly, and you'll get an updated zip of the `dispatch-site` folder.
To update your live site:

1. Go to your GitHub repository.
2. Delete the old files (select all → delete) or just upload the new ones
   directly on top (GitHub will ask if you want to replace them — say yes).
3. Vercel automatically redeploys within about a minute of any GitHub change.
   You don't need to repeat the Vercel steps — it's already connected.

---

## What's in this folder

- `src/App.jsx` — the actual app (tracker + chat). This is what Claude will edit
  for almost every future change you ask for.
- `src/main.jsx` — small file that loads the app, you'll basically never touch this.
- `src/index.css` — minimal global styling.
- `index.html` — the page shell, includes the fonts used in the design.
- `package.json` / `vite.config.js` — project configuration, you won't need to touch these.

## Known limitations (v1)

- The list of schools and their deadlines is hardcoded by Claude, not pulled from
  anywhere live — it'll need manual updates if a school changes its deadline.
- Nothing is saved between visits yet (refreshing the page resets your tracked
  schools). Adding real accounts/saving is a good "what's next" feature to ask for.
- The chat understands a few specific phrasings ("what's due this week", "what am
  I missing for [school]", "what's overdue") rather than truly open-ended questions.
