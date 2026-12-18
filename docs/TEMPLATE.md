# Showcase template

This folder is the shared GitHub Pages showcase for Siddharth's repositories. Later runs should reproduce this design by copying these files and changing only the project-specific parts listed below.

The page is static. No build step, no framework, no npm, no external JavaScript. The only external request is the Google Fonts stylesheet in `index.html`. Paths are relative (`style.css`, `script.js`, `favicon.svg`) so the site works at `https://siddhubn.github.io/<repo>/`.

## Files

| File | What to do on a new repo |
| --- | --- |
| `style.css` | Copy unchanged. It has no project name, copy, or URLs. |
| `script.js` | Copy unchanged. It only powers the code-block copy buttons. |
| `.nojekyll` | Copy unchanged. Empty file. Stops Jekyll from processing the site. |
| `favicon.svg` | Copy as the shared red, white, and black mark, or replace it with a per-repo SVG. `style.css` does not depend on it. |
| `index.html` | Rewrite the text, links, and code samples. Keep the same structure, ids, and class names so the stylesheet still applies. |
| `TEMPLATE.md` | Copy with the folder. Change it only when the shared design changes. |

Do not edit `style.css` to recolor one project or to insert that project's name. The palette lives in `:root` and is part of the series.

## Palette

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#0b0b0b` | Page background |
| `--surface` | `#141414` | Cards, badges, aside |
| `--text` | `#ffffff` | Headings, primary buttons' label on crimson |
| `--body` | `#f5f5f5` | Body text |
| `--muted` | `#a3a3a3` | Secondary text |
| `--accent` | `#e10600` | Crimson fills, top bar |
| `--accent-hover` | `#ff2a1f` | Small accent text, link hover, focus ring |
| `--line` | `#2a2a2a` | Borders |

`.btn-live` uses `--accent` with white text. On hover the fill becomes `--accent-hover` and the label switches to `--bg` (`#0b0b0b`). White text on `#ff2a1f` does not meet contrast, so do not "simplify" that hover.

## Section order

Keep this order. Do not add a section above the hero or between these blocks.

1. Header with the project name and in-page nav.
2. Hero.
3. What it is (`#what`).
4. Where it's used (`#used`).
5. Run it locally (`#run`).
6. Tech stack (`#stack`).
7. Future scope (`#future`).
8. Footer.

Nav links, in this order: `#what`, `#used`, `#run`, `#stack`, `#future`. Visible labels: What it is, Where it's used, Run locally, Tech stack, Future scope.

The skip link points at `#content` on the `<h1>`. The `<h1>` is the project name and has `tabindex="-1"`.

## What changes per repo

In `index.html` only:

- `<title>`, meta description, canonical URL, and Open Graph tags (`og:title`, `og:description`, `og:type`, `og:url`). Title pattern: `<Project> — <plain clause>`. Description is one or two factual sentences, around 160 characters.
- Header brand text.
- Hero kicker (short factual label, such as the language and framework), `<h1>`, tagline, and badge list.
- Hero aside. Replace the SVG and the fact list, or remove the `<aside class="hero-aside">` entirely. The layout collapses to one column without it. Do not leave another project's diagram in place.
- Section body copy, cards, lists, environment variables, and code samples.
- The GitHub URL on `.btn-github`.
- The Live Preview anchor, when a real URL exists (see below).
- Footer stays `Built by <a href="https://github.com/Siddhubn">Siddharth B N</a>` unless Siddharth asks for a different credit.

## Class names to keep

Hero: `hero`, `hero-grid`, `hero-copy`, `kicker`, `tagline`, `badges`, `hero-actions`, `btn`, `btn-github`, `btn-live`, `hero-aside`, `mark`, `aside-facts`.

Sections: `section`, `section-head`, `section-index`, `prose`, `card-grid`, `split-grid`, `card`, `stack`, `block-label`, `plain-list`, `route-list`, `env-list`, `steps`.

Code blocks: `copyable`, `code-bar`, `block-label`, `copy`, `copy-button`, `tip`, and a `<pre tabindex="0"><code id="unique-id">`. The label and the copy button sit in the bar. The button stays visible. It is not hidden until hover.

Chrome: `skip-link`, `site-header`, `header-inner`, `brand`, `site-nav`, `wrap`, `site-footer`.

Section index numbers are `01` through `05` in `.section-index`.

## Live Preview button

The stylesheet always defines `.btn-live`. Include the element only when you have a real deployed URL. Omit the tag otherwise. Do not hide it with CSS, and do not point it at `#`, the GitHub repo, or localhost.

```html
<div class="hero-actions">
  <a class="btn btn-github" href="https://github.com/Siddhubn/REPO">View on GitHub</a>
  <a class="btn btn-live" href="https://example.com/">Live Preview</a>
</div>
```

Place it after the GitHub button. Visible label is exactly `Live Preview`.

A real URL means a deployment you can confirm from the repo (a documented host, a Pages site that is already up, or a subfolder you just moved an existing site into). Do not guess `*.onrender.com`, `*.vercel.app`, or similar.

### Repo that already has a static site

The showcase becomes the Pages landing page. The previous site moves under a subfolder, and Live Preview opens that subfolder.

1. Preferred Pages source is branch `main`, folder `/docs`, so the public root is `https://siddhubn.github.io/<repo>/`.
2. If the current site lives at `docs/index.html`, move those existing files into `docs/app/` (keep their relative links working) and put this showcase at `docs/index.html`.
3. Set the Live Preview href to `app/` (resolves to `https://siddhubn.github.io/<repo>/app/`) or to that absolute URL.
4. `.nojekyll` applies to the whole Pages site, including `docs/app/`. If the old site needs Jekyll to build, do not add `.nojekyll` and do not follow this move. Report the conflict instead.
5. If Pages is already enabled with a source other than `main` + `/docs`, do not change that source. Report the current source. Adding `docs/` will not replace the live site until the source is switched on purpose.

## Copy rules

- Plain English. Short sentences. Describe what the code does.
- Do not use: scalable, revolutionary, seamless, cutting-edge, robust, production-ready, next-generation, leverage, intuitive.
- Every command, path, route, and environment variable must be taken from a file in that repo. Do not invent a task runner, a migrate command, or a `.env` key.
- Name required and optional environment variables. Never write their values. You may say what the code uses as a fallback if the source sets one (for example a default of `dev`).
- If a README command disagrees with the files, follow the files and say so.
- Future scope is the next step already visible in the code: unused helpers, config keys nothing reads, docs that mention missing files. Not a feature wishlist.

## Code block markup

Every command block uses this pattern. `commandfor` matches the `<code>` id. `script.js` listens for the `command` event and, where `CommandEvent` is missing, for a click.

```html
<div class="copyable">
  <div class="code-bar">
    <p class="block-label">Install</p>
    <div class="copy">
      <button type="button" class="copy-button" command="--copy" commandfor="cmd-install" aria-label="Copy install commands">
        <svg class="icon icon-copy" aria-hidden="true"><use href="#i-copy"></use></svg>
        <svg class="icon icon-check" aria-hidden="true"><use href="#i-check"></use></svg>
      </button>
      <span class="tip" role="status"></span>
    </div>
  </div>
  <pre tabindex="0"><code id="cmd-install">echo replace-with-real-commands</code></pre>
</div>
```

Keep the icon sprite at the bottom of the page (`#i-copy`, `#i-check`) and `<script src="script.js"></script>` after it.

## README

Near the top of `README.md`, add one line and leave the rest of the file alone:

```markdown
**Live site:** https://siddhubn.github.io/REPO/
```

## Pages

Source: branch `main`, folder `/docs`.

```bash
gh api -X POST repos/Siddhubn/REPO/pages -f 'source[branch]=main' -f 'source[path]=/docs'
```

If Pages is already enabled, read the current source first. Do not switch it.

Homepage field, when you are allowed to set it:

```bash
gh api -X PATCH repos/Siddhubn/REPO -f homepage=https://siddhubn.github.io/REPO/
```

## Skeleton

Replace the quoted placeholders. Delete the Live Preview line when there is no real URL. Delete the aside if this repo has nothing useful to put there.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>PROJECT — SHORT CLAUSE</title>
  <meta name="description" content="DESCRIPTION">
  <meta name="color-scheme" content="dark">
  <meta name="theme-color" content="#0b0b0b">
  <link rel="canonical" href="https://siddhubn.github.io/REPO/">
  <meta property="og:title" content="PROJECT">
  <meta property="og:description" content="DESCRIPTION">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://siddhubn.github.io/REPO/">
  <link rel="icon" href="favicon.svg" type="image/svg+xml">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&amp;family=Space+Grotesk:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <a class="skip-link" href="#content">Skip to content</a>
  <header class="site-header">
    <div class="wrap header-inner">
      <a class="brand" href="#content">PROJECT</a>
      <nav class="site-nav" aria-label="Sections">
        <ul>
          <li><a href="#what">What it is</a></li>
          <li><a href="#used">Where it's used</a></li>
          <li><a href="#run">Run locally</a></li>
          <li><a href="#stack">Tech stack</a></li>
          <li><a href="#future">Future scope</a></li>
        </ul>
      </nav>
    </div>
  </header>
  <main>
    <section class="hero" aria-labelledby="content">
      <div class="wrap hero-grid">
        <div class="hero-copy">
          <p class="kicker">KICKER</p>
          <h1 id="content" tabindex="-1">PROJECT</h1>
          <p class="tagline">TAGLINE</p>
          <ul class="badges" aria-label="Technologies">
            <li>Badge</li>
          </ul>
          <div class="hero-actions">
            <a class="btn btn-github" href="https://github.com/Siddhubn/REPO">View on GitHub</a>
            <a class="btn btn-live" href="LIVE_URL">Live Preview</a>
          </div>
        </div>
        <aside class="hero-aside"><!-- optional per-repo facts --></aside>
      </div>
    </section>
    <section class="section" id="what" aria-labelledby="what-heading">
      <div class="wrap">
        <div class="section-head"><p class="section-index">01</p><h2 id="what-heading">What it is</h2></div>
      </div>
    </section>
    <section class="section" id="used" aria-labelledby="used-heading">
      <div class="wrap">
        <div class="section-head"><p class="section-index">02</p><h2 id="used-heading">Where it's used</h2></div>
      </div>
    </section>
    <section class="section" id="run" aria-labelledby="run-heading">
      <div class="wrap">
        <div class="section-head"><p class="section-index">03</p><h2 id="run-heading">Run it locally</h2></div>
      </div>
    </section>
    <section class="section" id="stack" aria-labelledby="stack-heading">
      <div class="wrap">
        <div class="section-head"><p class="section-index">04</p><h2 id="stack-heading">Tech stack</h2></div>
      </div>
    </section>
    <section class="section" id="future" aria-labelledby="future-heading">
      <div class="wrap">
        <div class="section-head"><p class="section-index">05</p><h2 id="future-heading">Future scope</h2></div>
      </div>
    </section>
  </main>
  <footer class="site-footer">
    <div class="wrap"><p>Built by <a href="https://github.com/Siddhubn">Siddharth B N</a></p></div>
  </footer>
  <script src="script.js"></script>
</body>
</html>
```
