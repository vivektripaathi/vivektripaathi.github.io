# Make this portfolio your own

This site is built with Jekyll and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme. These steps turn it into your own portfolio. When you're done, publish it by following [DEPLOY.md](DEPLOY.md).

## 1. Get a copy

1. Fork this repo, or download it and push it to a new repo of your own.
2. Name the repo **`<your-username>.github.io`** so the site is served at `https://<your-username>.github.io`.
   - If you use a different name, the site is served at `https://<your-username>.github.io/<repo-name>`, and you must set `baseurl: "/<repo-name>"` in `_config.yml`.
3. Clone it and install dependencies (see [README.md](README.md) for macOS setup):

   ```bash
   git clone https://github.com/<your-username>/<your-username>.github.io.git
   cd <your-username>.github.io
   bundle install
   ```

## 2. Update the site config

Edit `_config.yml`:

| Key | Set to |
| --- | --- |
| `title`, `tagline`, `description` | Your name and bio |
| `url` | `https://<your-username>.github.io` |
| `github.username` | Your GitHub username |
| `twitter.username`, `social.*` | Your name, email and links |
| `avatar` | Path to your photo, e.g. `/assets/img/avatar.jpg` (a local file won't expire the way a social-media image link can) |
| `timezone` | Your timezone |
| `analytics`, `comments` | Remove or replace the original owner's IDs |

Restart the local server after changing `_config.yml`.

## 3. Replace the content

- `_posts/` — delete the existing posts and add your own, named `YYYY-MM-DD-title.md`:

  ```yaml
  ---
  title: My Post
  date: 2026-12-07 10:00:00 +0530
  categories: [Category]
  tags: [tag]
  ---
  ```

- `_tabs/` — rewrite the About page and other tabs
- `assets/` — replace images and the favicon
- `_data/authors.yml` — replace the author entry with yours
- `_data/contact.yml`, `_data/share.yml` — adjust contact and share links
- `CNAME` — delete it if present, unless you own that domain

## 4. Preview locally

```bash
bash tools/run.sh
```

Open <http://127.0.0.1:4000>. Before publishing, check for broken links:

```bash
bash tools/test.sh
```

## 5. Publish

Commit and push, then follow [DEPLOY.md](DEPLOY.md) to turn on GitHub Pages.
