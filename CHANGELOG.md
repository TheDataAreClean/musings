# CHANGELOG

Version bump policy and entry prefixes: see the [release skill](.claude/skills/release/SKILL.md).

---

## UNRELEASED

---

## 2027-01-01 (v4.7.5)

- fix: a margin note now highlights a phrase that runs across a link or italics, instead of marking the whole block

---

## 2027-01-01 (v4.7.4)

- fix: the CMS no longer shows a quote and the paragraph after it as a "Quote with source" form with raw markdown in it; that insert-menu item is gone, and an image followed by a paragraph with two italic phrases is no longer read as a captioned image

---

## 2027-01-01 (v4.7.3)

- fix: pasting formatted text into the CMS body editor no longer turns paragraphs, quotes and images into empty insert-menu forms; the body hint says to paste Markdown source in Edit in Markdown

---

## 2026-12-24 (v4.7.2)

Site standard rollout: accessibility fixes, hover rules and checks around the deploy.

- change: `npm run check:a11y` scans five pages with axe at 1440 and 390 wide; it found and this fixes a home page and 404 with no `<h1>` (the site title is now the heading), tag links inside a paragraph told apart from the text by colour alone (now underlined), and code blocks a keyboard user couldn't scroll (they take focus)
- change: hover styles apply only on devices that can hover (`@media (hover: hover)`), so a tap no longer leaves a menu or link looking hovered; the menu, dropdown and option hovers keep their look on desktop
- docs: the working rules are in `AGENTS.md`, the cross-tool convention; `CLAUDE.md` imports it (`@AGENTS.md`) and holds only Claude-specific notes
- docs: CLAUDE.md gains Quick facts and Standard sections to match the other sites; every version is tagged and only majors get a GitHub release (`scripts/release-notes.sh` prints a version's block as its notes)
- change: the deploy runs the tests before building and checks the live home page afterwards; `.gitignore` covers secret files, and `.editorconfig` records the indent

---

## 2026-12-02 (v4.7.1)

- fix: printing a post with margin notes on a narrower window no longer leaves empty space on the right; the text uses the full page width.

---

## 2026-11-25 (v4.7.0)

- add: a post can be moved to another section from the CMS (new "Section" field). Its old link stops working.

---

## 2026-11-25 (v4.6.1)

- chore: CMS upgraded to Sveltia 0.272.0. HEIC photos now convert to WebP in the editor, so the build-time HEIC script and its bot commit are gone (a HEIC added outside the CMS fails the build by name).
- chore: CMS entry lists open newest first, and the built-in image caption field is off (the "Image with caption" insert is the way to add one).
- docs: the Reference page now says photos, HEIC included, are converted to WebP in the editor before they are saved, not at build time.

---

## 2026-11-23 (v4.6.0)

- change: photos load much faster, especially on phones. Each image is now served at the size the screen needs (a photo that was 4.3 MB is about 400 KB on a phone), reserves its space before it loads, and loads only as you scroll to it.
- fix: Cmd/Ctrl +, - and 0 zoom the whole window again, as in any other site. The page zoom is still in the toolbar and the Help menu.
- fix: a chosen font or text size no longer flashes back to the default for a moment when you open the next page.
- fix: saving a post with photos in the CMS no longer triggers a follow-up commit from the deploy, which caused "The repository has been updated by someone else while saving" on the next save.
- chore: one stylesheet and one cached script instead of seven stylesheets and a script repeated in every page.
- chore: post URLs are computed instead of written into each post; uploads keep the name the CMS gives them; unused uploads removed.
- chore: pull requests are built and checked before merge; the build now also checks the feed, every internal link and image, drafts, and that old URLs still work; unit tests for the markdown, diff, feed and CMS insert menu.
- chore: re-running a failed deploy works; CI downloads about 400 MB less per deploy; dependencies patched; Dependabot added.

---

## 2026-11-17 (v4.5.3)

- fix: images inside bullet points sit closer to their text and to the next bullet, on the page, in print and in the feed.

---

## 2026-11-15 (v4.5.2)

- fix: image captions now show in feed readers that hide the caption element; the RSS feed writes each caption as a small grey line under its image.

---

## 2026-11-15 (v4.5.1)

- fix: a bullet that ends in an image now shows the image under its text with its caption, instead of an uncaptioned image after the text.

---

## 2026-11-15 (v4.5.0)

- add: an image written inside a bullet's line of text now stays in the line, sized to the text, instead of breaking the line in two. A bullet that is only an image, or an image on its own line, still shows full width.
- fix: images and links in the RSS feed now use full web addresses, so they show in feed readers that cannot resolve a site-relative path.

---

## 2026-11-14 (v4.4.2)

- fix: the sign-off at the end of every RSS entry now reads "You have reached the end. More at musings.thedataareclean.com. Try a random post, or subscribe via RSS."

---

## 2026-11-07 (v4.4.1)

- chore: a deploy that hangs on GitHub Pages now stops after 5 minutes instead of blocking the ones queued behind it.

---

## 2026-11-07 (v4.4.0)

- docs: `/reference/` brought up to date: paragraph indent, quotes that keep line breaks, edited posts and versions, the CMS insert menu, how to write callouts and margin notes (with dates), and a fixed internal-link example and image caption note.
- add: `/style/` now shows quote, code, table, section break, footnotes, the edit note and post marks, and each component links to its syntax on `/reference/`.
- add: /random takes you to a random post from ideas, notes or snaps, and the end of every RSS entry links to it.
- fix: margin notes now show beside the page from 1052px wide (was 1262px); the page slides left to make room.
- fix: About no longer shows the "← All posts" / "More ideas →" links at the bottom.
---

## 2026-10-25 (v4.3.1)

- add: the CMS body editor has an insert menu for margin note, callout, page break, footnote marker and text, image with caption, and quote with source, so none of them have to be typed by hand.
- docs: Sveltia CMS is loaded at a pinned version instead of the latest release.
- change: the links at the bottom of a post are swapped, with "← All posts" on the left and "More notes →" (or ideas, snaps) on the right.
- fix: on a post's "what changed" page, the footnote's "Red is removed, green is added" is now shown in the same red strikethrough and green underline as the edits, so it reads as a key.

---

## 2026-10-24 (v4.3.0)

- add: posts carry microformats (h-entry) and schema.org data, so IndieWeb readers, blogrolls and reader views get the title, summary, date, author and tags from the post itself rather than guessing.
- chore: every build now checks how each post reads in reader apps (Readability, Mercury, article-extractor, h-entry) and stops the deploy if the nav, meta line or page address leaks in, or a margin note goes missing.
- fix: apps that pull a post from its page instead of the feed (Reeder reading a blogroll, Safari Reader) show just the post, not the title twice, the nav, description and meta line. The title is now a heading, and the nav, meta line, tags and the "More …/All posts" links sit in footers, which reader views drop. Posts also carry their publish date for those apps.
- fix: margin notes show up in those reader views too, set apart as a quote with a "Note on “phrase” · date" label like in the feed, instead of being dropped, and the page's address no longer appears as the last line of the post there (it still prints at the end of a printed page).
- fix: a snap with only a photo no longer says "0 words · 1 min read" under its title or in the status bar.

---

## 2026-10-17 (v4.2.0)

- add: HEIC photos (the iPhone default) can be uploaded; they're converted to WebP like any other image. Until now a HEIC upload stopped the deploy.
- docs: CHANGELOG entries added for v3.0.1, v3.0.2, v3.1.0 and v3.3.2, which were tagged but never written up; v3.0.0 dated to its tag (19 Apr).
- content: About now says "The chrome menu bars around the page are not just decoration."
- docs: every doc checked against the code. Fixed what was stale (upload naming, og:image, prebuild count, the `/reference/` quote and heading examples), added rules for computed titles and storage to CLAUDE.md, cut duplication, and made `{% pagebreak %}` the one way to write a page break.
- fix: with the version history open, moving the pointer across File or Help no longer closes it and opens that menu.
- fix: a revised post's titlebar never shows "Edited" or "Version of" with no date; it falls back to the save state.
- fix: "Earlier versions" in the footnote follows its link if the titlebar has no version menu, instead of doing nothing.
- fix: a changes page or tag page whose title has an `&` or an apostrophe no longer shows it as `&amp;` or `&#39;`.
- fix: the link preview image of a revised post shows "Edited [date] ▾" in its titlebar, like the page.
- fix: an upload gets its final file name on the build that converts it, instead of being renamed again on the next build (which also left a second auto-commit). The same image uploaded twice shares one WebP file.
- fix: earlier versions of a post keep their images when an upload is renamed (for example after a slug change).
- fix: an image that can't be converted (a damaged file) stops the build with a message naming the file.
- fix: the font, size, zoom and menus still work when the browser blocks site storage.

---

## 2026-10-17 (v4.1.0)

- add: on a revised post, the top right of the titlebar shows "Edited 16 Oct, 2026 ▾" in place of "All changes saved" ("Version of …" on an earlier version), and opens the version history. It shows from two versions up. It replaces File → Version history, and the footnote's "Earlier versions" now opens it.

---

## 2026-10-17 (v4.0.1)

- fix: a footnote's ↩ back-link now lands on its marker in the text below the app chrome, instead of hidden under the toolbar. Every anchor on the page does the same.
- fix: lines in a quote written without a blank line between them now break onto new lines, as they look in the CMS (lyrics, verse). Elsewhere a single line break still joins lines.
- change: the edit note ("This post was edited on …") has the same bar and padding as every other quote on the page, and in the feed.
- change: the edit note's footnote always says "Earlier versions" and opens File → Version history, even when a post has only two versions (it used to say "Original" and go to the original).

---

## 2026-10-16 (v4.0.0)

- add: post versions. A post can now be revised in public. In the CMS, bump **Version** and write a one-line **What changed** in the same save as the first edit. The post's URL always shows the latest version; each earlier version stays readable at `{post}/v1/`, `{post}/v2/`, … and each edit has a "What changed" page (`{post}/v1/changes/`) with additions underlined in green and removals struck out in red.
  - On the page, a quoted line under the tags says "This post was edited on 15 Oct, 2026[*]". The [*] goes to a footnote at the bottom with the note and links to what changed and the original. Earlier versions and changes pages say what they are the same way ("This is the original version of this post, from …", "These are the edits made on …").
  - In the app chrome, File → Version history lists every version by date. The titlebar and the browser tab title stay as they were.
  - In post lists, a revised post shows its latest date, marked "(updated)".
  - In the feed, a revised post keeps its entry, gets a new updated date, and carries the same edit line and footnote.
- change: every date a reader sees now reads like "15 Oct, 2026" (September is "Sept"): post lists (which used `2026-10-15`), post pages, the version menu, margin notes and the feed.

---

## 2026-10-16 (v3.10.5)

- fix: draft posts no longer show on tag pages or count towards a tag's "N posts tagged" line (on the page and in its og:image). Tag pages now page over a new `tagList` collection built from published posts only.
- fix: tag links are built one way everywhere (`tagSlug`), so a tag with a capital letter or a space no longer links to a missing page from the section lists.
- chore: the code-block and warning-callout backgrounds are now tokens (`--color-code-bg`, `--color-warning-bg`); removed four unused filters; `markdown-it` is now a direct dev dependency.
- docs: APP.md, CLAUDE.md, README, COMMANDS, FUTURE and the release skill brought in line with the code (drafts, generated pages, passthrough list, filters, tokens, crawler policy, release flow).

---

## 2026-10-16 (v3.10.4)

- fix: after a deploy, a browser could pair the new page with its cached copy of the old stylesheet or comments script for up to 10 minutes (that is how margin notes briefly highlighted the wrong paragraph after v3.10.2). CSS and JS links now carry a per-build `?v=` stamp, so every deploy loads fresh files.

---

## 2026-10-16 (v3.10.3)

- fix: margin notes in the RSS feed no longer show as a jumbled "AArpit16 Oct" line. Each note is now a quoted aside labelled "Note on “phrase” · date" right after its paragraph.

---

## 2026-10-16 (v3.10.2)

- change: a margin note now goes *after* the paragraph it is about in the Markdown, not before it, so the source, feed readers and no-JS pages read text first, note second. Existing notes are moved; the phrase is now looked for in the paragraph before the note.
- fix: a paragraph that follows a margin note now gets the same first-line indent and tight spacing as any other follow-on paragraph. The hidden note left behind in the text broke the "paragraph after paragraph" rule, so those paragraphs started flush with a bigger gap above.

---

## 2026-10-11 (v3.10.1)

- chore: faster publishes. CI now builds on Node 24, which the runner already has, instead of downloading Node 20 on every run. Build and deploy run as one job instead of two, and the deploy actions moved to their Node 24 versions, so the Node 20 deprecation warning is gone. A publish now takes about 30s from push to live, down from 35–40s. Site output is unchanged.

---

## 2026-10-11 (v3.10.0)

- content: About now explains the three kinds of posts (ideas, notes, snaps) with their list marks, shows tags as highlights, points to the home page and RSS, links Reference and Style under "How it is put together", and hints that the chrome works.

- feat: the doc chrome now works. File menu (random post from a new `/posts.json`, all posts, copy link, RSS, print / PDF, close tab) and Help menu (zoom shortcuts, About); the style picker becomes an Outline of the post's headings; ¶ shows formatting marks; the 12 ▾ picker sets document text size, including the meta line, tags, captions and post nav (new token `--doc-scale`). Font, text size, zoom and ¶ now carry across pages during a visit but reset on a fresh visit (typed URL, bookmark or link from another site); the status bar shows page x of y, word count and read time.
- fix: print / PDF now looks like the page on screen: no more "(/path/)" after every link, link colours, tag highlights and the document font are kept, and the page has A4 margins matching the on-screen page. Printed pages also get a footer (Musings · page x / y), end with the page's address, drop the site nav links, keep photos on the same page as their post (max 110mm tall), avoid single stranded lines, footnotes no longer start a new page, long code lines wrap, margin notes keep their highlighted words and print after their paragraph with matching numbered badges, and Chromium's own date/title header is kept out of the top margin.
- fix: the four alignment icons were all the same ⇄ glyph and the indent arrows were the wrong shape; all six are now inline SVGs. On mobile the toolbar no longer cuts off the zoom control (B/I/U/S and A ▾ hide) and the status bar drops the language cell.

---

## 2026-10-10 (v3.9.0)

- feat: the desktop page is now one screen tall instead of a full A4 sheet, and on posts the "More …" / "All posts" links sit at the bottom of the page under a thin rule, so a short post no longer ends with the links floating above a blank half-page. Applies on mobile too. Long posts are unchanged.
- feat: every feed entry now ends with a short sign-off linking back to the site and the RSS feed. `og:title` on post pages is now just the post title (the blog name is already in `og:site_name`), so readers and link previews that pull the page title no longer append " | Musings | TheDataAreClean".

---

## 2026-09-20 (v3.8.0)

- feat: margin notes are now document comments. On wide screens each note is a card on the grey desk beside the page, level with the words it is about (hover or focus joins them with a line; overlapping cards push apart); on narrow screens it opens from a bottom sheet with prev/next when you tap the highlight. `{% marginnote "phrase" %}` highlights that phrase in the next paragraph; without an argument the whole paragraph is the anchor. Without JS, in print and in the feed it stays an inline boxed note. New `src/js/comments.js` (registered passthrough), tokens `--comment-w` / `--comment-gap`, and an author + date header on every note (author from `site.json`).
- fix: margin notes no longer flash inline before turning into cards (`html.comments-pending`, cleared by the script or a 3s timer); the phrase highlight has no extra padding; the note badge is a real button with a larger tap area and is never placed inside a link; anchors are described by their cards in the rail and act as buttons in the sheet. `/style/` rebuilds under `npm run dev` when `tokens.css` changes, and `tokens.js` now files multi-line group comments correctly and fails the build on anything it can't read.
- feat: `/reference/` — the formatting reference is now a standalone page (moved out of `/ideas/`, so it no longer appears in the ideas list, tag pages or the feed). Its margin-note section now demonstrates the comment behaviour.
- feat: `/style/` — design tokens and components, read from `tokens.css` at build time (`src/_data/tokens.js`).
- feat: `doc.njk` accepts `hidePostNav: true` to omit the "More ideas / All posts" footer on standalone pages.
- feat: `/reference/` and `/style/` get generated og:image cards (`scripts/generate-og-images.js`), like the other standalone pages.
- fix: the admin tab title no longer cycles through "Musings CMS" → "Sveltia CMS" → the URL. `src/admin/index.html` puts the `<title>` back whenever Sveltia changes it (a MutationObserver on the element, not an override of `document.title`).
- removed: `/ideas/2026-03-01-formatting-reference/` (moved to `/reference/`, no redirect).

---

## 2026-09-06 (v3.7.4)

- design: headings in doc body now carry the same bottom margin as a paragraph (`--space-4`) — previously `margin-bottom: 0`, so the gap after a heading collapsed to nothing (the following paragraph's own top margin is zeroed by the `h + p` rule, same convention as lists/blockquotes/pre/hr/figure). Spacing after a heading now matches spacing between paragraphs.

---

## 2026-09-05 (v3.7.3)

- fix: the deploy workflow's "Commit generated content changes" step scoped `git status`/`git add` to `-- src/` only, but `src/images` is a symlink — writes prebuild scripts (e.g. `convert-webp.js`) make through it land at the real path `images/...`, outside `src/`. A converted upload was left unstaged, so the auto-commit's `git pull --rebase` failed on "unstaged changes" and the deploy silently didn't ship. Step now stages the whole working tree (`git add -A`) instead.

---

## 2026-09-05 (v3.7.2)

- fix: the browser-tab `<title>` still used the old em-dash + shortTitle format after `og:title` was unified to `{Page Name} | Musings | TheDataAreClean` — the two had drifted apart. `<title>` now uses the identical format, byte-for-byte, on every page.
- feature: 404 now has a real `og:image` (title "404", description "This page doesn't exist.", pulled from its own on-page text). `ogImageSlug` now strips a trailing `.html` too — 404's `page.url` is `/404.html` (its permalink has no trailing slash, unlike every other page), which would otherwise slug to a colliding `404.html.png`.

---

## 2026-09-05 (v3.7.1)

- feature: `og:image` generation extended to every page type — home, the three section indices (with their real sigils), every tag page (title highlighted like the real `<mark>{{ tag }}</mark>`, description a live-computed post count), and About. Gating in `base.njk` switched from `ogType == "article"` to a new `ogImageExists` check, so image coverage is decoupled from `og:type` and any page the generator covers gets the tags automatically.
- fix: About page previously had a broken `og:image` (referenced a PNG that was never generated, 404ing in link previews) — now generates a real one.
- fix: every tag page (`/tags/{tag}/`) previously shared one identical, generic `<title>`/`og:title`/description across all of them — now each has its own via `eleventyComputed`.
- design: `og:title` format unified to `{Page Name} | Musings | TheDataAreClean` across every page (was an inconsistent mix of em-dash and pipe separators, and the 404 page said "Page not found" instead of "404").
- design: section index pages (`/ideas/`, `/notes/`, `/snaps/`) and About now have real `og:description`s pulled from their own on-page content, instead of falling back to the generic site-wide description.
- infra: `images/og/` now mirrors each page's own URL hierarchy (`images/og/ideas/2026-08-15-grandmother.png`, `images/og/tags/family.png`) instead of one flat directory of hyphenated filenames.

---

## 2026-09-05 (v3.7.0)

- design: Georgia is now the document body's default font (`--font-doc`), switchable to Arial via the font dropdown — was the reverse. `--font-ui` (chrome) is unaffected, still always Arial.
- feature: per-post `og:image` — generated at build time (`scripts/generate-og-images.js`, new `prebuild` step) as a real screenshot of the site's own doc-chrome (titlebar, title, description, tags), not a generic social card; wired into `base.njk` for pages using `doc.njk` (`ogType: article`), `twitter:card` upgraded to `summary_large_image` for those pages
- design: post tags moved to their own line below the date/read-time/section-label line; the section label lost its yellow highlight to visually distinguish "type of post" from topic tags
- docs: removed a stale `CLAUDE.md` trap entry describing the Obsidian Git plugin as part of the deploy workflow, and an Obsidian mention in `APP.md`'s images-symlink explanation — Obsidian-based authoring was dropped
- chore: standardized front-matter field order across all 25 posts to `title`, `description`, `date`, `tags`, `slug`, `permalink`, `draft`
- chore: `draft: false` made explicit on all 24 existing posts (previously implicit-by-omission on most)
- infra: `src/images` is now a symlink to a top-level `images/` directory instead of a real nested folder
- fix: Sveltia CMS `media_folder` pointed at `src/images/uploads`, which resolves locally through the symlink above but 404s via GitHub's Contents API (symlinks aren't traversed) — media wasn't showing in the CMS; pointed at the real path `images/uploads` instead
- fix: reverted an incomplete migration off Sveltia CMS to Obsidian-based authoring — `src/admin/` was restored, unused `obsidian-templates/` removed, docs (`APP.md`, `README.md`, `CLAUDE.md`) corrected back to describe Sveltia as the authoring path

---

## 2026-08-02 (v3.6.1)

- fix: `nav.njk` — site nav (`Home · Ideas · Notes · Snaps · About · RSS`) now a semantic `<nav>` element instead of `<p class="doc-nav">`, so readability-style content extractors (used by RSS readers' "fetch full page" fallback for sparse entries) correctly exclude it instead of folding it into extracted article content
- docs: `CLAUDE.md` trimmed of codebase-derivable content (stack facts, file map, a fact already in `.gitignore`)
- chore: pre-push checklist and release workflow moved from `CLAUDE.md` into `.claude/skills/release/SKILL.md`, loaded on demand instead of every session

---

## 2026-08-02 (v3.6.0)

- feat: `deploy.yml` — CI now auto-commits `prebuild`'s output (WebP conversions, backfilled dates/permalinks) back to `main` after every build, so generated content no longer requires a manual local build-and-push cycle to land in the repo
- infra: `deploy.yml` permissions scoped per-job instead of workflow-wide — only `build` holds `contents: write` (needed for the auto-commit), only `deploy` holds `pages`/`id-token: write`
- fix: `deploy.yml` auto-commit step rebases (`git pull --rebase`) before pushing, so a concurrent push (e.g. from Sveltia CMS) doesn't fail the build

---

## 2026-08-02 (v3.5.0)

- feat: `robots.txt` added — disallows all crawlers, with explicit entries for named AI/LLM crawlers (GPTBot, ClaudeBot, CCBot, Google-Extended, PerplexityBot, and others)
- feat: sitewide `<meta name="robots" content="noindex, nofollow, noarchive, noimageindex">` added to `base.njk`

---

## 2026-08-02 (v3.4.1)

- fix: doc-body paragraph spacing — consecutive paragraphs (`p + p`) now have a small 8px gap instead of sitting fully flush against the indent

---

## 2026-07-20 (v3.4.0)

- feat: post nav — prev/next title arrows replaced with "← More [section]" and "All posts →" links
- feat: section name shown as first tag in post meta line, linking to the section index
- feat: RSS feed — post description now rendered as visible text at the top of each entry's content, not just the `<summary>` field
- fix: blockquote styles — left border, even padding, inter-paragraph spacing corrected
- fix: `backfill-permalink.js` — an empty/blank `slug` field (e.g. `slug: ''`, which Sveltia CMS writes when the field is left blank) is now treated as unset instead of producing a malformed permalink like `/snaps/2026-05-04-/`
- fix: RSS feed — images/figures now get inline spacing since feed readers don't load `main.css`
- chore: removed empty `src/fonts/` passthrough from Eleventy config
- content: "Tis the day!" and "Noted" — cleared stray empty `slug` field left by Sveltia CMS
- content: "Why do something?" moved from Ideas to Notes; permalink updated to `/notes/2026-07-11-vizchitra-2026/`

---

## 2026-05-10 (v3.3.2)

- update: first version of the post nav, blockquote styles, and the section as the first tag in the meta line (all reworked in v3.4.0)

---

## 2026-05-03 (v3.3.1)

- fix: image filenames now use the post's `slug` front matter field (e.g. `2026-05-02-year-offline-{hash}.webp`) instead of the raw filename stem; falls back to filename stem when no slug is set
- fix: `convert-webp.js` renames existing WebP uploads that don't match the naming convention, in addition to newly converted files
- content: "FY 2025-26, offline" — blob image placeholders replaced with uploaded photos, typo fixed, photos link added

---

## 2026-05-02 (v3.3.0)

- feat: draft support — `draft: true` in front matter hides a post from home feed, section pages, and RSS while keeping the URL live for preview; `Draft` toggle added to Sveltia CMS for all three sections
- feat: RSS content footer — post tags rendered as visible text at the bottom of each Atom entry
- feat: slug → permalink backfill — `scripts/backfill-permalink.js` (runs as part of `prebuild`) writes a `permalink` into front matter when `slug` is set; date prefix is preserved from the filename
- fix: HEIC image support — `convert-webp.js` now converts HEIC uploads to WebP alongside JPEG/PNG
- fix: markdown image references automatically updated to `.webp` paths after conversion, so posts always reference the file that exists
- fix: `<img>` fallback in `<picture>` element now uses the original source path (not the `.webp` path), so images degrade correctly before conversion runs
- fix: broken `*.11tydata.js` directory data files (silently ignored by Eleventy 3.x) replaced with correct `.json` files; layout and tags were not being applied to any post

---

## 2026-05-01 (v3.2.1)

- feat: subtitles on Notes, Ideas, Snaps index pages via `doc-description` class
- fix: RSS link now appears on all section index pages (was home-only)
- fix: about page no longer shows date, word count, or tags (`hideMeta: true`)
- refactor: home subtitle moved from markdown body to `description` front matter

---

## 2026-05-01 (v3.2.0)

- infra: date backfill system — `scripts/backfill-dates.js` fills git creation time into date-only front matter; runs as `prebuild` hook before every build; fixes same-day post ordering
- infra: `prebuild` npm hook chains backfill + webp so `npm run build` handles everything; deploy.yml simplified to two steps
- fix: snaps index tag filter now correctly excludes all collection tags (was only excluding `snaps`)
- fix: SVG images no longer served as broken WebP paths
- fix: `manifest.json` icon corrected from missing `icon-192.png` to existing `favicon-512.png`
- refactor: nav extracted to `src/_includes/nav.njk` — single source across all 6 pages
- refactor: `collectionTags` and `postSigil` Eleventy filters replace duplicated inline logic
- refactor: shared `stripHtml` helper consolidates `wordcount` and `readtime` filters
- feat: `src/404.md` — 404 page now exists
- chore: dead CSS selector `.app-titlebar__app` removed

---

## 2026-05-01 (v3.1.2)

- fix: dot separator restored between read time and tags on post page
- fix: tag spacing on post page now matches home page (CSS margin, no leading spaces)
- fix: tag page count line removed — title and list are sufficient
- fix: counts removed from Ideas, Notes, Snaps index pages
- feat: tag name highlighted in yellow on tag page via `<mark>`

---

## 2026-04-30 (v3.1.1)

- feat: image captions via markdown — `![alt](url "Caption")` renders as `<figure>` with `<figcaption>`; caption font follows the doc font switcher
- infra: WebP conversion in deploy pipeline — `npm run webp` converts uploads before build, auto-rotates via EXIF, deletes originals; images rendered as `<picture>` with WebP-only src (no JPEG fallback)
- fix: feed timestamps now capture actual publish time — Sveltia date widget stores full datetime (`YYYY-MM-DDTHH:mm:ssZ`) instead of date-only

---

## 2026-04-30 (v3.1.0)

- feat: image captions via markdown — `![alt](url "Caption")` renders as `<figure>` with `<figcaption>` (shipped with WebP in v3.1.1 the same day)

---

## 2026-04-29 (v3.0.2)

- feat: Sveltia CMS branding — site name and 512px logo
- fix: favicon on the admin page
- docs: CLAUDE.md split into focused reference files

---

## 2026-04-19 (v3.0.1)

- fix: no underline on post-tag hover
- chore: images moved from `notion/` to `uploads/`; stale test-content entries removed from `.gitignore`

---

## 2026-04-19 (v3.0.0)

- feat: Notion pipeline removed — Sveltia CMS (Git-based) is now the canonical authoring layer
- feat: slug override field added to Sveltia CMS collections
- infra: Cloudflare Worker OAuth proxy for GitHub authentication

---

## v2.x

- v2.5.0: Add — Sveltia CMS, Cloudflare Worker OAuth, optional slug override
- v2.4.0: Add — RSS link in doc nav, feed category tags, shortTitle token, og:title home fix
- v2.3.1: Fix — browser tab uses shortTitle "Musings"; full title retained for feed and OG
- v2.3.0: Add — combined Atom feed at /feed.xml (ideas + notes + snaps), site.title as single source
- v2.2.5: Fix — scale down favicon, fix post-tag colour override
- v2.2.4: Fix — favicon mobile support (ICO, apple-touch-icon, manifest), tag highlight on article pages
- v2.2.3: Fix — three-tier sort order, IST display dates, `updated` stored as full datetime
- v2.2.2: Add — image optimisation via sharp, slug rename on change
- v2.2.1: Fix — tag URL normalisation, version sync, checklist update
- v2.2.0: Add — article description display, Slug override property, local test content convention
- v2.1.3: Update — sync script reads manual Date property instead of page created_time
- v2.1.2: Fix — pre-push review: typos, feed RFC 3339 datetime, package.json version sync
- v2.1.1: Add — og:url, og:site_name, twitter:card, theme-color meta tags
- v2.1.0: Add — auto-download Notion images to src/images/notion/ on sync
- v2.0.1: Fix — codebase review: bugs, dead tokens, docs gaps
- v2.0.0: **Notion becomes canonical authoring layer** — CMS sync, daily Action, idempotent pipeline

---

## v1.x

- v1.1.2: Docs — release history added to CLAUDE.md
- v1.1.1: Docs — README and CLAUDE.md updated for snaps and current state
- v1.1.0: Add — ideas, notes, snaps, tag pages, mobile layout, GitHub Pages deployment
- v1.0.0: **Site reaches definitive form** — nav inside document, full typographic flattening
- v0.2.1: Fix — app chrome: five targeted improvements
- v0.2.0: Redesign — word-processor chrome, unformatted doc aesthetic
- v0.1.0: Initial build — brutalist living-document concept
