# FlipFall — Deployment Guide

A step-by-step guide to deploy this game to **Netlify** with automatic CI/CD via **GitHub Actions**.

---

## Prerequisites

- A [GitHub account](https://github.com) (already done — repo is at `771salameche/FlipFall`)
- A [Netlify account](https://app.netlify.com/signup) (free tier is enough)

---

## Step 1 — Create a Netlify Account

1. Go to [app.netlify.com/signup](https://app.netlify.com/signup)
2. Click **"Sign up with GitHub"** — this lets Netlify see your repos
3. Authorize the Netlify app on GitHub when prompted

---

## Step 2 — Create the Netlify Site

> We create the site manually once to get the **Site ID**. After that, GitHub Actions handles all future deploys.

1. In the Netlify dashboard, click **"Add new site" → "Import an existing project"**
2. Choose **GitHub** as the Git provider
3. Search for and select **`FlipFall`**
4. Configure the build settings:
   - **Branch to deploy**: `main`
   - **Build command**: *(leave empty)*
   - **Publish directory**: `.` (a single dot — the repo root)
5. Click **"Deploy site"**
6. Netlify will do an initial deploy. Once done, you'll see a random URL like `random-name-123.netlify.app`

---

## Step 3 — Get Your Site ID

1. In your new Netlify site, go to **Site configuration → General**
2. Scroll down to the **"Site information"** section
3. Copy the **Site ID** (looks like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)

---

## Step 4 — Get Your Netlify Auth Token

1. Click your **avatar** (top right) → **"User settings"**
2. Go to **Applications → Personal access tokens**
3. Click **"New access token"**
4. Name it `github-actions-flipfall`, set any expiry
5. Copy the generated token — **you won't see it again**

---

## Step 5 — Add Secrets to GitHub

1. Go to your GitHub repo: `https://github.com/771salameche/FlipFall`
2. Click **Settings → Secrets and variables → Actions**
3. Click **"New repository secret"** and add these two:

| Name | Value |
|---|---|
| `NETLIFY_AUTH_TOKEN` | The personal access token from Step 4 |
| `NETLIFY_SITE_ID` | The Site ID from Step 3 |

---

## Step 6 — Push and Watch the Pipeline Run

After adding the secrets, push the new files to GitHub:

```bash
git add netlify.toml .github/
git commit -m "chore: add netlify config and github actions ci/cd pipeline"
git push origin main
```

Then go to `https://github.com/771salameche/FlipFall/actions` to watch the pipeline run.

---

## What Happens Next (Automated)

| Event | Result |
|---|---|
| Push to `main` | HTML validated → deployed to production URL |
| Open a Pull Request | HTML validated → deployed to unique preview URL → URL posted as PR comment |

---

## Rename Your Site (Optional)

By default Netlify gives you a random URL. To set a custom subdomain:

1. Go to **Site configuration → General → Site details**
2. Click **"Change site name"**
3. Enter something like `flipfall-game`
4. Your game will be live at `flipfall-game.netlify.app` 🎮

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `validate` job fails | Check the HTML validation error in the Actions log |
| `deploy` job fails with 401 | `NETLIFY_AUTH_TOKEN` is wrong or expired |
| `deploy` job fails with 404 | `NETLIFY_SITE_ID` is wrong — double-check in Netlify site settings |
| Site deploys but shows blank | Make sure publish directory is `.` (not `dist` or `public`) |
