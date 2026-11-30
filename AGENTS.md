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
| `index.html` | The entire site: markup + inline `<style>` and progressive enhancement `<script>`. Must stay at repo root. |
| `favicon.svg` | Active browser icon, harmonized to the obsidian-graphite and cobalt palette. Referenced from `index.html`. |
| `apple-touch-icon.png` | 180px icon for iOS, drawn from the favicon geometry. |
| `og-image.png` | 1200x630 share card referenced by `og:image` (name, degree, domain). Regenerate it if the name or degree line changes. |
| `fonts/` | Self-hosted latin-subset `woff2` files for Inter and EB Garamond, loaded by `@font-face` in `index.html`. No external font requests. |
| `cv.pdf` | Published CV, linked from the masthead and section rail. **It must always be the `Public` variant built by the CV repo** (`variants/public/pdf/LI_ZHUOFEI_Resume_Public_2026.pdf`), with the phone number stripped. Never copy the phone-bearing source attachment, Standard, or Print deliverable here. Refresh it whenever the approved CV content changes, and re-check extracted text and raw bytes for phone numbers before committing. |
| `CNAME` | Custom domain (`lizhuofei.com`). Must stay at repo root — deleting it breaks the domain. A Pages site can hold exactly one custom domain; the former `me.byfelix.xyz` now redirects here. |
| `CV/` | **Symlink to `../CV`**, a *separate private* repo (`Felix-Li-0306/CV`) holding the résumé sources and generated PDF/DOCX. Git-ignored via `/CV` — **never commit it or its contents**. This repo is public and GitHub Pages serves everything tracked here, and the CV files carry a phone number (the Chinese ones an address) that the site does not publish. |
| `README.md` | **Authoritative design constraints.** Read before any UI change. |
| `CLAUDE.md` | **Symlink to `AGENTS.md`** (git mode `120000`), so both names resolve to this one file. Never write through it. |
| `PROGRESS.md` | Cross-session handoff state. Update after substantial work. |
| `design-qa.md` | Last visual-QA report. Verify screenshot availability before relying on its evidence; temporary paths can expire. |
| `.claude/launch.json` | Local preview config. **Git-ignored** (`.gitignore` excludes `.claude/`), not deployed. |

## Preview

Run a local server from the repository root:

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

Open `http://127.0.0.1:4173` in the browser.

There is **no test, lint, format, or build command.** Do not invent one. If you add
tooling, document it here before relying on it. Keep the static document and
dependency-free enhancement.

## Page structure

Desktop layout (`>= 961px`): a full-width editorial masthead (`<header id="profile" class="masthead">`) above a structural horizontal rule, followed by a two-track `.dossier-grid` pairing a sticky left section-index rail (`<aside class="section-rail">`, `184px`) with one continuous `<main id="content" class="content">`.

The masthead contains `LI Zhuofei` (`h1`), `Felix` (`.preferred-name`), `.identity-degree` (`Statistics Undergraduate at HKU`), `.identity-minor` (`Minor in Computer Science`), `.role`, and the `#contact` action cluster with GitHub, LinkedIn, CV (PDF), Email (`mailto:lizhuofei@connect.hku.hk`), and a progressive-enhancement `Copy` email button (hidden when JS/Clipboard API is unavailable).

Main section IDs and navigation order:

`#about` · `#education` · `#project` ("Projects") · `#experience` ·
`#activities` ("Activities & Service") · `#skills` ("Skills")

Inside `<main>`, entries in Education, Selected Projects, Experience, and Activities & Service share a precision `140px minmax(0, 1fr)` datum grid with `.skill-group` rows in Skills, aligning all dates and skill labels along one vertical axis. Sections use hairline dividers, with no permanent cards.

At `960px` and below, `.section-rail` becomes a horizontal wrapping navigation strip below the masthead. At `720px` and below, `.entry` and `.skill-group` stack dates and labels above their values. `#top` belongs to the root HTML element and is the target of the name and footer links; keep `#profile` for existing links. The skip link targets focusable `#content`.

## Design rules — do not violate

`README.md` holds the full rationale. This branch (`optimize-ui-b-distinctive`) implements the bespoke editorial dossier redesign:

- **Typography**: Self-hosted `EB Garamond` (500) is used for `h1` (`LI Zhuofei`, mixed case, slight positive tracking) and sentence-case `h2` section headings. Everything else uses self-hosted `Inter`. Apply `font-variant-numeric: tabular-nums` to all dates, CGPA, course grades, project scores, IELTS score, and footer timestamp. Use `text-wrap: balance` on headings and `text-wrap: pretty` on prose.
- **Color**: Cool mineral porcelain light background (`#F7F8FA`) and obsidian-graphite dark background (`#0C1017`), with one disciplined Prussian/cobalt ink accent (`#1E40AF` light / `#7FB2FF` dark). Never warm cream/ivory, terracotta, or Brittany Chiang's navy-teal/blue-spotlight palette.
- **Restraint**: No ALL-CAPS tracked eyebrows, no numbered section kickers (`01 / 02`), no scroll-reveal entrance gating, no pointer spotlight, no sibling dimming, no permanent card borders, and no independent scroll pane. Selected Projects use only a subtle surface/border highlight on fine-pointer desktop hover/focus-within while keeping all text selectable.
- **Layout measure**: Maximum layout width `1080px`; desktop rail `184px` (`158px` at `961–1100px`); shared `140px` datum column (`124px` at `961–1100px`, `132px` at `721–960px`); reading prose capped at `64ch`. Sticky rail disables only at `<= 540px` viewport height.

## CSS notes

- All colors are CSS custom properties on `:root`, **redefined in `@media (prefers-color-scheme: dark)`**. Any color token change must be applied to *both* palettes and reflected in `<meta name="theme-color">`.
- Light palette: `--bg` `#F7F8FA`, `--surface` `#FFFFFF`, `--surface-subtle` `#EEF1F6`, `--ink` `#111827`, `--ink-secondary` `#374151`, `--ink-muted` `#525E70`, `--rule` `#DCE1E8`, `--rule-strong` `#BFC7D4`, `--accent` `#1E40AF`.
- Dark palette: `--bg` `#0C1017`, `--surface` `#131924`, `--surface-subtle` `#18202E`, `--ink` `#EDF2F7`, `--ink-secondary` `#C5CFDD`, `--ink-muted` `#8B98AB`, `--rule` `#212B3B`, `--rule-strong` `#324056`, `--accent` `#7FB2FF`.
- Never use `transition: all`; list transitioned properties explicitly.
- Keep `overscroll-behavior: none` scoped to `@media (pointer: fine)` only so touch pull-to-refresh keeps working.
- Keep `touch-action: manipulation` on interactive elements and visible `:focus-visible` outlines (`2px solid var(--accent)`).
- Maintain the `@media print` stylesheet so the page prints cleanly on white paper without navigation chrome.

## Interaction implementation

- Keep JavaScript as a small inline progressive enhancement, with no library, framework, package manager, or external script. The script must not hide content or become necessary for navigation, contact links, or CV access.
- Scrollspy updates only the matching navigation link's `aria-current="location"`. Batch geometry reads with `requestAnimationFrame`; use passive scroll handling, a stable reading line, and a bottom-of-document fallback so Skills can activate. Recalculate after resize, hash changes, page restore, load, and font readiness.
- Preserve native anchor behavior, keyboard focus, fragments, and browser history. Do not rewrite the hash during manual scrolling. `#top` and the skip link must still work with the script disabled.
- The `Copy` email button starts with the HTML `hidden` attribute and is revealed only by JS when `navigator.clipboard.writeText` is supported. It writes status messages into `#copy-status` (`aria-live="polite"`) and maintains a fixed `min-width` to prevent layout shift.
- Under `prefers-reduced-motion: reduce`, use immediate scrolling (`scroll-behavior: auto`) and disable transitions and link-arrow transforms. Active navigation, hover contrast, and keyboard focus remain functional.

## Content rules

- Keep `.role`, `<meta name="description">`, `og:description`, and JSON-LD `description` in sync — all four carry the exact same sentence.
- Keep the footer's `Last updated` date static and truthful. Synchronize its `<time datetime="YYYY-MM-DD">` value and visible date to the actual website update date.
- Keep `LI Zhuofei` in `h1` and `Felix` in `.preferred-name`. The visible `.identity-degree` text is `Statistics Undergraduate at HKU` with `.identity-minor` `Minor in Computer Science`. Keep both `<title>` and `og:title` as `LI Zhuofei (Felix) | Statistics Undergraduate at HKU`.
- Entry shape follows the Public CV headings: Projects, Experience, and Activities use `Role, Organisation` on one line; Education keeps the institution as the title.
- The supplied CV (`2026-10-26`) and LinkedIn are content sources; LinkedIn dates take precedence where sources differ. Current approved dates:
  HKU `Sep 2025&ndash;Jun 2029`; PKUSSI `Jul 2026`; Shelter Seconds and AirHelper `Jan&ndash;May 2026`; CAS `Jun 2026`; Student Ambassador (HKU CDS) `Oct 2026&ndash;Present`; Residential Student Adviser (Swire Hall, HKU) `Sep 2026&ndash;Present`; IMC Challenge `Jun&ndash;Jul 2026`; Tencent LIGHT Creative Camp `Mar&ndash;May 2026`.
- Copy uses HTML entities (`&ndash;`, `&middot;`, `&rsquo;`, `&nearr;`, `&amp;`) rather than raw typographic punctuation.
- **No em dashes in page copy.** `&mdash;` and literal `—` must appear nowhere in `index.html`.
- Label course grades and project scores separately. Describe AI, data science, and quantitative research as interests unless the source establishes completed research work.
- **Do not strengthen claims** about roles, ownership, or outcomes without the owner's confirmation. "Participated in" / "Attended" reflect the real scope and must not be upgraded.
- Do not delete or relocate `CNAME`, `index.html`, or `favicon.svg` without explicit approval and a reference check.

## Verification before committing

1. Enumerate the current internal anchors, local assets, and external links. Confirm targets resolve, `favicon.svg` and `cv.pdf` exist, JSON-LD parses, zero em dashes exist, and HTML parses cleanly with unique IDs.
2. Preview desktop (`1440px`, `1280px`), tablet/transition (`960px`, `768px`), and narrow mobile (`600px`, `375px`, `320px`) widths in light *and* dark appearance. Check wrapping, overflow, keyboard focus, scrollspy, copy-email feedback, reduced motion, and JavaScript-disabled behavior.
3. When `cv.pdf` changes, confirm its SHA-256 matches the private repository's Public output and verify extracted text and raw bytes contain no phone numbers (`+852`, `+86`, `6943`, `6394`). Never substitute a Standard or Print variant.
4. Run `git diff --check`, then read the full diff.
5. Update `PROGRESS.md` and, after visual QA, `design-qa.md` with the checks actually performed. Do not record incomplete verification as passed.

## Git

- Never commit `.DS_Store`, `.claude/`, temp servers, generated previews, or credentials — `.gitignore` covers the first two.
- Preserve unrelated and uncommitted work.
- Keep commits focused; describe the visible or content-level change.
- `AGENTS.md` and `PROGRESS.md` are intentionally tracked. Do not gitignore them.
