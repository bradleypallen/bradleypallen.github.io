# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a minimalistic personal website for Bradley P. Allen that uses GitHub Pages to serve a single-page academic home page at https://bradleypallen.org/. The site avoids the complexity of static site generators like Hugo or Jekyll by using a simple Python script to convert Markdown to HTML.

## Architecture

The site converts Markdown to HTML using GitHub's API:

1. **Content**: The main content is authored in `index.md` using Markdown
2. **Generation**: `generate_index_html.py` converts the Markdown to HTML by sending it to GitHub's API
3. **Styling**: The generated HTML is styled by a custom academic stylesheet, `resources/styles.css`
4. **Output**: The final HTML is written to `index.html` which serves as the homepage

`index.md` is organized as: an `#` name heading, an affiliation line, a quiet text link row
(Email · CV · Google Scholar · ORCID · PhilPapers · GitHub · LinkedIn), then `## Background`,
`## Research`, `## Funded Projects`, `## Talks & Media`, and `## Selected Publications`, closed
by `---` and a copyright line.

- **Funded Projects** entries are `**Title.** Role. [Funder](url), grant ID, years. Summary.` Use
  each funder's full name (Alfred P. Sloan Foundation, John Templeton Foundation), as both require.
- **Talks & Media** entries are list items that lead with a linked thumbnail:
  `[![alt](resources/images/thumbs/x.jpg)](url) **Title** — venue, D Month YYYY. [Slides](…)`.
  Keep them in reverse-chronological order with full dates.
- **Selected Publications** entries link the bold title to the DOI or canonical publisher
  URL (`[**Title.**](url) Authors. *Venue*, …`), with no trailing link labels.

### Markdown constraint — layout via CSS selectors

GitHub's Markdown API *sanitizes* its output: it strips `class`, `id`, `style`, and most raw
HTML, and it wraps every inline image (Markdown or raw `<img>`) in a link to itself. So keep
`index.md` Markdown. A few small tags such as `<sub>` survive the sanitizer and are used
sparingly (e.g. B<sub>BL</sub> in a talk title). `resources/styles.css` does all layout by
targeting the element structure GitHub generates:

- Headings come wrapped in `<div class="markdown-heading">…<a class="anchor">`; the anchors are
  hidden with `display: none`.
- The **headshot is not in `index.md`**. It is a CSS background on
  `.markdown-heading:has(h1)::before` (floated right; stacked above the name under 640px),
  which avoids the auto self-link GitHub adds to inline images.
- The affiliation line and link row are `.markdown-heading:has(h1) + p` and `+ p + p`.
- List items with an image (`li:has(img)`) are Talks entries: the thumbnail floats left. Flexbox
  can't be used here because the inline title/text/links would become separate flex items.
- Other list items keep a hanging indent (publications). `a strong` inherits the link color so
  linked publication titles read as links. A bullet rule for plain prose lists exists but no
  such list is currently on the page.

When changing the header or section order in `index.md`, re-check these selectors. The site
is a **single light theme**; there is no dark mode or theme toggle.

## Development Commands

### Generate the Site
```bash
python generate_index_html.py
```
This command:
- Reads `index.md` and substitutes the placeholders `{{YEAR}}` and `{{LAST_UPDATED}}` (today's
  date, e.g. "2 December 2026") used in the copyright line, so neither is ever hand-edited
- POSTs the Markdown to GitHub's Markdown API (`https://api.github.com/markdown`)
- Wraps the returned HTML fragment with the `PREFIX`/`SUFFIX` constants at the top of
  `generate_index_html.py`. `PREFIX` holds the `<head>`: charset, viewport, `<title>`, meta
  description, `favicon.ico`, the Apple touch icon, `resources/styles.css`, and the
  GoatCounter analytics snippet (cookieless, so no consent banner is needed)
- Writes the result to `index.html`

Note: the Markdown API is rate-limited for unauthenticated requests. The script reads `GITHUB_TOKEN` from the environment and authenticates when present (set automatically in GitHub Actions); locally it runs without a token but may hit rate limits.

### Install Dependencies
```bash
pip install -r requirements.txt
```
The only runtime dependency is `requests`. `ruff` and `mypy` are used for linting/type-checking (their cache dirs are present), but there is no test suite.

## File Structure

- `index.md` - Main content in Markdown format
- `generate_index_html.py` - Script that converts Markdown to HTML
- `index.html` - Generated HTML homepage (do not edit manually)
- `requirements.txt` - Python dependencies
- `resources/styles.css` - Custom academic stylesheet (single light theme)
- `resources/images/headshot.jpg` - Headshot, used as the CSS background beside the name
- `resources/images/thumbs/` - ~400px-wide JPG thumbnails for Talks & Media. Slide-deck
  thumbnails are rendered from a PDF page (`qlmanage -t` + `sips -Z 400`); video ones come from
  YouTube or the source article's `og:image`.
- `resources/*.pdf` - The CV (`Bradley_Allen_CV.pdf`, linked from the link row) and talk slide
  decks (`Allen_<Talk>_<Year>_slides.pdf`), linked with relative paths
- `favicon.ico` (16/32/48px) and `resources/images/apple-touch-icon.png` (180px) - Generated
  from the headshot
- `CNAME` - GitHub Pages custom domain. The canonical host is the bare `bradleypallen.org`

## Development Workflow

1. Edit content in `index.md`
2. Commit and push `index.md` changes
3. GitHub Actions automatically runs `generate_index_html.py` to update `index.html`
4. GitHub Actions commits the updated `index.html` and deploys to GitHub Pages

The generated `index.html` is automatically committed by GitHub Actions and should not be edited manually.
- Always do a pull from GitHub before doing a commit and push, as GitHub Actions make changes when deployments occur.
- Because the "Last updated" date is stamped at build time, a bot commit lands after almost
  every push, so a push often races it and is rejected. Fetch and merge `origin/master` with
  `-X ours` (the bot only touches `index.html`, which your local build regenerates) and push
  again.

## GitHub Actions Automation

The repository uses GitHub Actions to automate the build and deployment process:

- **Trigger**: Any push to the `master` branch
- **Process**: Automatically runs `generate_index_html.py` to convert `index.md` to `index.html`
- **Deployment**: Commits the updated HTML (as `github-actions[bot]`) and deploys to GitHub Pages
- **Manual generation**: You can still run `python generate_index_html.py` locally for testing, but it's not required for deployment

The workflow (`.github/workflows/generate_index_html.yml`) only commits when `git status --porcelain` shows changes, and includes a deliberate `sleep` before pushing the bot commit. This delay lets the initial Pages deployment start so the bot's push doesn't cancel an in-flight deployment (which previously caused spurious cancellation emails — see commit history). Do not remove the `sleep` without understanding this.
