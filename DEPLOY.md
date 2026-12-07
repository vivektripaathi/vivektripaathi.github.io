# Deployment

This site is deployed to GitHub Pages by the included GitHub Actions workflow (`.github/workflows/pages-deploy.yml`). To set up your own copy first, see [CUSTOMIZE.md](CUSTOMIZE.md).

## 1. Turn on GitHub Pages (one time)

In the repo on GitHub:

1. Go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
   - Do **not** click **Configure** on the suggested Jekyll workflow; this repo already has its own.
   - Do **not** use "Deploy from a branch": it serves raw, unbuilt files and the site will look broken.
3. Go to **Settings → Actions → General** and make sure Actions are allowed.

## 2. Deploy

Push to `main`:

```bash
git add .
git commit -m "Update site"
git push origin main
```

Or run it manually: **Actions → Build and Deploy → Run workflow → main**.

When the run turns green (1–3 minutes), **Settings → Pages** shows *"Your site is live at …"*. Every later push to `main` redeploys automatically. Changes that touch only `README.md`, `LICENSE` or `.gitignore` don't start a deploy, so use **Run workflow** if you need one.

## 3. Custom domain (optional)

1. At your DNS provider, add:
   - For an apex domain (`example.com`): `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - For a subdomain (`www.example.com`): a `CNAME` record to `<your-username>.github.io`
2. In **Settings → Pages → Custom domain**, enter the domain and **Save**.
3. Once the DNS check passes, tick **Enforce HTTPS**.
4. Update `url` in `_config.yml` to the custom domain and push.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Site shows a README or unstyled page | Pages source is "Deploy from a branch"; switch it to **GitHub Actions** |
| Red ❌ runs named `pages-build-deployment` | Left over from the branch source; ignore once you've switched |
| Build step fails | Open the log; usually a broken link flagged by `html-proofer`. Fix it, or run `bash tools/test.sh` locally to reproduce |
| Deploy step fails with an environment/permission error | **Settings → Environments → github-pages**: allow the `main` branch |
| CSS/links broken on a non-`username.github.io` repo | Set `baseurl: "/<repo-name>"` in `_config.yml` |
| Old content still showing | Hard refresh (Cmd+Shift+R); Pages can cache for a few minutes |
