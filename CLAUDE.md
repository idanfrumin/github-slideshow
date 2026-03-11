# CLAUDE.md — AI Assistant Guide for github-slideshow

## Project Overview

`github-slideshow` is a GitHub Learning Lab repository that serves as a template for creating interactive presentations using [reveal.js](https://revealjs.com/). It is built with [Jekyll](https://jekyllrb.com/) and designed to be hosted on GitHub Pages. The project teaches Git and GitHub concepts through a slide deck format.

---

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Static site generator | Jekyll | 3.9.x (via `github-pages`) |
| Presentation framework | reveal.js | 3.9.2 |
| Markdown processor | kramdown | 2.3.x |
| Syntax highlighter | Rouge | 3.26.x |
| HTML validation | html-proofer | >= 3.13.0 |
| Package manager (Ruby) | Bundler | via `github-pages` gem |
| Package manager (JS) | npm | via `package-lock.json` |

---

## Repository Structure

```
github-slideshow/
├── _config.yml             # Jekyll and reveal.js configuration
├── _includes/
│   ├── head.html           # HTML <head>: CSS/JS imports for reveal.js
│   ├── slide.html          # Template for rendering a single slide <section>
│   └── script.html         # Reveal.initialize() call with plugins
├── _layouts/
│   ├── presentation.html   # Main presentation layout (wraps all slides)
│   ├── slide.html          # Layout for a single standalone slide
│   └── print.html          # Print-friendly layout
├── _posts/
│   └── 0000-01-01-intro.md # Default intro slide (starting point for content)
├── script/
│   ├── setup               # One-time environment setup (rbenv, bundler, npm)
│   ├── cibuild             # CI build: jekyll build + html-proofer
│   ├── server              # Local dev server: `jekyll serve`
│   └── stage               # Staging deployment to ghe.io
├── index.html              # Entry point: iterates _posts and renders slides
├── Gemfile                 # Ruby gem dependencies
├── Gemfile.lock            # Locked gem versions
├── package-lock.json       # Locked npm dependencies
├── .editorconfig           # Editor formatting rules
├── .gitignore              # Ignored paths: _site/, .sass-cache/, etc.
└── node_modules/           # reveal.js (managed by npm)
```

---

## Adding and Editing Slides

Slides are Jekyll posts stored in `_posts/`. Each file follows the naming convention:

```
_posts/YYYY-MM-DD-slide-title.md
```

A slide file uses front matter to configure its appearance:

```markdown
---
layout: slide
title: "Slide Title"        # optional: renders as <h1>
---

Slide content goes here. Standard markdown is supported.
```

### Available Front Matter Options

| Key | Description |
|---|---|
| `layout` | Always `slide` for slides |
| `title` | Optional heading rendered as `<h1>` |
| `class` | CSS classes applied to the `<section>` element |
| `data-background` | Background color or image URL |
| `data-transition` | Reveal.js transition override for this slide |

Slides are rendered in **reverse chronological order** by Jekyll (newest date = first slide). Use dates to control ordering — the date itself is not displayed.

---

## Development Workflow

### Initial Setup

```bash
script/setup
```

This installs Ruby via `rbenv` (on macOS), installs Bundler, runs `bundle install`, initializes git submodules, and verifies npm dependencies.

### Local Development

```bash
script/server
```

Starts a live-reloading Jekyll server. Slides are available at `http://localhost:4000`.

Pass any `jekyll serve` flags as arguments:

```bash
script/server --port 5000
```

### CI Build

```bash
script/cibuild
```

Runs:
1. `bundle exec jekyll build --baseurl "."` — builds the site into `_site/`
2. `htmlproofer _site/index.html --empty-alt-ignore` — validates HTML

This is the same process used in CI pipelines. Always confirm a clean `cibuild` before pushing.

### Staging Deployment

```bash
script/stage
```

Builds the site and pushes the `_site/` directory to a staging remote on `ghe.io`. Configure the target repository with the `REPO` environment variable (default: `caption-this`).

---

## reveal.js Configuration

Reveal.js is configured globally in `_config.yml` under the `reveal` key. Key settings:

```yaml
reveal:
  controls: false
  progress: true
  slideNumber: "c/t"
  keyboard: true
  touch: true
  transition: linear
  backgroundTransition: slide
  width: 1000
  height: 920
  theme: solarized_dark
```

The `script/script.html` include initializes Reveal with:
- `markdown` plugin (for in-slide markdown rendering)
- `highlight` plugin (for code syntax highlighting)
- `notes` plugin (for speaker notes, loaded async)

To change global presentation settings, edit `_config.yml`. To change per-slide behavior, use front matter data attributes on individual `_posts/` files.

---

## Code Style and Editor Conventions

Defined in `.editorconfig`:

| File type | Indentation | Size |
|---|---|---|
| Default | Tabs | 4 |
| `.json`, `.js`, `.css`, `.scss`, `.yml`, `.html` | Spaces | 2 |
| `.md` | Spaces | 4 |

- Line endings: LF
- Charset: UTF-8
- Markdown files: preserve trailing whitespace, insert final newline

Always respect `.editorconfig` settings when editing files.

---

## Jekyll Configuration Notes

- **Timezone:** `Europe/Berlin`
- **Markdown:** kramdown
- **Syntax highlighting:** Rouge (Monokai theme in slides)
- **Future posts:** disabled (posts with future dates are excluded)
- **Excluded from build:** `Gemfile`, `Gemfile.lock`, `vendor/`, reveal.js test files

The `jemoji` plugin is enabled, so standard GitHub emoji (`:smile:`) is supported in slide content.

---

## Key Conventions for AI Assistants

1. **Adding slides:** Create a new file in `_posts/` with the `YYYY-MM-DD-name.md` format. Use `layout: slide` in front matter.
2. **Slide ordering:** Control order via the date in the filename — slides are rendered newest-first (reverse chronological).
3. **Do not edit `node_modules/`** — reveal.js is a locked dependency managed via npm.
4. **Do not edit `Gemfile.lock`** manually — let Bundler manage it.
5. **Build validation:** Always run `script/cibuild` and confirm it passes before committing presentation changes.
6. **No baseurl in local dev:** The `_config.yml` does not set a `baseurl`; `script/cibuild` injects `--baseurl "."` only for the CI HTML check.
7. **Theme:** The current theme is Solarized Dark (via `_config.yml` and Moon theme CSS in `head.html`). Changing the theme requires updating both.
8. **Reveal.js version:** Pinned to 3.9.2 via `package-lock.json`. Do not upgrade without testing the full presentation.

---

## Testing

HTML validation runs via html-proofer as part of `script/cibuild`. There are no unit tests for the Jekyll templates themselves.

To validate locally:

```bash
bundle exec jekyll build --baseurl "."
bundle exec htmlproofer _site/index.html --empty-alt-ignore
```

reveal.js ships with its own test suite in `node_modules/reveal.js/test/` but these are excluded from the Jekyll build and not part of the project's own test suite.

---

## Deployment

The site is designed to be hosted on **GitHub Pages**. Pushing to the default branch automatically triggers a GitHub Pages build using the `github-pages` gem environment.

For manual/staging deployments, use `script/stage`.
