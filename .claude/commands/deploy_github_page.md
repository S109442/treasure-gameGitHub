Deploy this project to GitHub Pages by following these steps precisely:

## Step 1 — Gather info

Ask the user for:
- GitHub username (e.g. `johnsmith`)
- GitHub repository name (e.g. `my-treasure-game`)

Wait for the user's answer before proceeding.

## Step 2 — Check prerequisites

Run the following checks:
- `gh auth status` — confirm GitHub CLI is authenticated. If not, tell the user to run `! gh auth login` and wait.
- `git --version` — confirm git is available.

## Step 3 — Create GitHub repository

Run:
```
gh repo create <REPO_NAME> --public --source=. --remote=origin
```

If the repo already exists remotely, just set the remote:
```
git remote add origin https://github.com/<USERNAME>/<REPO_NAME>.git
```

## Step 4 — Set Vite base path

Edit `vite.config.ts` to add `base: '/<REPO_NAME>/'` inside `defineConfig({...})`, so assets load correctly on GitHub Pages.

Example — add the `base` line:
```ts
export default defineConfig({
  base: '/<REPO_NAME>/',
  plugins: [react()],
  ...
})
```

## Step 5 — Build the project

```
npm run build
```

Confirm the `build/` directory was created successfully.

## Step 6 — Initialize git and commit

```
git init
git add -A
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

## Step 7 — Deploy build folder to gh-pages branch

Install `gh-pages` package if not present, then deploy:
```
npm install --save-dev gh-pages
npx gh-pages -d build
```

## Step 8 — Enable GitHub Pages (if needed)

```
gh api repos/<USERNAME>/<REPO_NAME>/pages --method POST -f source[branch]=gh-pages -f source[path]=/
```

If the Pages is already enabled, this step can be skipped.

## Step 9 — Report URL

Tell the user the deployed URL:
```
https://<USERNAME>.github.io/<REPO_NAME>/
```

Note: GitHub Pages may take 1–2 minutes to go live after deployment.
