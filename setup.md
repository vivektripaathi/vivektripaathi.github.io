# vivektripaathi.github.io

Personal site built with [Jekyll](https://jekyllrb.com/) and the [Chirpy theme](https://github.com/cotes2020/jekyll-theme-chirpy). Deployed to GitHub Pages by `.github/workflows/pages-deploy.yml` on every push to `main`.

## Setup on macOS

macOS ships an old system Ruby; don't use it. Install a modern Ruby with Homebrew + `rbenv`.

1. **Xcode command line tools** (compilers for native gems):

   ```bash
   xcode-select --install
   ```

2. **Homebrew** (skip if `brew --version` works):

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

3. **Ruby via rbenv** (Ruby 3.1+ is required):

   ```bash
   brew install rbenv ruby-build
   echo 'eval "$(rbenv init - zsh)"' >> ~/.zshrc && source ~/.zshrc
   rbenv install 3.3.6
   rbenv local 3.3.6
   ruby -v
   ```

4. **Bundler and project gems**:

   ```bash
   gem install bundler
   bundle install
   ```

## Run locally

```bash
bash tools/run.sh
```

(equivalent to `bundle exec jekyll serve -l`). Open <http://127.0.0.1:4000>. Live reload is on, so edits to posts and config refresh automatically — except `_config.yml`, which needs a server restart.

Options:

- `bash tools/run.sh -p` — run in production mode
- `bash tools/run.sh -H 0.0.0.0` — expose on your LAN

## Build and test

```bash
bash tools/test.sh
```

Builds into `_site/` and runs `html-proofer` to check links and HTML.

## Writing posts

Add a file to `_posts/` named `YYYY-MM-DD-title.md` with front matter:

```yaml
---
title: My Post
date: 2026-12-07 10:00:00 +0530
categories: [Category]
tags: [tag]
---
```

## Deploy

Push to `main`; the GitHub Action builds and publishes the site.

## Troubleshooting

- **`bundle install` permission errors** — you're on system Ruby; check `which ruby` points to `~/.rbenv/...`.
- **Native gem build failures** — rerun `xcode-select --install`.
- **Port 4000 in use** — `bundle exec jekyll s -l -P 4001`.
- **Alternative** — open the repo in VS Code with the Dev Containers extension (`.devcontainer/` is included) to skip local Ruby setup entirely.
