# AGENTS.md — Musings

Operating manual for AI agents and contributors (Claude Code reads it through CLAUDE.md). Architecture: [APP.md](APP.md). Commands: [COMMANDS.md](COMMANDS.md). Releases and the full checklist: [the release skill](.claude/skills/release/SKILL.md).

---

## Quick facts

- **Stack:** Eleventy 3 (Nunjucks, markdown-it), Sveltia CMS in `/admin/`, plain CSS and JS; Node 24 from `.nvmrc`
- **Live:** https://musings.thedataareclean.com on GitHub Pages behind Cloudflare; `deploy.yml` builds and deploys on every push to `main`
- **Local dev:** `npm run dev` → http://localhost:8081
- **Content:** markdown in `src/ideas/`, `src/notes/`, `src/snaps/`; sections are listed once in `src/_data/site.json`
- **Checks:** `check.yml` runs `npm test` and `npm run build` (with the site and reader checks) on every pull request

---

## Before you push

- Run `npm test` and `npm run build` on a clean tree. `prebuild` only writes files for a version bump, so `git status` should be clean after. The build must exit with zero errors and both `postbuild` checks (`check-site.js`, `check-readers.js`) passing
- With the dev server running, `npm run check:a11y` finds no violations (CI can't run it)
- Check browser console — no JS errors, no 404s
- Test the golden path: home page loads → post opens → font/zoom dropdowns work → anchor links land below chrome

---

## Common traps

**`{#` is a Nunjucks comment delimiter**
Never write `{#` anywhere in a `.md` file — not in prose, not in code blocks, not in backticks. The parser silently consumes everything from `{#` to the next `#}`, truncating the page. `check-site.js` now fails the build on it. Use `{ #id }` (with a space) for `markdown-it-attrs` ID attributes.

**`feed.njk` must have `layout: false`**
Without it, XML output gets wrapped in the base HTML layout. `check-site.js` checks the front matter and that the feed parses as XML.

**Page breaks are the `{% pagebreak %}` shortcode**
It renders `<div class="page-break" role="separator">`; write it on its own line between paragraphs. The `hr` rules in `typography.css` stay scoped to `hr:not(.page-break)` so a hand-written `<hr class="page-break">` still works, but don't use that in content.

**`--chrome-h` is the sum of the four bars**
`--chrome-h` is `calc(--titlebar-h + --menubar-h + --toolbar-h + --ruler-h)` in `tokens.css` = 34 + 26 + 32 + 22 = **114px** (92px on mobile, where `--ruler-h` is 0). It follows the bars on its own; when a bar changes, update the figures in APP.md's token table. `scroll-margin-top` on headings depends on it.

**Page-break bleed breaks with a second grid column**
`.page-break` uses `width: calc(100% + var(--page-pad-h) * 2)` — only works when `.doc-layout` has `grid-template-columns: 1fr`.

**CSS `zoom` applies to `.app-canvas` only**
Sticky chrome (titlebar, menubar, toolbar, ruler, statusbar) lives outside `.app-canvas`. Moving chrome inside breaks sticky positioning.

**Session persistence is `sessionStorage`, not `localStorage`**
Font, text size, zoom and ¶ marks reset on a new tab or a fresh arrival by design. Do not upgrade to `localStorage` unless explicitly asked.

**CSS and JS URLs carry a per-build `?v=` stamp**
`base.njk` links `/css/main.css?v={{ assetVersion }}`, `/js/chrome.js?v=…` and `/js/comments.js?v=…`; an `eleventy.after` hook in `.eleventy.js` inlines `main.css`'s `@import`s into the built file, so there are no inner URLs to stamp. GitHub Pages (and Cloudflare in front of it) cache assets, so without the stamp a deploy can pair new HTML with an old script. Any new `<script src>` or stylesheet link needs the same `?v={{ assetVersion }}`. A new CSS file must be `@import`ed in `main.css` with a plain relative name, or the inlining skips it.

**Passthrough copies must be registered**
Any new asset directory or file needs a corresponding `addPassthroughCopy` in `.eleventy.js`. Missing entries silently 404 in production.

**The deploy commits back to `main` only for version bumps**
Permalinks are computed (`scripts/content.js` → each section's `.11tydata.js`), uploads keep the CMS's file name, and nothing else in `prebuild` writes to the repo. Keep it that way: every bot commit races the next CMS save ("The repository has been updated by someone else while saving"). Never add a `permalink:` line to a post, and don't reintroduce upload renaming. The commit step stays unscoped (`git add -A`) so nothing a build writes is left out.

**New posts default to `draft: false` in Sveltia CMS**
There is no separate draft pipeline — `draft` only hides a post from listings, tag pages and the feed; the URL still resolves once the file is on `main` (see `APP.md` → Drafts). Any new listing must drop drafts too (`filterDrafts` or the `published` filter): Eleventy's own `collections[tag]` includes them. The `draft` field in `src/admin/config.yml` defaults to `false`, so a new post publishes immediately on save unless you tick Draft first.

**Post URLs always go through `postUrl`**
`postUrl` in `scripts/content.js` is the one rule for a post's URL (slug with the filename's date, else the file stem): the directory data, `versions.js`, the snapshot pages and og:images all call it. `test/urls.txt` lists the URLs that must keep working; `check-site.js` warns on main and fails pull requests when one disappears. Refresh it with `node scripts/check-site.js --update-urls` only when a URL change is intended.

**Sections are listed once, in `site.json`**
`sections` (name, title, description, sigil) drives the scripts (`SECTIONS` in `scripts/content.js`), the collections, `postSigil` and `src/sections.njk`. Don't hard-code `ideas`/`notes`/`snaps` lists anywhere new.

**Images are resized at build time by Eleventy Image**
Every `<img>` in a built page becomes WebP at 640/1200/2000px with `srcset`, `width`/`height` and lazy loading (`_site/img/`). Write plain `![alt](/images/uploads/x.webp "caption")`; never hand-write `<picture>` or `srcset`. The feed keeps the original upload URL. The first image in a post is `loading="eager"` (`first_image_eager` in `.eleventy.js`).

**Tag URLs always go through `tagSlug`**
Every `/tags/` link, the tag page permalink and the og:image path use the `tagSlug` filter (shared with `generate-og-images.js`). Building a tag URL any other way breaks for a tag with a capital letter or a space.

**Post versions: snapshots live in `src/versions/` and must never be hand-edited or regenerated**
Once `snapshot-versions.js` writes `src/versions/{section}/{stem}/v{n}.md`, that file *is* version n; it is only ever created, never rewritten. Its URL isn't stored: `src/versions/versions.11tydata.js` puts it under the post's current URL. Snapshots carry `postTags`, not `tags`, so they stay out of tag collections, listings and the feed; keep it that way. Renaming a post file orphans its snapshots (the folder is keyed by file stem), so move `src/versions/{section}/{stem}/` with it. See `APP.md` → Post versions.

**The edit note is built once, for the page and the feed**
`src/_includes/version-notes.njk` holds the edit note's macros (the `[*]` mark, the latest version's line and footnote, the note-or-"Edited on" fallback); `doc.njk` and `feed.njk` both import it, so change wording there, not in either template. The feed passes `site.url` as `base` for absolute links and gets an inline `*` marker, since feed readers drop the site CSS. `withVersionFootnote` builds its markup from markdown-it-footnote's own renderer rules; don't hard-code `<section class="footnotes">` strings. The `#fn-version`/`#fnref-version` ids must stay unique: a post's own footnotes are numbered, so they can't clash.

**`src/images` is a symlink — Sveltia CMS config must use the real path**
See `APP.md`'s Passthrough copies section for why `media_folder` in `src/admin/config.yml` must point at `images/uploads`, never `src/images/uploads`.

**og:image generation never *ships* Arial or Georgia**
Satori needs a real font file and has no fallback. Never commit an Arial or Georgia `.ttf` (proprietary); `scripts/og-fonts/` carries the OFL substitutes Arimo and Gelasio (not Tinos, a Times clone). A local system copy may be read at render time, never committed. Draw any glyph the font lacks (`→`, `▾`) as inline SVG. Background in `APP.md` → OG images.

**Page chrome inside a post sits in `<footer>`s, for reader views**
Reeder, Safari Reader and blogroll apps that pull a post from its page (Readability, Mercury) drop a heading that repeats the title and every `<footer>`, on every pass. So in `doc.njk` the title is an `<h1>`, and the site nav, the meta/tags lines and the post nav each sit in a `<footer>` with `display: contents` (no box, layout unchanged). Anything new that isn't the post's content goes in one too. The wrapper is `<div class="doc-head">`: not a `<header>` (it can't hold a footer) and no "header" in its class, which Readability's first pass strips. Spacing rules that cross it use `.doc-head:has(+ …)` in `components.css`. `check-readers.js` (postbuild) fails the build if any of this regresses; fix the markup, never the check. Posts are also an `h-entry` (microformats2: `p-name`, `p-summary`, `dt-published`, `p-author`, `p-category`, `u-url`, `e-content`) and carry a `BlogPosting` JSON-LD block in `base.njk`; keep those classes when editing `doc.njk`. A margin note's card header gets its text from CSS (`data-text`), so raw-HTML readers don't show "AArpit16 Oct".

**The comment rail lives in `<main>`, never inside `.doc-page`**
`.doc-page` has `overflow-x: clip`, so anything positioned past the page edge is cut off. `src/js/comments.js` appends the rail to `<main>` (`position: relative` on `.app-canvas > main` in `doc-chrome.css`) at `left: calc(100% + var(--comment-gap))`. It also works in the canvas's own unzoomed coordinates (it divides by `canvas.style.zoom`), which is why it stays aligned under the zoom dropdown. Moving the rail inside the page, or dropping `position: relative` on `main`, clips or misplaces every comment.

**`eleventyComputed` strings autoescape**
A computed value like `title: "{{ x.data.title }}"` is rendered by Nunjucks, which escapes it, and the template escapes it again: `&` shows as `&amp;`. Add `| safe` inside computed strings (see `changes.njk`, `tags/index.njk`).

**Storage goes through `store` in `chrome.js`**
`sessionStorage` throws when the browser blocks site data, and one uncaught throw stops every chrome control. Use `store.get` / `store.set`, never `sessionStorage` directly. The one exception is the head script in `base.njk`, which runs before `chrome.js` and wraps everything in its own `try`.

**Browser zoom shortcuts belong to the browser**
Cmd/Ctrl +, - and 0 are not intercepted; the site's own zoom is the toolbar dropdown and the Help menu. Don't add the key handler back: people who need larger text rely on the browser's zoom.

**`--chrome-h` can't be read from JS**
It's a `calc()` of other custom properties, so `getComputedStyle(...).getPropertyValue('--chrome-h')` returns the literal string `calc(34px + …)` and `parseFloat` gives `NaN` (which `|| 0` then hides as zero). `comments.js` measures the bottom of `.app-toolbar` and `.app-ruler` instead. Any new script that needs the sticky-chrome offset should do the same.

**`@page` margin boxes can't read custom properties**
The print footer in `print.css` sets its font and colour on `@page` with literal values (`8pt Arial…`, `dimgray` for `--color-muted`) because margin boxes don't inherit `:root` variables. The three empty `@top-*` boxes are load-bearing: they claim the top margin so Chromium doesn't print its own date and title there when "Headers and footers" is ticked. Safari and Firefox ignore margin boxes and print their own.

**Margin notes go *after* their paragraph, and must not break the indent**
Write `{% marginnote %}` directly after the paragraph it belongs to; `comments.js` looks for the phrase in the block before the note. The hidden note stays between paragraphs, so the indent rule in `typography.css` has to see past it (`p + .margin-note[hidden] + p`). Any new element hidden between paragraphs needs the same treatment.

**A margin note must stay readable without the script**
The shortcode renders a plain inline `<blockquote class="margin-note" role="note">` with a visually hidden "Note on “phrase” · date" label and an `aria-hidden` card header, so reader views (which strip `<aside>` and ignore the site CSS) show it like the feed does; the script only *hides* the ones it built a card for, via the `hidden` attribute, so a note that couldn't be anchored stays visible. `base.njk` also sets `html.comments-pending` in the head to stop a flash before the script runs — a 3s timer clears it if the script never loads. `print.css` re-shows hidden notes with `.margin-note[hidden] { display: block }`. If you change any of these, keep the guarantee: no JS, print and feed readers all show every note inline.

---

## Review triggers

When adding a **new CSS custom property**: add it to the token table in [APP.md](APP.md). Never hardcode a value that has a token.

When adding a **new shortcode**: document it in [APP.md](APP.md) under Shortcodes.

When adding a **new shortcode or body convention** an author types by hand: also add an editor component to `src/admin/editor-components.js`, with a `pattern` that matches exactly what its `toBlock` writes.

When adding a **new npm script**: add it to [COMMANDS.md](COMMANDS.md).

When changing **permalink or slug logic**: update [APP.md](APP.md) — these are URL-stability decisions. `postUrl` in `scripts/content.js` is the only place it lives.

When shipping **any change a reader can see** (feature or fix): add an entry to [CHANGELOG.md](CHANGELOG.md) under UNRELEASED.

When changing **any chrome element height**: update the `--chrome-h` figures in APP.md's token table (the token itself is a `calc()`).

When changing **markdown rules, `htmlDiff`, `rssContent` or an editor component**: add or update a case in `test/site.test.js`.

---

## Constraints and guardrails

- `--font-ui` is always Arial — do not change
- `--font-doc` is the only font the toolbar's font dropdown changes
- All chrome is `aria-hidden="true"`
- `doc-chrome.css` is the only file permitted to hardcode hex colours
- The site is deliberately unindexed (`robots.txt`, `noindex` meta) — don't change it unless asked
- No Nunjucks tags (`{% %}`) in content `.md` files except the shortcodes (`callout`, `marginnote`, `pagebreak`)
- No `{#` anywhere in `.md` files
- `atomDate` uses UTC ISO 8601 — do not apply IST to feed timestamps
- `site.url` in `site.json` must have no trailing slash

---

## Standard

This site follows the shared site standard (the `site-standard` skill: rule ids D, T, C, U, P, A, S, Q, R, V, B, Y). Opt-outs:

- **T2:** `doc-chrome.css` may hardcode hex colours (see Constraints).
- **S4:** no `npm audit` gate in CI: the high advisories in `domutils` (through Eleventy and the article extractor) have no fix, and only parse this site's own content at build time.
- **S1:** security headers can't be set on GitHub Pages; a Cloudflare response-header rule would do it.

---

## Shipping a release

Semver; every version gets an annotated tag; only a **major** version (`vX.0.0`) also gets a GitHub release, whose notes are its CHANGELOG block; minor and patch versions are tags only (`scripts/release-notes.sh X.0.0`). Before pushing or cutting a release, use the `release` skill (`.claude/skills/release/SKILL.md`): pre-push checklist, version-bump policy, tagging, and commit convention.

**Branches and PRs (V6):** a branch is `type/area-what`, lowercase with hyphens (`feat/series-picker`, `fix/menu-overlap`, `chore/standard-rollout`), with `type` one of `feat` `fix` `docs` `chore` `perf` `a11y` `refactor` `release`. One PR, one purpose; the PR title is `Type: what changed`. Delete the branch after merge.
