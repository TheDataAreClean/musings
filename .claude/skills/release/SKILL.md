---
name: release
description: Pre-push checklist (build/content/behaviour/infrastructure) and release workflow (version bump, tagging, changelog) for the Musings blog. Use before pushing or shipping a release.
---

## Pre-push checklist

### Build
- [ ] `npm test` passes
- [ ] `npm run build` — zero errors, and both checks pass: `check-site` (feed, links, drafts, old URLs) and `check-readers` (every post reads cleanly in reader apps)
- [ ] `git status` clean after the build (only a version bump should change files)
- [ ] `_site/` not committed
- [ ] Browser console clean — no JS errors, no 404s

### Content
- [ ] All new posts have `title`, `date`, correct layout (via directory data)
- [ ] Dates in filenames match `date:` in front matter
- [ ] No `{#` in any `.md` file
- [ ] Post renders fully — no truncation (scroll to bottom in dev)
- [ ] All links resolve; images exist in `src/images/`

### Behaviour
- [ ] Font, size and zoom dropdowns work; persist across page navigation; reset on fresh tab
- [ ] Uploads: a new image arrives as WebP from the CMS, keeps its name (no bot commit), and shows on the post resized (`/img/…` with a `srcset`)
- [ ] Margin notes: cards on desktop, bottom sheet on mobile, inline notes with JS off and in print preview
- [ ] Stoplight dims on tab switch, restores on return
- [ ] Anchor links land below sticky chrome
- [ ] Revised posts: the edit note line and `[*]` footnote show on the latest, an earlier version and a changes page; the titlebar menu lists the versions, and "Earlier versions" in the footnote opens it

### Infrastructure
- [ ] `site.url` in `site.json` — no trailing slash
- [ ] `feed.njk` has `layout: false`
- [ ] `_site/feed.xml` reads well in a feed reader (`check-site` already confirms it parses)
- [ ] A change to `doc.njk`, `base.njk`'s head or the `marginnote` shortcode keeps `check-readers` passing; don't loosen the check to get green
- [ ] No draft appears on the home page, section lists, any `/tags/` page or the feed
- [ ] `/reference/` and `/style/` build; `images/og/` has a PNG for new posts
- [ ] `_site/favicon.ico`, `_site/favicon.svg`, `_site/apple-touch-icon.png`, `_site/manifest.json` present

## Release workflow

Bump `package.json` and move the CHANGELOG entries inside the change's own PR. Tag only after the PR has merged, on the merge commit (tagging early once put v4.1.0 on the wrong commit). cube tags `main` from their Mac:

```sh
git checkout main && git pull
git tag -a vX.Y.Z <merge-sha> -m "vX.Y.Z"
git push origin vX.Y.Z
```

Only a major (`vX.0.0`) also gets a GitHub release, titled `vX.0.0`, with the CHANGELOG block as its notes, newest marked latest. Minor and patch versions are tags only:

```sh
# majors only (vX.0.0):
gh release create vX.0.0 --title vX.0.0 --notes-file <(scripts/release-notes.sh X.0.0) --latest
# fix an existing release's notes:
gh release edit vX.0.0 --notes-file <(scripts/release-notes.sh X.0.0)
```

The sandbox can't push tags: Claude gives cube the tag command (and the release command, for a major) with the merge SHA filled in. Never tag a branch commit; never move or reuse a tag.

| Part | When to increment |
|---|---|
| MAJOR | Complete visual redesign, change in site concept, or a change in how posts work |
| MINOR | New feature, new section, new page type |
| PATCH | Bug fix, design tweak, content or docs update |

Move UNRELEASED entries in [CHANGELOG.md](../../../CHANGELOG.md) to a dated version block on each release.
Update `version` in `package.json` with `npm version <tag> --no-git-tag-version`.

**Commit convention:** `{Type}: {description}` — types: `Add` `Fix` `Update` `Redesign` `Refactor` `Docs` `Chore`.

**Changelog entries** use lowercase prefixes, for what a reader sees: `add`, `fix`, `change`, `docs`, `chore`.
