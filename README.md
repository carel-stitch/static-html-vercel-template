# Static HTML → GitHub → Vercel template

Minimal starter for a **single-file (or static) HTML site** with automatic Vercel deploys from GitHub.

- Framework preset: **Other** (`framework: null`)
- Output directory: **`.`**
- No build / install step

## One-time: GitHub ↔ Vercel

Do this once per machine/account (not per project):

1. Install CLI tools: [GitHub CLI](https://cli.github.com/) and [Vercel CLI](https://vercel.com/docs/cli) (`npm i -g vercel`)
2. Log in:
   ```bash
   gh auth login
   vercel login
   ```
3. Connect GitHub to Vercel:
   - [Vercel → Login Connections](https://vercel.com/account/settings#login-connections) — link GitHub
   - Install the [Vercel GitHub App](https://github.com/apps/vercel) on the account/org that will own repos (grant access to new repos or all repos)

## Create a new site from this template

### Option A — GitHub UI

1. Open this repo → **Use this template** → create a new repository
2. Clone it locally
3. Replace `index.html` with your page
4. Push to `main`
5. In [Vercel](https://vercel.com/new), **Import** the new GitHub repo  
   - Framework Preset: **Other**  
   - Output Directory: `.`  
   - Leave Build Command empty  
   (or rely on the included `vercel.json`)

### Option B — CLI (fastest after one-time setup)

```bash
# 1. Create repo from template and clone
gh repo create my-project-name \
  --template carel-stitch/static-html-vercel-template \
  --public \
  --clone

cd my-project-name

# 2. Edit your page
#    open index.html and replace the placeholder

# 3. Commit and push
git add .
git commit -m "Add project content"
git push -u origin main

# 4. Create Vercel project, link Git, deploy
vercel link --yes --scope YOUR_TEAM_SLUG
# If linking created the project but Git is not connected yet:
vercel git connect --yes
vercel --prod --yes
```

Replace `YOUR_TEAM_SLUG` with your Vercel team (e.g. `carel-stitchmoneys-projects`), or omit `--scope` to use the default.

After Git is connected, every push to `main` deploys production automatically.

## Local preview

```bash
npx serve .
# or just open index.html in a browser
```

## What's included

| File | Purpose |
| --- | --- |
| `index.html` | Your site (replace this) |
| `vercel.json` | Pins Other / no build / output `.` |
| `.gitignore` | Ignores `.vercel`, `.env*`, `.DS_Store` |

## Check a deploy

```bash
vercel ls
vercel inspect your-project.vercel.app
```

Or open the project **Deployments** tab in the Vercel dashboard — look for status **Ready**.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `vercel git connect` fails / no repos found | Install [Vercel GitHub App](https://github.com/apps/vercel) on the correct GitHub account and grant repo access |
| Wrong GitHub account on push (SSH) | Use HTTPS remote: `git remote set-url origin https://github.com/USER/REPO.git` with `gh auth setup-git` |
| Framework auto-detected wrongly | Keep `vercel.json` as shipped (`framework: null`, `outputDirectory: "."`) |
