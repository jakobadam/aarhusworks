# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`aarhusworks` is Jakob Aarøe Dam's personal Jekyll blog, published at https://aarhusworks.com, hosted via GitHub Pages (this working copy is on the `gh-pages` branch). Posts live in `_posts/` as Markdown with Jekyll front matter (`title`, `author`, `categories`, etc.), using the `minima` theme.

A large, recurring share of the content is one long-running advocacy campaign: **"Giber Ringvej"** — a road-noise dispute between local residents (Giber Ringvej Gruppen, GRG, of which Jakob is a spokesperson) and Aarhus Kommune / Teknik og Miljø (MTM) over unmet VVM (environmental-impact) permit conditions (screening vegetation, noise-reducing pavement, and a ~20M DKK noise-mitigation pool). Posts, fact sheets ("faktaark"), hearing responses ("høringssvar"), and supporting PDFs about this campaign accumulate under `assets/giber-ringvej/` and related `assets/*stoej*`/`assets/mtm-modsvar*` directories. When editing anything in this area, match the existing register: precise, source-cited, Danish administrative/legal language — see `.github/agents/kommunal-modstander.md` for the adversarial-review persona used to pressure-test complaint drafts, and `assets/giber-ringvej/klage/README.txt` for how the complaint working-folder (`klage/`) is organized (source PDFs stay in `assets/`, referenced by URL, never copied into `klage/`).

## Commands

**Serve the site locally (Docker, recommended — no local Ruby needed):**
```powershell
./serve-it.sh
# or directly:
docker run --rm -it -v "${PWD}:/site" -w /site -p 4000:4000 -p 35729:35729 ruby:3.3 bash -c "bundle install && bundle exec jekyll serve --drafts --host 0.0.0.0 --livereload --force_polling"
```
Open http://localhost:4000 — the site live-reloads on file changes. The Gemfile is just `github-pages` and `webrick`, so the local build uses the same gem versions as GitHub Pages; `bundle update github-pages` follows a new release.

**Serve the site locally (native Ruby on Windows, no Docker — faster, and immune to WSL's port relay getting stuck on 127.0.0.1:4000 after sleep):**
```powershell
./serve-local.ps1            # -Port 4001 for another port
```
It uses RubyInstaller 3.3 with devkit in `C:\Tools\Ruby33` (override with `$env:RUBY_HOME`), deliberately not on PATH. The lockfile carries the `x64-mingw-ucrt` platform and the Gemfile `tzinfo-data` and `wdm` (file watching without polling; 0.2.0 or later, 0.1.x does not compile on Ruby 3.3) for Windows only; native gems compile with the devkit (OpenSSL headers: `ridk exec pacman -S mingw-w64-ucrt-x86_64-openssl`).

There are no automated tests, lint scripts beyond the pre-commit hook below, or CI build step in this repo — "does it build with Jekyll and render correctly" is the practical check.

The one exception is the Ankestyrelsen filing (`_posts/2026-08-26-anmodning-om-tilsynssag.md` and its tillæg, `_posts/2026-08-26-anmodning-om-tilsynssag-tillaeg.md`), which has `bin/check-anmodning.ps1` (`-Build` adds Jekyll build and rendered-output checks, `-Quotes` checks quotations against their PDFs) — see the `verify-anmodning` skill for what it checks and why. Note the trap it guards: Jekyll's default permalink includes `:categories`, so adding a category to an existing post moves its URL and 404s the published address. Both posts get a PDF in `assets/giber-ringvej/klage/` from `bin/anmodning2pdf.mjs`, which the pre-commit hook runs when either post is staged; the tillæg takes its KLADDE status and date from the anmodning. The timeline (`_posts/2026-11-24-giber-ringvej-tidslinje.md`) is no longer a bilag — it is a standalone, press-facing page (bilag 1 is now vejledning 9339), so it must not claim more than the anmodning — but it is in the hook too: for it and for the two filing posts the hook runs the quote check, which blocks the commit only on a quote that is verifiably wrong or not set in italics (house style: every quotation of a source is `*"..."*`, `<em>` in HTML, or a block quote), and the evidence cards. The comic-strip pages (`_posts/*-jakob-og-forvaltningen-*.md`, source drafts in `_drafts/stribe/`, images kept out of `_drafts/` because `jekyll serve --drafts` reads every file there as a post) get the same quote check and evidence cards. lint-staged runs with `--concurrent false`, so no step reads a post while `mermaid2svg.sh` rewrites it. The timeline keeps its layout skeleton (items, dates, track boxes, figures, the table) in HTML, but its text is Markdown in elements marked `markdown="span"`, with links written `https://aarhusworks.com/assets/...` as in the anmodning; its stylesheet is `assets/css/tidslinje.css`, loaded through the post's `css:` front matter. The quote check (`bin/check-quotes.py`, rules in `bin/quotelib.py`) also reads comments in PDFs and the external laws/ombudsman statements the posts link to, cached as text in `bin/kildecache/` (commit new files there); quotes confirmed by hand against a scan or paywalled source go in `bin/kilder-manuelt.json`. The same hook runs `bin/evidence-cards.py --stage`, which renders a highlighted crop of the source PDF page for every quote `check-quotes.py` verifies (`assets/evidence/<slug>/`, manifest in `_data/evidence/<slug>.json`, shown by `assets/js/evidence.js`); only new or changed quotes are drawn, and the post's Markdown is never touched. The hook prints, per post, how many quotations got a card and why the rest did not; the same per-quotation status, with a concrete list of what to check, is shown on the page in local builds only (`jekyll serve`), never on the published site.

## Mermaid diagrams in posts

`package.json`/`husky`/`lint-staged` wire a pre-commit hook (`.husky/pre-commit` → `npm run lint-staged`) that runs `bin/mermaid2svg.sh` on every staged `*.md` file. That script finds fenced code blocks tagged `mermaid` and appends a rendered SVG (via `mmdc`, the `@mermaid-js/mermaid-cli` package) directly after each block, wrapped in a `mermaid-svg` div closed by an end-marker comment. This means:
- The script matches the opening fence anywhere in a file, even inside running text, so never write the three backticks followed by the word mermaid literally in prose (this file included) — it rewrites the sentence. Describe it in words, as here.
- Rendered SVGs in committed Markdown are generated artifacts, not hand-written — don't hand-edit them; edit the mermaid source block and let the hook regenerate the SVG on commit.
- `npm install` is required once to get `mmdc` available for the hook to work.

## Site structure notes

- `_config.yml` — Jekyll site settings (title, url, theme `minima`, plugins `jekyll-feed`/`jekyll-redirect-from`). Not reloaded by `jekyll serve --watch`; restart the server after editing it.
- `_layouts/my.css` — custom stylesheet overrides on top of the `minima` theme.
- `assets/` — post images plus a large body of source PDFs/documents backing the Giber Ringvej and related traffic-noise posts (Aarhus Kommune noise action plans, VVM documents, hearing responses, court rulings, etc.). Posts link to these by URL (`https://aarhusworks.com/assets/...`) rather than embedding them.
- Front-page thumbnails and the author portrait are small WebP copies in `assets/thumbs/` and `assets/images/profil-128.webp`, mapped in `_data/thumbs.yml`. They are generated by `node bin/thumbs.cjs` (after a Jekyll build) and committed. Re-run it when a post adds or changes its first image; without it the feed falls back to the full-size image.
- `_site/` and `node_modules/` are build/dependency output — don't hand-edit.
