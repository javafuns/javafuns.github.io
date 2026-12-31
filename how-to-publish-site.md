---
title: "How to Publish This Site to GitHub Pages"
date: 2026-12-31 00:00:00 +0800
categories: git
tags: [git, github-pages, jekyll]
---

# How to Publish This Site to GitHub Pages

This site is built with Jekyll 4 and several Jekyll plugins, and it is deployed to
GitHub Pages with a GitHub Actions workflow.

Do not use the legacy GitHub Pages "Deploy from a branch" builder for this site:
that builder runs Jekyll 3 in safe mode and only allows GitHub's whitelisted
plugins. Custom plugins such as `jekyll-svg-viewer` will not be loaded. Use
GitHub Actions instead, as described below.

## Prerequisites

Before publishing the site, make sure the following are ready:

1. **Git and a GitHub repository**
   - The project is a Git repository and is pushed to GitHub.
   - The deployment workflow targets the `master` branch. If the default branch
     uses another name, update `on.push.branches` in
     `.github/workflows/pages.yml`.

2. **Ruby, Bundler, Git, and a compiler toolchain installed locally**
   - Ruby is installed locally. This project is tested with Ruby `4.1.0`.
   - Jekyll 4.4 requires Ruby `>= 2.7.0`; using Ruby `4.1.x` is recommended
     because `Gemfile.lock` was generated with Bundler `4.1.4`.
   - Bundler is available and uses a modern version, such as `4.1.4`:

     ```bash
     ruby -v
     gem -v
     bundle -v
     ```

   - Git is installed, and the native compiler toolchain is available because
     some gems build C/C++ extensions during `bundle install`.
   - On Ruby 4.1+, this project pins `eventmachine` to a Git commit because
     `eventmachine 1.2.7` does not compile after Ruby removed
     `Data_Wrap_Struct`. The Git dependency is downloaded during
     `bundle install`.
   - See [Install Prerequisites](#install-prerequisites) below for the exact
     installation commands.

3. **Jekyll configured through Bundler**
   - You do not need to install Jekyll globally. Jekyll and its plugins are
     declared in `Gemfile` and installed with Bundler.
   - The Gemfile contains `jekyll` 4.4+, the site theme, and a
     `group :jekyll_plugins` block for plugin gems.

4. **Plugins enabled in `_config.yml`**
   - Every plugin gem in `group :jekyll_plugins` must also be listed under
     `plugins:` in `_config.yml`.
   - The site currently uses:
     - `jekyll-svg-viewer` for interactive SVG viewing
     - `jekyll-paginate` for the blog paginator
     - `jekyll-sitemap` for `sitemap.xml`
     - `jekyll-seo-tag` for SEO metadata
     - `jekyll-optional-front-matter` for Markdown pages without front matter

5. **GitHub Pages source set to GitHub Actions**
   - In the repository on GitHub, open **Settings → Pages → Build and
     deployment** and set **Source** to **GitHub Actions**.

6. **Network access**
   - `bundle install` needs access to `rubygems.org` and GitHub (for the
     `eventmachine` Git dependency).

## Install Prerequisites

The commands below cover macOS with Homebrew. Linux and version-manager
options are listed afterwards.

### macOS (Homebrew, recommended)

1. Install the Xcode Command Line Tools (needed for Git and native gem
   extensions):

   ```bash
   xcode-select --install
   ```

2. Install Homebrew if it is not installed yet:

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

3. Install Ruby, Git, and optionally the GitHub CLI:

   ```bash
   brew install ruby git gh
   ```

4. Make sure Homebrew Ruby is used instead of the old macOS system Ruby
   (`/usr/bin/ruby`). Add Homebrew Ruby and its gem executables to `PATH`,
   then reload your shell configuration:

   ```bash
   echo 'export PATH="/opt/homebrew/opt/ruby/bin:$PATH"' >> ~/.zshrc
   echo 'export PATH="$(gem env gemdir)/bin:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   which ruby
   ruby -v
   gem -v
   ```

   `which ruby` should point to `/opt/homebrew/.../ruby`, not `/usr/bin/ruby`.

5. Verify Bundler. Ruby 4.1 ships with Bundler 4.1.x:

   ```bash
   bundle -v
   ```

   If `bundle` is missing, install it with:

   ```bash
   gem install bundler
   ```

   If `bundle -v` or `bundle install` fails with an error such as:

   ```text
   undefined method 'untaint' for an instance of String
   ```

   Bundler is an old version (for example `1.15.0`) selected by an outdated
   `Gemfile.lock`. Remove the old lockfile and regenerate it with the new
   Bundler:

   ```bash
   rm Gemfile.lock
   bundle install
   ```

6. Verify Git and optionally authenticate the GitHub CLI:

   ```bash
   git --version
   gh auth login
   ```

### Alternative: install Ruby with `rbenv`

If you want to pin Ruby 4.1.0 without relying on Homebrew's default Ruby
version:

```bash
brew install rbenv ruby-build
rbenv install 4.1.0
rbenv global 4.1.0
```

Then verify:

```bash
ruby -v
bundle -v
```

### Ubuntu / Debian

Install Git, build tools, Ruby, and Bundler:

```bash
sudo apt-get update
sudo apt-get install -y git build-essential ruby-full ruby-dev
gem install bundler
```

Verify that Ruby is version 2.7 or newer (Ruby 3.x or 4.x recommended) and
that `bundle -v` works. If the distribution Ruby is too old, use `rbenv`,
`mise`, or `asdf` to install Ruby 4.1.x.

### Install Jekyll and Plugins

Jekyll and all plugins are **not** installed globally. They are declared in
`Gemfile` and installed into this project by Bundler:

```bash
cd /path/to/javafuns.github.io
bundle install
bundle exec jekyll -v
```

This installs Jekyll 4.4, `jekyll-theme-cayman`, and the plugins in
`group :jekyll_plugins` (including `jekyll-svg-viewer`). Always run Jekyll
through Bundler:

```bash
bundle exec jekyll build
bundle exec jekyll server
```

Do **not** run `gem install github-pages` for this site. The `github-pages`
gem pins Jekyll 3, conflicts with `jekyll-svg-viewer` (which requires
Jekyll 4), and cannot load custom plugins. Do not rely on a global
`jekyll` executable; `bundle exec` ensures the versions in `Gemfile.lock`
are used.

During `bundle install`:

- `logger` and `bigdecimal` are installed as explicit Ruby compatibility
  dependencies.
- `eventmachine` is cloned from GitHub and compiled, so Git and a C/C++
  compiler must be available.
- `Gemfile.lock` is created or updated and should be committed with
  `Gemfile`.

### GitHub Actions Runner

No manual installation is needed on GitHub Actions. The workflow uses
`ruby/setup-ruby@v1` with `ruby-version: "4.1"` and
`bundler-cache: true`, so the runner installs Ruby and Bundler and runs
`bundle install` automatically before `bundle exec jekyll build`.

## Step 1: Configure `Gemfile`

`Gemfile` declares Jekyll, the theme, Ruby compatibility gems, and plugins:

```ruby
source 'https://rubygems.org'

gem 'jekyll', '~> 4.4'
gem 'jekyll-theme-cayman'
gem 'logger'
gem 'bigdecimal'

# EventMachine 1.2.7 does not compile on Ruby 4.1+ because Data_Wrap_Struct was removed.
# Remove this pin once a release includes the TypedData fix.
gem 'eventmachine', git: 'https://github.com/eventmachine/eventmachine.git', ref: 'e4f55083c576148e97c50cfdb6714b32eff224f6'

group :jekyll_plugins do
  gem 'jekyll-svg-viewer'
  gem 'jekyll-paginate'
  gem 'jekyll-sitemap'
  gem 'jekyll-seo-tag'
  gem 'jekyll-optional-front-matter'
end
```

Notes:

- `logger` is required explicitly on Ruby 4.0+, where it is no longer a
  default gem.
- `bigdecimal` is required because `liquid 4.0.4` loads it at runtime on newer
  Ruby versions.
- The `eventmachine` Git pin can be removed once a released version includes
  the Ruby 4.1 compatibility fix.

## Step 2: Enable Plugins and Site Settings in `_config.yml`

The plugin list must match the plugin gems in `Gemfile`:

```yaml
theme: jekyll-theme-cayman
title: Go with Java and Python
author: "Gavin Zhang"
description: Code snippet, doc, notes, etc.
markdown: kramdown
timezone: Asia/Shanghai

sass:
  quiet_deps: true

plugins:
  - jekyll-svg-viewer
  - jekyll-paginate
  - jekyll-sitemap
  - jekyll-seo-tag
  - jekyll-optional-front-matter

svg_viewer:
  defaults:
    height: "75vh"
    controls_buttons: "zoom_in,zoom_out,center,reset"
```

Plugin-specific settings, such as `svg_viewer.defaults`, `paginate`, and
`paginate_path`, are read from this file. Keep the existing defaults and
front-matter scopes when adding new pages.

## Step 3: Install Dependencies

Run Bundler from the project root:

```bash
bundle install
```

Commit the generated `Gemfile.lock` together with `Gemfile`. The lockfile must
include the Linux platforms used by GitHub Actions (`x86_64-linux` and
`aarch64-linux`) so that Bundler can install platform-specific gems such as
`sass-embedded`. If those platforms are missing after regenerating the
lockfile, add them with:

```bash
bundle lock --add-platform x86_64-linux aarch64-linux
```

## Step 4: Test Locally

Build the site once to make sure Jekyll and all plugins load correctly:

```bash
bundle exec jekyll build
```

Expected output includes `Generating...` and `done` without plugin errors or
Sass warnings. The generated site is written to `_site/`. For plugin assets
such as `jekyll-svg-viewer`, verify that files were copied to:

```text
_site/assets/svg-viewer/
```

You can also preview the site locally:

```bash
bundle exec jekyll server
```

Then open <http://127.0.0.1:4000/>. Check a plugin-powered page, for example
the SVG viewer page, before publishing.

## Step 5: Add the GitHub Actions Workflow

Create or keep a single workflow at `.github/workflows/pages.yml`:

```yaml
name: Deploy Jekyll site to Pages

on:
  push:
    branches: ["master"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: "4.1"
          bundler-cache: true

      - name: Setup Pages
        id: pages
        uses: actions/configure-pages@v5

      - name: Build with Jekyll
        run: bundle exec jekyll build --baseurl "${{ steps.pages.outputs.base_path }}"
        env:
          JEKYLL_ENV: production

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: "_site"

  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Important points:

- Keep only **one** workflow that deploys to Pages. Do not keep duplicate
  workflows such as both `jekyll.yml` and `pages.yml`; they would trigger two
  deployments on every push.
- Use `ruby/setup-ruby@v1` rather than an old pinned action version so it
  works with current Ubuntu runners.
- `actions/configure-pages@v5` provides `steps.pages.outputs.base_path`,
  which is passed to Jekyll as `--baseurl` for correct asset URLs.
- The workflow needs `pages: write` and `id-token: write` permissions to
  deploy to GitHub Pages.

## Step 6: Enable GitHub Pages with GitHub Actions

In the GitHub repository:

1. Go to **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Make sure the repository default branch is `master` (or update the branch
   in the workflow trigger).

With this configuration, GitHub Pages no longer runs the legacy
`pages-build-deployment` branch build. Instead, the `Deploy Jekyll site to
Pages` workflow handles the build and deployment.

## Step 7: Commit and Push

Commit the site configuration, workflow, and content, then push to `master`:

```bash
git add .
git commit -m "Publish Jekyll site with GitHub Actions"
git push origin master
```

The push automatically triggers the workflow. You can also run it manually
from **Actions → Deploy Jekyll site to Pages → Run workflow**.

Monitor the run in the GitHub **Actions** tab, or from the command line:

```bash
gh run list --repo javafuns/javafuns.github.io
gh run watch --repo javafuns/javafuns.github.io
```

The workflow has two jobs:

1. **build** — installs gems, runs `bundle exec jekyll build`, and uploads
   `_site` as a Pages artifact.
2. **deploy** — publishes the artifact to the `github-pages` environment.

When both jobs succeed, the site is available at:

```text
https://javafuns.github.io/
```

## Step 8: Verify and Troubleshoot

After deployment:

1. Open the site and hard-refresh if CSS or plugin assets look stale.
2. Verify plugin behavior:
   - Jekyll SVG Viewer pages load `/assets/svg-viewer/css/svg-viewer.css` and
     `/assets/svg-viewer/js/svg-viewer.js`.
   - Paginated blog pages exist at `/blog/`.
   - `/sitemap.xml` is generated.
3. If the workflow fails:
   - Check the failing job log in the **Actions** tab.
   - Confirm `Gemfile.lock` contains `x86_64-linux` in `PLATFORMS`.
   - Confirm `bundle install` and `bundle exec jekyll build` succeed locally.
   - Confirm the plugin is in both `Gemfile` and `_config.yml`.
   - Confirm **Settings → Pages → Source** is **GitHub Actions**.
   - Confirm only one deployment workflow exists under
     `.github/workflows/`.

## Related Files

| File | Purpose |
| --- | --- |
| `Gemfile` / `Gemfile.lock` | Jekyll, theme, and plugin dependencies |
| `_config.yml` | Jekyll configuration and enabled plugins |
| `.github/workflows/pages.yml` | Build and deploy workflow for GitHub Pages |
| `.github/workflows/` | Must contain only one Pages deployment workflow |
