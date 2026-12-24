# AGENTS.md

Working instructions for any coding agent in this repository. `CLAUDE.md` is a
symlink to this file — edit this one, never the symlink.

## What this is

A single-page professional profile for LI Zhuofei, served by GitHub Pages at
`lizhuofei.com`. Plain HTML with inline CSS and a small inline JavaScript
progressive enhancement. **No framework, package manager, build step, or
JavaScript dependencies.** `index.html` *is* the site; content and links must
remain usable without JavaScript.

## Files

| Path | Role |
| --- | --- |
| `index.html` | The entire site: markup + inline `<style>` and enhancement `<script>`. Must stay at repo root. |
| `favicon.svg` | Active browser icon. Referenced from `index.html`. |
| `apple-touch-icon.png` | 180px icon for iOS, drawn from the favicon geometry. |
| `og-image.png` | 1200x630 share card referenced by `og:image` (name, degree, domain). Regenerate it if the name or degree line changes. |
| `fonts/` | Self-hosted latin-subset `woff2` files. `index.html` loads Inter only (EB Garamond is currently unused). No external font requests. |
| `cv.pdf` | Published CV, linked from the home page contact row. It is the `Public` variant (phone number stripped) from the private `lzffelix/cv` repo, `LI_ZHUOFEI_Resume_Public_2026.pdf` at that repo's root, and is **updated automatically** (see "CV sync"). Never copy the phone-bearing Base or anything from that repo's `archive/` here. |
| `CNAME` | Custom domain (`lizhuofei.com`). Must stay at repo root — deleting it breaks the domain. A Pages site can hold exactly one custom domain; the former `me.byfelix.xyz` now redirects here. |
| `CV/` | Optional local **symlink to `../CV`**, a checkout of the *separate private* repo `lzffelix/cv` holding the résumé sources and PDFs. Git-ignored via `/CV`; **never commit it or its contents**. This repo is public and GitHub Pages serves everything tracked here, and the CV files carry a phone number (the archived Chinese original a home address) that the site does not publish. |
| `README.md` | **Authoritative design constraints.** Read before any UI change. |
| `CLAUDE.md` | **Symlink to `AGENTS.md`** (git mode `120000`), so both names resolve to this one file. Never write through it. |
| `PROGRESS.md` | Cross-session handoff state. Update after substantial work. |
| `design-qa.md` | Last visual-QA report. Verify screenshot availability before relying on its evidence; temporary paths can expire. |
| `.claude/launch.json` | Local preview config. **Git-ignored** (`.gitignore` excludes `.claude/`), not deployed. |

## CV sync

A push to `main` in `lzffelix/cv` that changes the root Public PDF runs that repo's
`.github/workflows/sync-site-cv.yml`. It checks that the PDF has one page, the name
and email, and no phone number, then commits it as `cv.pdf` directly to `main` here.
It can also be run by hand from that repo's Actions tab.

- Do not edit or hand-copy `cv.pdf`; change the CV in the CV repo.
- The sync touches only `cv.pdf`. Page text and the footer date are not updated, so
  compare `index.html` with the new CV after a release.
- `main` can move without a local commit: fetch before branching or pushing.

## Preview

Run a local server from the repository root:

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

Open `http://127.0.0.1:4173` in the browser. The ignored `.claude/launch.json`
also defines a local preview; it is not a deployment dependency.

There is **no test, lint, format, or build command.** Do not invent one. If you add
tooling, document it here before relying on it. Keep the static document and
dependency-free enhancement; the owner's approval for reference-site interactions
does not authorize a framework or build pipeline.

## Page structure

A terminal-style directory, approved by the owner on 2026-12-24. `<main id="content">`
holds one `.home` view and one `<section class="view">` per directory. Home (`#profile`):
the block-letter name in the `h1`, `Felix`, the role sentence, a `ls` of directories
and the contact links (`#contact`: github, linkedin, email, cv).

Page IDs and directory names, in the order of the CV:

`#about` (about/) · `#education` (education/) · `#research` (research/) ·
`#project` (projects/) · `#experience` (work/) · `#activities` (activities/) ·
`#skills` (skills/)

`#top` (on the root element), `#profile`, `#contact` and `#content` lead home.

## Design rules

`README.md` holds the rationale. These replace the September 2026 two-column design.

- Dark only, one neutral terminal palette in `:root` (print redefines it). No gradients,
  glow, cursor animation, cards, emoji, tracked capitals or slogans.
- **No explanatory text.** No descriptions under directory names, no captions that
  restate what the interface already shows.
- **Bold marks one level only:** entry titles (and skill categories, which are the
  titles on that page) and directory names on home. Nothing else is bold.
- Everything under an entry title shares one indent. **Underline means link.** An entry
  title is never a link; give the link its own line. All directory names end in `/`.
- The block-letter name is inline SVG with a grey offset shadow: one line above 700px,
  two lines (`LI` / `ZHUOFEI`) at 700px and below.
- Desktop: monospace throughout, text measure 75ch, dates on the title line.
- **Phone (700px and below) is designed separately, not just narrowed:** long prose uses
  Inter, dates go under the title, and `cd ..` / next page sit in a bar fixed to the
  bottom, within thumb reach. Check both when changing either.
- No framework, package manager, build step or external request.

## Interaction

Blocks, approved by the owner on 2026-12-24. The look is unchanged; only clicking differs.

- Opening a directory appends its section below home; open sections stack in the order
  opened. The fragment still drives it (`hashchange`), so history, back/forward and direct
  links are native. A section's command line collapses and expands it.
- A prompt at the end of the page takes `cd <dir>`, `ls`, `cd ..`, `open cv|github|linkedin|email`,
  `clear` and `grep <word>` (any other input searches too). Focusing it lists the commands as
  tappable options, so no help text is needed. Desktop: `/` focuses, Tab completes, Esc leaves.
- On the phone, the bottom bar belongs to the block being read and is hidden at home and
  while typing.
- Without JavaScript every section is visible in order and all links work; there is no
  prompt. The head script adds the `js` class.
- The one-line self introduction is deliberately absent (a comment marks the spot). The
  owner will write it; do not invent one.

## Content rules

- Keep `.role`, the JSON-LD description, `<meta name="description">`, and `og:description` in sync — all
  three currently carry the same sentence.
- Keep the footer's `Last updated` date static and truthful. For content or UI
  changes, synchronize its `<time datetime="YYYY-MM-DD">` value and visible date
  to the actual website update date; do not use the visit date or
  `document.lastModified` to imply an update.
- The `h1` draws `LI ZHUOFEI` and is labelled `LI Zhuofei`; `Felix` is the line below it.
  Keep the page title and `og:title` as
  `LI Zhuofei (Felix) | Statistics Undergraduate at HKU`.
- Entry shape follows the Public CV headings (owner's request, 2026-10-02).
  Research, Projects, Work, and Extracurricular: `.entry-title` = `Role, Organisation`
  on one line, using the CV's wording (e.g. `Team Leader, Shelter Seconds`,
  `Participant, IMC Challenge sponsored by Huawei`). Education keeps the
  institution as the title, as the CV does. `.entry-subtitle` holds the
  remaining context (degree, course project, location) and is omitted when
  there is none; `.entry-meta` = the date. An entry absent from the CV (Tencent
  LIGHT) uses the same `Role, Organisation` form.
- The supplied CV and LinkedIn are content sources. The owner explicitly chose
  **LinkedIn dates where the sources differ**. The current approved dates are:
  HKU `Sep 2025&ndash;Jun 2029` (expected graduation); PKUSSI `Jul 2026`;
  Shelter Seconds `Jan 2026&ndash;May 2026`; AirHelper
  `Jan 2026&ndash;Aug 2026`; CAS `Jun 2026`;
  Student Ambassador `Oct 2026&ndash;Present`; Residential Student Adviser
  (Swire Hall, HKU) `Sep 2026&ndash;Present`; Open-Source Contributions
  `Dec 2026&ndash;Present`; IMC Challenge
  `Jun 2026&ndash;Jul 2026`; Tencent LIGHT Creative Camp
  `Mar 2026&ndash;May 2026`.
- Date format: single month (`Jun 2026`) or a month-level range with an en dash
  (`Sep 2026&ndash;Present`). Same-year ranges can share the year
  (`Jan&ndash;May 2026`). For the HKU website entry, show `Jun 2029` only in
  the date range; the owner explicitly removed the repeated
  `Expected graduation: Jun 2029` note beside `Minor in Computer Science`.
  This presentation choice does not change the expected date or the Public CV.
- Copy uses HTML entities (`&ndash;`, `&times;`) rather than literal characters.
  Match that.
- **No em dashes in page copy.** The owner asked for them removed, so `&mdash;` and
  a literal `—` appear nowhere in `index.html` and must not come back. A colon,
  parentheses, or a reworked sentence carries the same break. The en dash in date
  ranges is a different mark and stays.
- Keep dates and entry structure consistent across Education, Projects,
  Experience, and Activities, and with the Public CV generated by the CV repo.
- Label course grades and project scores separately. Describe AI, data science,
  and quantitative research as interests unless the source establishes completed
  research work.
- **Do not strengthen claims** about roles, ownership, or outcomes without the
  owner's confirmation. "Participated in" / "Attended" reflect the real scope and
  must not be upgraded to ownership verbs on your own initiative.
- Use clear semantic HTML, keyboard-visible focus styles, and responsive layouts.
- Do not delete or relocate `CNAME`, `index.html`, or `favicon.svg` without
  explicit approval and a reference check.

## Verification before committing

1. Enumerate the current internal anchors, local assets, and external links.
   Confirm targets resolve, `favicon.svg` and `cv.pdf` exist, and HTML parses.
   Record the actual counts rather than carrying forward a fixed reference count.
2. Preview desktop, the 960px layout transition, and narrow mobile widths in
   desktop and phone layouts. Check wrapping, overflow, keyboard focus, and
   navigation to every section.
3. For interaction changes, verify every directory, back/forward, direct fragment loads,
   the 700/701px transition, keyboard focus, disabled JavaScript, print, and runtime errors.
4. When `cv.pdf` changes by any route other than the sync workflow, confirm it
   matches the CV repo's root Public PDF, inspect extracted text for phone numbers
   (including `+852`/`+86`; record only pass or fail, never digits), and visually
   check the PDF. Never substitute the Base.
5. Run `git diff --check`, then read the full diff.
6. Update `PROGRESS.md` and, for visual changes, `design-qa.md` with the checks
   actually performed. Do not record incomplete verification as passed.

## Git

- Never commit `.DS_Store`, `.claude/`, temp servers, generated previews, or
  credentials — `.gitignore` covers the first two.
- Preserve unrelated and uncommitted work.
- Keep commits focused; describe the visible or content-level change.
- `AGENTS.md` and `PROGRESS.md` are intentionally tracked. Do not gitignore them.
