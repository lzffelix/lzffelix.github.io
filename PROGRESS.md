# Project Progress

Last updated: 2027-01-02
Current phase: The redesign and later content updates are on `main`; `cv.pdf` is synced automatically from the CV repo
Project status: Open work is tracked outside this file (branches and pull requests).

## 2027-01-02 Directories open as their own pages again

- Owner request: the blocks and command prompt under the date felt messy. Reverted the
  2026-12-24 blocks interaction (PR #20), so each directory shows only its own page.
  Checked in Chromium at 390px and 1280px: every directory, back/forward, direct links,
  no JavaScript, runtime errors and horizontal overflow. Not checked on a real iPhone.

## 2027-01-02 Year 2027 update

- Footer date set to Jan 2, 2027; docs follow the CV repo's renamed `LI_ZHUOFEI_Resume_Public_2027.pdf`. No other page text changed (no other year on the page was out of date). Checked `git diff --check` and the diff.

## 2026-12-24 Blocks interaction

- Directories now open as stacked blocks with a command prompt and tappable options; the
  look and the body markup are unchanged. Checked in Chromium at phone and desktop sizes
  (commands, options, back/forward, direct links, no JavaScript, print, overflow). Not yet
  checked on a real iPhone or Safari.

## 2026-12-24 Text synced with the released CV

- EUREKA, Open-Source Contributions, Shelter Seconds, AirHelper (now `Jan&ndash;Aug 2026`,
  `HKU Course Project`), Student Ambassador and Skills follow `lzffelix/cv` main. Website-only
  detail kept: PKUSSI and course grades, project score and stack lines, source links, CAS
  detail, adviser training, IMC and Tencent LIGHT.

## 2026-12-24 Terminal directory redesign

- Replaced the two-column page with the terminal-style directory the owner approved from
  previews. Content and section order come from the CV-order change (PR #12), included here.
  Visible changes to content: the degree and minor lines left the home page (still in
  Education and About), the footer signature is gone, middle dots became commas, and the
  CAS title link became a `company site` link.
- Open: the owner's own one-line introduction. `og-image.png` redrawn to match the new design.

## 2026-12-24 Docs caught up with the CV repo and the sync workflow

- `AGENTS.md` and `README.md`: replaced the removed `variants/public/pdf/` path and manual copy steps with the `sync-site-cv.yml` flow, updated the CV repo name, added the Open-Source Contributions date, and matched the light glow alpha and entry-title rule to `index.html`. Page content and `cv.pdf` unchanged.
- Since the 2026-12-06 entry below: that work reached `main`, and `cv.pdf` was updated by the sync on 2026-12-15 and 2026-12-22. It now matches the CV repo's root Public PDF byte for byte.

## 2026-12-06 Sync Open-Source Contributions and replace cv.pdf

- Added `Open-Source Contributions` (`Dec 2026–Present`, linking `https://github.com/lzffelix/prompt-guard`) as the first entry in `#project` of `index.html` and updated the footer `Last updated` date to `Dec 6, 2026` (`<time datetime="2026-12-06">`), committed locally as `464dac0`. Verified HTML parsing (16 unique IDs, 23 resolved hrefs, 0 em dashes) and `ego-browser` local rendering (zero horizontal overflow).
- Replaced `cv.pdf` with the phone-free Public Open-Source CV (`LI_ZHUOFEI_Resume_OpenSource_Public_2026.pdf`, SHA-256 `2b1da37da9d2a30412f1cc3071c90cd17f7078138f44ec37bb6eea6440ba903a`). Verified with `pdfinfo` (1 page, 612 x 792 pts Letter) and `pdftotext` (contains `Open-Source Contributions` and `github.com/lzffelix`; no `+852`, `+86`, or `lizhuofei-felix`).

## 2026-12-06 Update GitHub username to lzffelix

- Replaced `lizhuofei-felix` with `lzffelix` in `index.html` across the 4 occurrences (JSON-LD `sameAs`, `#contact` GitHub social link, `comp2113-text-game` link, and `air-helper` link).
- Verified locally served `index.html` (`python3 -m http.server`) and confirmed `https://github.com/lzffelix`, `https://github.com/lzffelix/comp2113-text-game`, and `https://github.com/lzffelix/air-helper` return HTTP 200 via `curl -sI`.
- Left `cv.pdf` untouched (still contains `lizhuofei-felix`, to be replaced in a separate step) and preserved historical `PROGRESS.md` entries.

## 2026-12-01 Add Cantonese (Beginner) to Skills

- Added `Cantonese (Beginner)` to `#skills` Languages (`Mandarin (Native), English (Professional, IELTS 7.5), Cantonese (Beginner)`) and updated the footer date to `Dec 1, 2026` (`<time datetime="2026-12-01">`).

## 2026-11-30 Hybrid fusion (`optimize-ui-hybrid`): A's UI & motion + B's layout & contrast

- Combined the owner's preferred elements from Option A (`optimize-ui-a-refined`) and Option B (`optimize-ui-b-distinctive`) while keeping all 2026-10-26 CV updates and verified phone-free `cv.pdf` (SHA-256 `56d14f07...`):
  - Retained Option A's sticky left identity column, expanding 32px–64px nav rails, 4× 44×44px contact/CV icons with upward lift, Slate/Teal aesthetic, 800px blue radial pointer glow, 3px elevated `.entry-surface` hover panels with stationary outer hit buffer, 0.9 sibling dimming, full-surface stretched project links, and 4px diagonal arrow glide.
  - Adopted Option B's unified `128px` left datum column (`28px` gap) across Education, Selected Projects, Experience, Activities & Service, and Skills, aligning every date and skill category label on one continuous vertical spine (`1160px` max layout width, `300px` sidebar + `80px` gap on wide desktop; clean single-column entry collapse at `961px–1140px` and `<= 640px`).
  - Adopted Option B's three-tier contrast hierarchy inside the Slate/Teal palette: body prose promoted to `--subtext` (`#334155` on `#F6F8FB` light = `9.73:1`; `#C8D3E3` on `#0D1424` dark = `12.15:1`), primary headings/titles in `--text` (`16.78:1` / `16.32:1`), and dates/metadata in `--muted` (`5.85:1` / `6.52:1`), with dashed inner dividers above `.coursework` and `.project-footer`.
  - Replaced tracked all-caps 11px `h2` and `.nav a` labels with a proper `Inter` typographic scale (`h2` 20px/600 desktop, 18px mobile; `.nav a` 13.5px/500, 600 when active, keeping the 32px–64px expanding rails) so section headings clearly outweigh entry titles (16.5px) and dates (13px).
  - Linked `CAS Investment Management` in `#about` and `#experience` to `https://www.casim.cn/en/index.html` (with the matching desktop full-surface hover/focus link, teal highlight, and moving `↗` arrow on the Experience entry).
- Verified in `ego-browser`:
  - Zero horizontal overflow at `1280`, `1024`, `960`, `375`, and `320` widths.
  - Self-hosted `Inter` (400–700) and `EB Garamond` (500) loaded; scrollspy highlights `#project` and `#skills` accurately.
  - Real mouse hover over Shelter Seconds confirmed full-surface stretched `<a>` hit (`comp2113-text-game`), exact `-3px` surface lift, teal project title (`rgb(94, 234, 212)`), and active blue pointer spotlight in both light and dark modes.
  - Visual review passed across desktop light/dark, project hover light/dark, bottom alignment, and mobile 375×812 light/dark.
  - HTML validation (16 unique IDs, 20 resolved references, zero em dashes, zero `transition: all`, JSON-LD and meta descriptions in sync) and `git diff --check` passed.

## 2026-11-30 Option A CV sync and UI/UX refinement (`optimize-ui-a-refined`)

- Synced site content with the owner's 2026-10-26 CV while keeping existing site-only detail not contradicted by the CV (project grades/scores, PKUSSI grades, Tencent LIGHT entry) and conservative CAS participation wording:
  - HKU coursework structured into two aligned rows (`Coursework` with completed grades `Linear Algebra (A+)`, `Programming Technologies (A+)`, `Multivariable Calculus (A)`; `In progress` with `Probability and Statistics`, `Discrete Mathematics`).
  - AirHelper bullets aligned with the approved 2026-10-26 CV wording (concept-to-requirements + vibe-coding demo; practical API experience across 8 official air quality feeds with fallback data).
  - Activities & Service updated in reverse chronological order: added `Student Ambassador, School of Computing and Data Science, HKU` (`Oct 2026–Present`), updated heading to `Residential Student Adviser, Swire Hall, HKU` (`Sep 2026–Present`), updated IMC Challenge wording (`Participated in a 3D mesh simplification challenge...`), kept `Team Leader, Tencent LIGHT Creative Camp`.
  - Skills Languages updated to `Mandarin (Native), English (Professional, IELTS 7.5)`.
  - Footer date updated to `Nov 30, 2026` (`<time datetime="2026-11-30">`).
- Replaced `cv.pdf` with the pre-verified phone-free Public CV PDF (SHA-256 `56d14f07cc34794643b471f99df498eff41b9083b46d0fdd60d921871c272937`). Verified raw bytes contain none of `+852`, `+86`.
- Refined UI/UX within the approved Brittany Chiang two-column Slate/Teal architecture (no framework, no external requests, EB Garamond strictly on `h1`, approved palettes and pointer glow preserved):
  - Typography & hierarchy: added `text-wrap: balance` on headings/titles and `text-wrap: pretty` on prose; consistent `font-variant-numeric: tabular-nums` on dates, grades, CGPA, results, and skills; structured two-row `.coursework` `<dl>` with quiet `.grade` styling; subtle tonal wash (`--accent-soft`) and 2px teal bar on `.availability`; quiet top hairline (`--line-subtle`) separating `.project-footer` stack and CTA; hairline-separated `.skills` rows with `--subtext` values; refined resting underline (`--link-underline`) that strengthens on hover.
  - Web Interface Guidelines & interaction polish: added `touch-action: manipulation` and `-webkit-tap-highlight-color: transparent` on links, subtle `:active` feedback on links/contact marks, `overscroll-behavior: none` on `html` under `@media (pointer: fine)`, `translate="no"` on code/tool/brand tokens, clean `#content:focus` / `#content:focus-visible` landing outline, subtle `↑` nudge on `Back to top` (disabled under reduced motion), explicit transition properties only, and tightened `@media print` styling.
- Static & programmatic verification completed on this branch: HTML tag balance & unique IDs, all internal anchors and local assets resolve, zero em dashes, JSON-LD parses, meta/OG/JSON-LD/`.role` descriptions match, `cv.pdf` SHA-256 and raw-byte privacy check passed, inline script unchanged, `git diff --check` clean. Visual browser QA in `ego-browser` (light/dark, responsive breakpoints, hover/focus, reduced motion) is not yet run here and will be performed by the coordinator across option branches.

## 2026-10-02 entry headings aligned with the CV

- At the owner's request, entry titles now use the Public CV's `Role, Organisation` one-line form: `Team Leader, Shelter Seconds` / `Team Leader, AirHelper` (subtitles keep the course project), `Analyst Intern, CAS Investment Management` (subtitle `Beijing, China`), `Residential Student Adviser (RSA), The University of Hong Kong` and `Participant, IMC Challenge sponsored by Huawei` (no subtitle), `Team Leader, Tencent LIGHT Creative Camp` (subtitle `Project: AirHelper`). Education follows the CV too: `Peking University Summer School International (PKUSSI)` as the title, and the HKU subtitle `Bachelor of Statistics, Major in Statistics | Minor in Computer Science` (the separate minor line was folded in). Wording only; no claims changed. `AGENTS.md` entry-shape rule rewritten.
- Verified in the preview: all titles one line at 1280px and 1000px (dates stack at the narrower desktop), two lines at most at 375px; no horizontal overflow at any of the three widths.

## 2026-10-02 dark-mode color refinement

- At the owner's request, after a dark-mode review: dark divider `#233249` to `#2C3D58` (contrast with page 1.38 to 1.63; dividers and inactive nav rails were nearly invisible, 1.25 under the glow/hover panel). New `--subtext` token (light `#334155`, dark `#CBD5E1`, print `#2F3F55`) for `.entry-subtitle`, which previously shared `--text` with the title. `.entry-result` at 0.85 opacity so it no longer competes with the teal hovered project title. `AGENTS.md` and `README.md` palette tables updated.
- Verified in the preview: computed colors match the tokens; desktop 1280x800 dark and light with project hover; 375px mobile dark with no horizontal overflow; no console errors. Not rerun: the full interaction suite (no script or layout change).

## 2026-10-02 CV sync and frontend polish

- Synced content with the owner's 2026-10-02 CV: coursework now Probability and Statistics, Multivariable Calculus, Discrete Mathematics, Programming Technologies (no grades); Skills drop uv, Anaconda, Docker, SSH (the owner removed them from the CV); RSA wording and IMC `Participant` role follow the CV. Footer date set to Oct 2, 2026. Site-only detail not contradicted by the CV (project grades/scores, PKUSSI grades, Tencent LIGHT entry, AirHelper specifics) was left in place.
- `cv.pdf` was the old Public build (SHA-256 `ef03dc28...`), not the current one. Replaced with the private repo's `variants/public/pdf/LI_ZHUOFEI_Resume_Public_2026.pdf` (SHA-256 `4e10d0dd...`, byte-identical). One Letter page, visually checked; no `+852`/`+86` in extracted text or raw strings. The CV repo moved the Public output from `output/pdf/` to `variants/public/pdf/`; `AGENTS.md` and `README.md` now point there. That CV revision is local-only and uncommitted in the private repo.
- Name changed from `LI ZHUOFEI` to `LI Zhuofei` at the owner's request (h1, title, og:title, author, share image); tracking reduced to 0.02em. Docs updated.
- Fonts self-hosted: `fonts/inter-latin-var.woff2` (48KB) and `fonts/eb-garamond-500-latin.woff2` (25KB), latin subset from Google Fonts (OFL), replacing the render-blocking Google Fonts stylesheet and two preconnects. Preloaded. The decorative arrow glyph still uses a system fallback, as before.
- Added `og-image.png` (1200x630), `og:image*`, `og:site_name`, `twitter:card=summary_large_image`, `apple-touch-icon.png` (180px) and Person JSON-LD.
- Scrollspy reading line minimum raised 96 to 120px (anchored sections land at 96px). Mobile nav text 10 to 11px. Glow is positioned before it fades in (`data-snap`); hide-on-leave uses `documentElement` `mouseleave`.
- Verified in the preview: both fonts load from `/fonts/` with 200; no console messages; every nav anchor lands at 96px and highlights its own section (Skills via the bottom fallback); no horizontal overflow at 375px and 1280px; four 44x44px contact targets; 9 internal anchors, 5 local assets all resolve; HTML balanced; JSON-LD parses; `git diff --check` clean. Not done: 960/961px and short-height transitions, forced dark/reduced-motion/no-JS rechecks, real mouse hover. The pane reported `document.hidden`, so rAF-dependent glow timing was only checked by synthetic events.

## Current Objective

Maintain the approved slate-blue/teal profile with content from the
owner's supplied CV and LinkedIn. LinkedIn dates take precedence. The current
implementation is available at `http://127.0.0.1:4173/` while the local preview
server is running; it is not a verification of the live site.

## Completed

- Backed up the original site and Git history to `../lizhuofei.com-backups/20260930-025008-before-redesign-0bb868d/`. The archive, Git bundle, manifest, checksums, and restore instructions were verified by restoring all 10 original tracked files and commit `0bb868d`, including symlinks.
- Fast-forwarded the clean checkout to `3b005f2` (a handoff-document update) before creating `codex/profile-redesign`.
- Replaced the former topbar and single-column sheet with a sticky desktop identity column and continuous content. Mobile uses one column. Short desktop viewports disable sticky positioning so all contact links remain reachable.
- Applied coordinated light/dark palettes and matching favicon colors. The latest pass uses reference slate-blue/teal colors, superseding the initial silver-gray/ink-blue palette. Kept the static single-file structure, native anchors, keyboard focus, and root-level domain and assets.
- Updated education, project contributions and grades, CAS internship, activities/service, skills, and research availability from the supplied CV and LinkedIn. Kept Computer Science as the sole minor and preserved conservative CAS participation wording.
- Aligned dates with LinkedIn, including AirHelper and Shelter Seconds at Jan–May 2026, HKU at Sep 2025–Jun 2029 (the expected graduation date), PKUSSI at Jul 2026, and RSA at Sep 2026–Present.
- Refreshed `cv.pdf` from the private CV repository's Public output. It is a visually reviewed, phone-free, one-page Letter PDF. The Public generator and canonical output were updated in the separate private repository; unrelated CV variants were preserved.
- Added live section highlighting, native smooth scrolling, 32–64px navigation rails, desktop entry hover/focus panels, sibling dimming, project-wide source links, moving arrows, and a frame-batched mouse glow. Reduced motion disables animation/glow; narrow layouts disable desktop hover treatments.
- Desktop viewports 641–760px high use a compact sticky sidebar and 32px page top margin; the static fallback applies at 640px and below. The earlier separate CV row fit at 1280×641 after adding Felix; CV is now the fourth icon in the shared contact row.
- Refined the glow in two passes: first smaller/softer, then increased to an 800px diameter with 0.09 light / 0.15 dark center alpha after the owner requested closer reference colors and stronger illumination. The glow sits behind the content. Hover surfaces retain a 3px lift, soft shadows, and stable outer hit buffers; sibling opacity is now 0.9 to preserve text contrast.
- Replaced textual contact rows with an accessible four-item GitHub/LinkedIn/Email/CV row (24px icon areas, 44px targets). CV uses only the two letters, replacing its earlier separate text link. The identity now reads `LI ZHUOFEI`, `Felix`, and `Statistics Undergraduate at HKU`; page/OG titles include Felix.
- Updated `README.md`, `AGENTS.md`, and `design-qa.md` to describe the approved design and actual verification.

## In Progress

- No implementation or local QA item remains open for this revision.

## Next Steps

1. Keep content consistent with the approved CV and LinkedIn date precedence.
2. Recheck layout and public-PDF privacy whenever those files change.
3. The owner authorized committing and pushing the redesign branch. GitHub Pages continues to publish `main`; production release requires integrating the branch and separately verifying the deployed HTML and public PDF.

## Key Decisions

- Keep `index.html`, `CNAME`, and active assets at the repository root to preserve the simple GitHub Pages layout.
- Keep `AGENTS.md` and `PROGRESS.md` tracked and preserve `CLAUDE.md` as a symlink.
- The owner explicitly authorized matching Brittany Chiang's interactions. Keep the small inline JavaScript enhancement, with no framework, package manager, external script dependency, or build pipeline. Content and native navigation remain usable without JavaScript.
- Treat `README.md` as the source of truth for design. The September 2026 redesign supersedes the old 780px sheet, emerald palette, metrics grid, and topbar requirements.
- Keep the supplied phone-bearing CV and all private CV sources outside this public repository. Only the generated Public PDF belongs at `cv.pdf`.

## Known Issues and Blockers

- No blocking issue was found in the current local implementation. The historical browser-plugin blocker below no longer describes this session: browser QA completed successfully.
- Reduced-motion and no-script fallback checks used isolated local fixtures, alongside an actual-script VM test. Native operating-system motion preferences were not changed.
- Dark appearance was tested on the actual preview page. Light appearance was visually tested with an ignored fixture using the same markup/CSS and forced light colors, not by switching the operating system appearance. The actual light/dark media declarations were checked statically.
- Fonts are self-hosted from `fonts/` (since 2026-10-02); system fallbacks are still defined.

## Verification Status

- Latest CV icon pass: the public PDF link is now the fourth 44×44px target beside GitHub/LinkedIn/Email. It displays only `CV` in a 24px area, with a descriptive accessible name and PDF tooltip. Actual desktop and 375×812 mobile views passed, with four aligned targets and no mobile overflow. Keyboard focus shows a 2px outline and the icon uses the existing 180ms lift transition. Light and reduced-motion fixtures passed; reduced mode has no transform or transition. Main content, JavaScript, all 20 references and PDF hash are unchanged. Evidence: `.claude/qa/2026-09-30-cv-icon/`.

- Latest palette pass: verified the live reference background `#0F172A`, heading `#E2E8F0`, body `#94A3B8`, teal `#5EEAD4`, and blue glow `rgba(29,78,216,.15)`. Dark preview matches these base values; its 400px visible glow radius is smaller than the reference's 480px transparent endpoint.
- Actual 1280×800 desktop: glow active, behind content (z=0/1), 800px pseudo-element, 3px surface lift, teal project title, one active Projects item, and correct stretched-link hit. Actual 375×812 mobile: no overflow, no glow, exact undergraduate identity, and 44px contact targets. Console had no warnings/errors.
- Light appearance and reduced motion verified with source-derived fixtures. Reduced fixture reported `scroll-behavior: auto`, hidden glow and zero surface transition duration. The OS preferences were not changed.
- Composited color calculations include the glow center and 0.9 sibling opacity: secondary text is 4.99:1 in light and 5.34:1 in dark at that combined extreme. Normal body contrast is 6.92:1 / 6.96:1. These are numeric CSS color checks, not a complete accessibility certification.
- Body markup, copy, identity, links and inline script are byte-identical to the pre-palette snapshot. Root structure and public CV are unchanged. Current evidence and the before snapshot are under `.claude/qa/2026-09-30-palette/`.

The following bullets record earlier interaction/layout checks; their old glow and opacity values are superseded above.

- Previous refinement: actual dark desktop hover and contact block inspected, light hover and reduced motion checked using isolated fixtures. Lift measured at -3px, glow width 680px, full-project link hit testing passed. The lower outer edge remained hovered and lifted across eight sampled states; the stationary outer buffer fixed the identified 3px boundary gap.
- Actual 375×812 mobile layout and 320px/961px/1280px width checks passed with 44×44 contact targets. At 1280×641, initial CV visibility passed after reducing desktop top margin to 32px. Reduced-motion fixture had no lift, arrow movement, transitions, or glow.
- Eight entry surfaces, three labelled decorative SVGs, 20 unchanged link destinations, unchanged main-section copy, unchanged enhancement script, and canonical Public PDF parity passed. Only approved name/identity and contact presentation changed. The earlier 15/15 script checks remain applicable because script bytes are unchanged.
- Previous refinement evidence is under `.claude/qa/2026-09-30-refinement/`, including `before/`; earlier pass records below remain historical verification.

- HTML structure, unique IDs, and reference audit passed: 20 references (9 internal, 2 local assets, 9 external/mailto). Every internal/local target resolves. No inline event handlers or em dashes in page copy; description metadata matches `.role`.
- The initial redesign was visually reviewed at 1440×1000 desktop and 375×812 mobile in both palettes. The interaction pass reviewed actual dark desktop at 1280×720, light desktop at 1440×1000 using a fixture, and actual mobile at 375×812. Hover/focus feedback, moving arrows, pointer glow, and active navigation were inspected.
- Current interaction-pass responsive checks passed at widths 320, 375, 960, 961, 1280, and 1440, with heights including 640, 641, 720, 812, 900, and 1000. No horizontal overflow; one active navigation item. Compact sticky sidebar at 1280×641 and 1280×720 remained fully reachable. The initial redesign also checked 600, 768, and 1024 widths.
- All six navigation links reached their target sections, with current-section highlighting and sampled intermediate positions confirming native smooth scrolling. Manual reverse scrolling updates the highlight without rewriting the hash. Back/forward restores fragment locations. At 1440×1000, Activities remained active after reaching its target; Skills activated at the document bottom. Back to top returned to scroll position zero and the skip link focused `main#content` again after the interaction changes. Browser console inspection returned no errors/warnings.
- Actual inline-script Node VM checks: 15/15 passed, covering scrollspy boundaries, event batching, resize/load/history events, pointer/reduced-motion gating, and missing-target fallback. These complement browser QA and are not a browser performance benchmark.
- Local HTTP checks returned 200 for `/`, `/favicon.svg`, and `/cv.pdf`, with expected content types. Favicon XML parses; `CNAME` and the `CLAUDE.md` symlink are preserved.
- Public PDF privacy, one-page Letter size, hyperlinks, approved Jan–May project dates, and exact parity with the canonical Public PDF passed. SHA-256: `ef03dc28ae061e6b05f889623e06251d47674f107ca1ee87b1b0c8b271d46ced`.
- Independent static review found a contact-group labeling issue, corrected with `role="group"`; this semantic-only correction does not alter the visual layout.
- `git diff --check` and final diff review passed. Initial screenshots remain under `.claude/qa/2026-09-30/`; current interaction screenshots, fixtures, and smoke-check evidence are under `.claude/qa/2026-09-30-motion/`. All are ignored; no test or build dependency was added.

## Recent Changes

- 2026-09-30: Owner renewed the push request after the earlier automatic-review usage-limit failure. Included the latest footer date and maintenance notes, rechecked Public PDF parity, credential/private-file exclusions and diff whitespace, and refreshed the remote state before branch delivery. The earlier failed attempt created no commit.

- 2026-09-30: Added a quiet 11px footer line, `Last updated: Sep 30, 2026`, with semantic `<time datetime="2026-09-30">`. It is a maintained content-update date. Actual dark desktop/mobile and a light fixture passed without overflow; script and links are unchanged. At that point, no commit/push retry had been attempted after the automatic approval review usage-limit failure; the footer follow-up was left in the working tree for the renewed push request recorded above.

- 2026-09-30: Owner authorized `push`. Confirmed the public repository is `lizhuofei-felix/Felix-Li-0306.github.io`, the working branch is `codex/profile-redesign`, and Pages serves `main`. Prepared the seven scoped tracked changes for commit and push; private CV sources and QA artifacts remain ignored. Current source/reference and public-PDF checks passed.

- 2026-09-30: Replaced the PKUSSI description with the owner's exact sentence: “Completed coursework in International Organizations Law and the Chinese Economy, earning grades of 95/100 and 87/100.” Verified rendered text and `git diff --check`; date and public PDF unchanged.

- 2026-09-30: Removed the repeated `Expected graduation: Jun 2029` from the HKU entry at the owner's request, preserving the date column, minor, CGPA and public PDF. Verified the actual preview text and screenshot; `git diff --check` passed.

- 2026-09-30: Replaced the separate View CV (PDF) line with a CV letter icon as the fourth contact-row item. Reused social-link sizing, colors, focus and motion; retained the original public PDF/new-tab behavior. Removed obsolete CV text-link styles and updated current design instructions. Local QA passed; uncommitted and unpublished.

- 2026-09-30: Matched the reference slate-blue background, slate text and teal emphasis; increased blue glow center from 0.065 to 0.15 in dark mode, with an 800px diameter and linear soft falloff. Moved the glow behind text and reduced sibling dimming to 0.9 for readability. Updated light colors, browser theme colors, favicon and design instructions. Desktop/mobile and fixture-based light/reduced-motion checks passed. Body content and script unchanged; no commit, push or deployment.

- 2026-09-30: Softened and reduced the pointer glow, added a 3px raised hover
  surface with layered shadows, and replaced the left contact list with a
  reference-style GitHub/LinkedIn/Email icon row and separate CV link. Added
  stable outer hover buffers after identifying the moving link target's edge
  gap. Applied the owner's exact identity wording `Statistics Undergraduate
  at HKU`, added the preferred name `Felix`, and updated page/OG titles.
  Reduced the top margin on short desktop viewports to keep all contact links
  visible after adding the name line. Local UI and structural checks passed;
  no commit, push, or deployment was performed.

- 2026-09-30: The owner requested smooth interaction, then explicitly directed
  matching Brittany Chiang's reference-site interactions. Added native smooth
  anchors and a dependency-free inline scrollspy, expanding navigation rails,
  transient entry hover/focus surfaces and sibling dimming, stretched project
  links, animated source arrows, and a subtle pointer-following glow using the
  existing palette. Native fragments and history are preserved. Added reduced
  motion, narrow-screen, keyboard, and no-script fallbacks. The small-height
  desktop sidebar is now sticky down to 641px. Saved the preceding local
  revision under `.claude/qa/2026-09-30-motion/before/`. Website copy, dates,
  public PDF, and domain were preserved. Changes remain local and uncommitted.

- 2026-09-30: Implemented the owner-approved Brittany Chiang-inspired reading
  structure with silver-gray/ink-blue colors, responsive identity sidebar,
  native navigation, and coordinated dark mode. Updated content from
  `LI_ZHUOFEI.pdf` and the live LinkedIn profile, with LinkedIn dates taking
  precedence. Refreshed the phone-free Public CV through its private generator.
  Full local verification is recorded above and in `design-qa.md`. Preserved
  the pre-redesign backup and all historical entries below. Work is local and
  uncommitted on `codex/profile-redesign`; no deployment has occurred.

- 2026-09-29: Reinitialized the repository context for the current maintenance
  session. Re-read `AGENTS.md`, `README.md`, and the existing handoff notes;
  confirmed that the working tree starts clean on branch `work`; and verified
  the root-level static-site structure without changing the published page.
  The HTML parser/reference audit passed with all 16 references accounted for
  (6 internal anchors, 2 local assets, and 8 external or `mailto:` links), no
  missing local files, and no parse errors. A local HTTP preview returned 200
  for `/`, `favicon.svg`, and `cv.pdf`. `git diff --check` passed. The requested
  `pdftotext` privacy check could not run because Poppler is not installed in
  this environment; a binary-string fallback found no `+852` or `+86` prefix.

- 2026-09-05: Updated education to Minors: Computer Science and Finance, the GitHub profile to lizhuofei-felix, and project links to the verified renamed repositories air-helper and comp2113-text-game. Refreshed cv.pdf from the current Public English variant. GitHub API confirmed both canonical project URLs. HTML parsing and internal/local asset checks passed; public PDF is byte-identical to the CV repository public output, contains no phone prefixes, and is one-page Letter. Playwright desktop (1280px) and mobile (375px) screenshots in light/dark appearance inspected; changed text and links wrap normally. No CSS or layout changes. git diff --check passed.

- 2026-08-17: Published the CV and linked it from Contact, which needed a redacted build rather than a link. The CV lives in a separate *private* repo and its PDFs ship as *private* releases, so neither could be linked from a public page: a visitor would get a login wall, and making them public would expose the phone number the site deliberately omits. The CV repo's English generator now emits a third variant alongside Standard and Print — `LI_ZHUOFEI_Resume_Public_2026`, the standard layout with the phone segment stripped, rebuilt from the saved standard file so the print variant's rewritten link text cannot leak into it. That PDF is copied here as `cv.pdf` and linked as a fourth Contact row (Email, GitHub, LinkedIn, CV), reusing the existing `.contact-link` markup with a document icon; no CSS changed. `AGENTS.md` gained a `cv.pdf` row stating that only the `Public` variant may ever be copied here, with the `pdftotext` check to run before committing, and its reference count went from 15 to 16.
  Verification: the published PDF contains no `+852` / `+86` match, and its contact line reads `lizhuofei@connect.hku.hk | GitHub | LinkedIn | lizhuofei.com` against the standard variant's identical line with the phone prefix; one page, Letter, rendered and read in full. In the preview all six anchors resolve and `cv.pdf` returns `200 application/pdf`. All four Contact rows compute the same grid (`140px 435px` desktop, one 301px column at 375px) and the same dark-mode tokens (`rgb(87, 201, 166)` icon, `rgb(231, 233, 231)` value); no horizontal overflow at 375px. `git diff --check` passed.
- 2026-08-17: Replaced the positioning sentence with the owner's own wording: *HKU Statistics undergraduate with interests in statistics and data science, looking for early research opportunities.* Applied to `.role`, `<meta name="description">` (which keeps its `LI ZHUOFEI: ` prefix), and `og:description` together, as the sync rule in `AGENTS.md` requires. The sentence changes what the page opens with: it was a summary of what the owner has done, and is now a statement of what he is looking for. Everything the old half-sentence claimed — quantitative coursework, AI product development, software engineering — is still on the page, and now sits under Education, Projects, and Capabilities where a reader can check it, rather than being asserted up front.

  The named courses added earlier today outlive the sentence that prompted them. They were put there to support the phrase "quantitative coursework", which this edit removes, but they are worth more now than they were then: an objective sentence puts the burden of evidence entirely on the sections below it.

  Verification: `static-site` preview reloaded from the served file at 1280×900 — all three strings read back identically (the meta description matching after its name prefix), `.role` now occupies two lines instead of three, the four profile metrics keep their distributed-whitespace grid untouched, and there is no horizontal overflow. `git diff --check` passed.

- 2026-08-17: Backed the "quantitative coursework" claim with actual courses. The positioning sentence has always said the owner combines *quantitative coursework* with hands-on experience, but nothing on the page named a single quantitative course — the HKU entry listed only CGPA, professional core, and minor, and the only courses spelled out anywhere were PKUSSI's law and economics ones. The other half of that sentence had three project entries behind it; this half had nothing a reader could check. The HKU entry now carries a fourth `.entry-note`: `Selected coursework: Linear Algebra (A+), Programming Technologies (A+), Multivariable Calculus (A), Statistics: Ideas and Concepts (A)`. Grades are the owner's, supplied with the course names.

  Labelled **Selected coursework**, not "Core courses" as first suggested, for two reasons: these four are what has been taken so far rather than the BStat's core set, and `Professional Core: Statistics` already sits two lines above, so "core" would be doing two different jobs in one entry. PKUSSI's own label stays `Coursework:` in the CV, where it really is the complete list.

  Verification: `static-site` preview at 1280×900 dark and 375px light — the note wraps to two lines at desktop and four on mobile, sits inside the existing `.entry-note` rhythm with no new styles, and neither width overflows. Still zero em dashes in the rendered text. `git diff --check` passed.

- 2026-08-17: Added LinkedIn as a third row in Contact, at the owner's request, pointing at `https://www.linkedin.com/in/zhuofei-li-97b025400/`. The URL was asked for rather than guessed: a profile link publishes straight to the live site, and a wrong slug would send visitors to a stranger. The row reuses the existing `.contact-link` structure exactly, so it inherits the `140px minmax(0, 1fr)` grid that `.contact-link` and `.skill-group` deliberately share, and confirms as `140px 526px` on both, matching the two rows above it. The icon is the LinkedIn brand glyph as an inline 24×24 `currentColor` path, the same treatment the GitHub mark already uses, so it follows the accent in both palettes rather than introducing a brand colour. `.contact-value` drops the protocol and trailing slash (`linkedin.com/in/zhuofei-li-97b025400`) to read like the GitHub row. Reference count is now 15 (6 internal anchors, `favicon.svg`, 8 external/mailto), and `AGENTS.md` was updated from 13.

  Not added to the CV: its contact line already runs phone, phone, email, GitHub, and the site, and a fifth entry would crowd a line that has to stay on one row at Letter width. The site carries LinkedIn; the CV points at the site.

  Verification: `static-site` preview reloaded from the served file at desktop and at 375px light — all three rows resolve their hrefs, the LinkedIn glyph renders as the mark rather than a filled box at 18×18, and there is no horizontal overflow at either width. The value string wraps onto a second line on mobile, which is expected for a URL of that length and breaks cleanly. `git diff --check` passed.

- 2026-08-17: Settled on one label for a course project. *Shelter Seconds* said `HKU COMP2113 Group Project` while AirHelper said `HKU CCAI9028 Course Project`, two names for the same kind of thing sitting one entry apart; both now say **Course Project**. `Group` was the weaker of the two anyway — every entry in the section was group work, so it distinguished nothing, while `Course` is what actually separates these from the internship and the summer school. The CV was changed the same way, `香港大学 COMP2113 小组项目` becoming `香港大学 COMP2113 课程项目` in both Chinese generators.

  Verification: `static-site` preview reloaded from the served file — both Project subtitles read back as expected (`Team Leader · 2026 LIGHT Creative Camp: … · HKU CCAI9028 Course Project` and `Team Leader · HKU COMP2113 Course Project`), all 6 anchors resolve, no em dash in the rendered text, no horizontal overflow. `git diff --check` passed.

- 2026-08-17: Renamed the first Project entry from the competition to the thing that was built. `.entry-title` is now **AirHelper**, and `2026 LIGHT Creative Camp` moved into `.entry-subtitle` as the context it always was: `Team Leader · 2026 LIGHT Creative Camp: AI Technology × Social Impact Innovation and Entrepreneurship Program · HKU CCAI9028 Course Project`. This is what the entry-shape rule in `AGENTS.md` already asked for — the title is the project, the subtitle is the role and the setting — and it now matches the *Shelter Seconds* entry beside it, whose title has always been the game rather than COMP2113. It also lines the title up with the repository the date row links to. The title is the bare project name, with no descriptor after it; *Shelter Seconds* carries one (`: Terminal Survival Game`), so a parallel `AirHelper: Air Quality Advisory Web App` is available if the owner ever wants the two symmetrical.

  Verification: `static-site` preview at 1280×900 dark, reloaded from the served file — the title reads `AirHelper`, the subtitle carries all three segments in order, all 6 internal anchors resolve, no em dash appears in the rendered text, and there is no horizontal overflow. `git diff --check` passed.

- 2026-08-17: Built out the 2026 LIGHT Creative Camp entry with its course affiliation, its architecture, and its repository. Three changes to the one entry. `.entry-subtitle` now ends `&middot; HKU CCAI9028 Course Project` — the project doubles as the owner's course project, and the form matches what the *Shelter Seconds* entry already uses for `HKU COMP2113 Group Project`, so course affiliation sits in the subtitle beside the role rather than in `.entry-meta`. `.entry-meta` gained a link to [AirHelper](https://github.com/Felix-Li-0306/AirHelper), which puts both Project entries on the same date-plus-repository shape. And a second bullet records the vibe-coding practice taught in CCAI9028 and the agent workflow it produced: *data retrieval, LLM interpretation, and advice generation chained as discrete steps*. The owner was asked whether "agent workflow" described the product or the team's development process, and answered the product — so it is stated as the prototype's architecture, not as a working method, and the vibe-coding half stays where it belongs, as how the thing was built. Reference count is now 14 (6 internal anchors, `favicon.svg`, 7 external/mailto).

  Also corrected what the project actually is. Verifying the repository link surfaced that AirHelper's README describes an *air quality* interpretation and health advisory assistant for Hong Kong, built on AQHI and pollutant feeds, while this page had called it an "LLM **weather** interpretation web app" since the entry was written. The owner confirmed it was always air quality, so the first bullet now says so. The word `weather` no longer appears anywhere in `index.html`. The second bullet's "data retrieval" was left generic on purpose — the first bullet now establishes the domain, and naming the feeds twice would only pad the entry. Open item: the CV deliverables carry the same "weather" wording and also lack CCAI9028 and the repository link, so three details need to follow there.

  And removed every em dash from the page copy, at the owner's instruction. Five occurrences: the two PKUSSI course bullets, where `&mdash;` introduced the course description and became a colon; the CAS investment-cycle bullet, where a pair of `&mdash;` bracketed an aside and became parentheses; the new agent-workflow bullet, where it introduced the list of steps and became a colon; and the *Shelter Seconds* entry title, `Shelter Seconds &mdash; Terminal Survival Game`, now `Shelter Seconds: Terminal Survival Game`. The title is the one that changes a name rather than punctuation, so it is the one to revert if the owner wants the original back. En dashes are untouched: `&ndash;` is a different mark doing a different job, and all four date ranges still use it. `AGENTS.md` records the rule, and its copy-conventions entry no longer lists `&mdash;` among the entities to use.

  Verification: `static-site` preview at 1280×900 dark and 375px mobile light — no horizontal overflow at either width, the subtitle wraps to two lines at desktop and three on mobile, and the new bullet and repository link follow the existing entry rhythm. All 6 internal anchors resolve with no broken targets; the four `<a>` externals are the two GitHub repositories, the profile link, and the `mailto:`. Rendered page text re-read after the air-quality correction: the served copy carries the new wording and contains no occurrence of "weather". Re-read again after the dash sweep: zero em dashes in the rendered text, four en dashes (the date ranges), all 6 anchors still resolving and no horizontal overflow. `git diff --check` passed.
- 2026-08-17: Moved the custom domain from `me.byfelix.xyz` to `lizhuofei.com`, and gave the old address a redirect of its own. A Pages site holds exactly one custom domain, so this was a move rather than an addition — the owner confirmed `lizhuofei.com` should be primary. Order mattered: DNS first (apex `@` to the four GitHub addresses `185.199.108-111.153`, `www` CNAME to `felix-li-0306.github.io`, replacing an apex CNAME that pointed at `me.byfelix.xyz` and therefore 404'd — GitHub matches on the Host header and will not serve, or issue a certificate for, a domain no Pages site claims), then the repository (`CNAME`, `og:url`, and the domain named in `README.md` and `AGENTS.md`). The `CNAME` file itself had already been changed from the GitHub web UI in `2599e25`, so the local commit was rebased onto it. `AGENTS.md` now records the one-domain-per-site limit.

  The old address is served by a new public repository, [me.byfelix.xyz](https://github.com/Felix-Li-0306/me.byfelix.xyz) (local checkout `~/Projects/me.byfelix.xyz`): `CNAME`, an `index.html` carrying `rel="canonical"`, a meta refresh, and a script that forwards path, query, and fragment, plus a `404.html` copy so deep links redirect instead of dead-ending. **No DNS change was needed** — `me.byfelix.xyz` still points at `felix-li-0306.github.io`, and GitHub routes by Host header. It is a client-side redirect by necessity: static hosting cannot return a 301, so deep links still carry a 404 status while the browser moves on, and the canonical link is what search engines follow. DNSPod's own URL forwarding was tried first and refused: the domain has no ICP filing.

  Verification: `https://lizhuofei.com/` returns 200 with the new `og:url`; `www` and plain `http` both 301 into it; `https://me.byfelix.xyz/` serves the redirect page and a real browser lands on `lizhuofei.com`. Let's Encrypt certificates were issued automatically within minutes — one covering `lizhuofei.com` and `www.lizhuofei.com`, one for `me.byfelix.xyz` — both expiring 2026-11-14 and renewing on their own; enforce-HTTPS is on for both sites. Local `dig` was useless throughout, since the machine's proxy answers A queries from the `198.18.0.0/15` fake-IP range; Cloudflare DoH was used instead. Open item: the four CV deliverables still print `me.byfelix.xyz`, which now redirects — switching them to `lizhuofei.com` means editing three build scripts and regenerating.
- 2026-08-17: Changed the display serif from `Fraunces` to `EB Garamond`, after the owner said the name did not read as formal enough. Two causes, both addressed. The face: Fraunces is a soft display serif whose design axes are literally `SOFT` and `WONK`, so it carries a deliberate quirk that works against a formal document. The spacing: `h1` set all-caps `LI ZHUOFEI` at `letter-spacing: -0.01em`, and negative tracking on capitals reads cramped rather than dignified — capitals need positive tracking. `h1` is now `EB Garamond` 500 at `+0.07em`, with the size bumped from `clamp(2.2rem, 6vw, 3.6rem)` to `clamp(2.3rem, 6.2vw, 3.7rem)` to offset Garamond's smaller apparent size at equal px. `.brand` follows the same token, at `1.08rem` / 600 / `+0.08em` (was `1.02rem` / 560 / default) so the small caps in the topbar hold up. The Google Fonts request swapped the `Fraunces:opsz,wght@9..144,400..600` axis for `EB+Garamond:wght@400..600`; `Inter` is untouched, and the serif is still confined to `h1` and `.brand`. The choice was made from a rendered seven-way comparison (Fraunces as-is, Fraunces with corrected tracking, EB Garamond, Source Serif 4, Libre Baskerville, Playfair Display, Cormorant Garamond, Spectral); the owner picked EB Garamond. `README.md` and `AGENTS.md` updated to name the new face, and `AGENTS.md` now records the positive-tracking rule so the negative value does not come back.
  Verification: `static-site` preview at 1200px in light and dark and at 375px mobile — the name renders in EB Garamond at all three, no horizontal overflow, and the mobile `h1` still fits one line. No console errors, so the web font loads. `git diff --check` passed. Only `index.html`, `README.md`, and `AGENTS.md` changed; no anchors or local asset references were touched, so the 13-reference count stands.
- 2026-08-16: Replaced the favicon glyph at the owner's request. The head-and-shoulders avatar became a `</>` code mark, redrawn as vector paths from a reference image the owner supplied rather than embedded as a raster. The chip is unchanged — same 52×52 rounded square, same `#f7f8f8` fill and `#d8dddc` border — and the glyph uses the page accent `#0f4d3f` at 5px with round caps and joins, so the icon still follows the one-accent rule. `index.html` needed no change: the file name and the `rel="icon"` link stayed the same. The first attempt let the slash collide with the chevron tips — the owner spotted it — so the geometry follows the reference image's own trick instead: the slash spans `y` 18&ndash;46 while the chevrons span 22&ndash;42, so where the slash comes closest horizontally it is already past the chevrons vertically. Chevron arms were also narrowed to 7.5 units and pushed outward, leaving about 3.4 units of clearance on both sides. Verified by rendering the served SVG at 16, 32, 64, and 220px over both white and near-black backgrounds; the three strokes read as separate at every size and the light chip stays readable against dark browser chrome. Still no `/favicon.ico` fallback, so clients that request that path directly get a default icon.
- 2026-08-16: Aligned the page with the CV repo after a document-by-document comparison, and fixed the inconsistencies that comparison exposed. Content: the positioning sentence dropped "a technical focus across statistics, AI, and finance" — the outlier across all four CVs, left over from the Decision Analytics era — for the CV's own wording about statistics, data science, AI product development, and software engineering, applied to `.role`, `<meta name="description">`, and `og:description` together. Format: the CAS internship went from `Jun 1&ndash;30, 2026` to `Jun 2026` at the owner's instruction (PKUSSI keeps `Jul 6&ndash;31, 2026`, where the exact window is the point); `June 2029` became `Jun 2029` to match the profile metric; the Project section heading and its nav link became `Projects`; `Group Leader` and `Team Leader` collapsed to one label. Structure: every entry now leads with the organisation, institution, or project and carries the role in `.entry-subtitle`, where Experience and Projects previously led with the role while Education led with the institution. Capabilities now shows `English (fluent)` / `Mandarin (native)`, the proficiency the CV always carried. `AGENTS.md` gained the entry-shape and date-precision rules this settled. The corresponding CV-side changes (CAS scope wording, FastAPI, `AI Technology ×`, the skills grouping, and the file renames) are in the CV repo's own history.
  Verification: `static-site` preview at 1280px and 375px in dark appearance — no horizontal overflow at either width, the `.skill-group` grid collapses to one column on mobile as designed, and the Projects entry title and subtitle each stay on one line at desktop. Full rendered text read back from the served page and checked entry by entry against the four regenerated PDFs. Scrolled screenshots were not capturable — the preview pane returns a top-of-page frame regardless of scroll position, the same limitation recorded on 2026-08-06. `git diff --check` passed.
- 2026-08-16: Collapsed the two instruction files into one. `CLAUDE.md` and `AGENTS.md` carried the same rules in parallel and had to be kept in sync by hand; `AGENTS.md` now holds the merged content (renamed from `CLAUDE.md` so its history follows) and `CLAUDE.md` is a committed symlink to it (git mode `120000`). Folded in what only the old `AGENTS.md` said: keep the site dependency-light unless the owner approves a technology change, keep dates and entry structure consistent across sections and with the CV repo, use semantic HTML with keyboard-visible focus styles, do not relocate `CNAME`/`index.html`/`favicon.svg` without approval and a reference check, verify no missing local assets or HTML parse errors, preserve unrelated uncommitted work, and never commit credentials. This is now the owner's global convention for every repository, recorded in `~/.claude/CLAUDE.md`; the CV repo was converted the same way. Caveats accepted: GitHub's web view shows the symlinked side as a link entry rather than rendered markdown, and Windows clones need symlink support.
- 2026-08-16: Corrected the *Shelter Seconds* project dates from `Mar 2026&ndash;May 2026` to `Jan 2026&ndash;May 2026`. A cross-check against the CV repo (`../CV`, all three build scripts and the five generated deliverables) found the two documents disagreeing on the same project; the owner confirmed the CV's Jan&ndash;May range is the accurate one. Only the `.entry-meta` date string changed — the LIGHT Creative Camp entry above it keeps `Mar 2026&ndash;May 2026`, which matches the CV. The date was the only real conflict: this page's `Group Leader` / "Led a five-person team" and the CVs' "as a team" / "Collaborated on" are compatible descriptions of the same role, the CVs simply being less specific, so neither side was changed. Browser QA was not possible — port 4173 is held by another session's `static-site` server and `http://localhost:4173` is blocked by policy in this session's Browser pane; the change is a text-only edit inside an existing `.entry-meta` element, and `git diff --check` passed.
- 2026-08-16: Swept the custom domain from `www.byfelix.xyz` to `me.byfelix.xyz` across the repository. The live one was `index.html`'s `og:url`, which still advertised the old host in social previews; the rest were documentation (`README.md`, `AGENTS.md`, `CLAUDE.md` intro and the `CNAME` table row). `CLAUDE.md`'s reference-count line was also corrected from 12 to 13 (6 internal anchors, `favicon.svg`, 6 external/mailto). The only surviving `www.byfelix.xyz` string is inside the dated entry below that records the change, which is left as history. Also deleted the now-redundant `CV-git-backup-2026-08-16.git` and `webhook-647543427-backup.json` from `~/Projects`, after re-verifying the restored CV repo (both commits present, `fsck` clean, 13 modified files intact, `main` in sync with `origin/main`).
- 2026-08-16: Linked the CV repo into this working tree as a git-ignored symlink instead of vendoring it. The CV folder had been dropped inside this repo as a nested git repo; it was briefly committed here (33 files / 1.5MB) before GitHub's own docs confirmed that making this repo private would not have protected it — "GitHub Pages sites are publicly available on the internet, even if the repository for the site is private", private publication requires GitHub Enterprise Cloud, and on GitHub Free a Pages repo must be public at all. That commit was never pushed and has been dropped; `CV/` now lives at `/Users/lizhuofei/Projects/CV` with its own history restored from the backup at `/Users/lizhuofei/Projects/CV-git-backup-2026-08-16.git`, and `CV` in this repo is a symlink to `../CV` ignored via `/CV` in `.gitignore`. Verified after restore: `git fsck` clean apart from harmless dangling trees, `main` in sync with `origin/main`, all 13 modified files (147 insertions / 58 deletions) and the untracked additions still present, 72 working files. `git status --porcelain -- CV` returns nothing, so no CV content can reach GitHub Pages. `CLAUDE.md` and `AGENTS.md` document the arrangement and the reason.
- 2026-08-16: Deleted the repository's only webhook (id 647543427, `push` → `https://me.byfelix.xyz/deploy.php`, created 2026-06-29) at the owner's request; its configuration is saved at `/Users/lizhuofei/Projects/webhook-647543427-backup.json`. Noted for follow-up: `me.byfelix.xyz` is a CNAME to `felix-li-0306.github.io`, which serves static files only and cannot execute the PHP endpoint the hook was posting to, yet the hook's last response was 200 OK.
- 2026-08-16: The custom domain changed from `www.byfelix.xyz` to `me.byfelix.xyz` in commit `de2434b` (pushed from the GitHub web UI, not from this working tree). `README.md`, `AGENTS.md`, and older `PROGRESS.md` entries still say `www.byfelix.xyz` and need a sweep once the migration is confirmed final.
- 2026-08-16: Reworked the Capabilities section at the owner's direction — added `Bash` to Technical, reordered Technical to Python/C++/Bash and Languages to English/Mandarin, and replaced the Analytical chips `Probability` / `Statistics` with `Statistical inference` / `Regression`. The Analytical wording is grounded in the HKU SDST1600 "Statistics: ideas and concepts" syllabus (inference: estimation, hypothesis tests, confidence intervals; regression), which the owner confirmed taking; the old chips merely restated the BStat degree already stated three times elsewhere on the page. A proficiency-label experiment (`.skill-level` spans reading Working/Proficient/Familiar) was built, reviewed, and reverted in full at the owner's decision — no trace remains. Browser QA passed at 1280px and 375px in both light and dark: all three skill rows stay on one line at both widths, with no horizontal overflow.
- 2026-08-16: Qualified the Technical capability chip as `Python (NumPy)` at the owner's instruction (owner chose the in-chip form over separate library chips). Browser QA passed via the `static-site` preview at desktop width in dark appearance and mobile width in light appearance; the chip wraps normally in the flex list (129px wide at desktop) and no grid alignment changed.
- 2026-08-06: Reordered the page so Education appears above Experience, and reordered the topbar nav links to match. Section dividers adapt automatically (adjacency-based). Verified in the desktop preview; `git diff --check` clean.
- 2026-08-06: Changed the contact email from lizhuofei0306@outlook.com to the HKU address lizhuofei@connect.hku.hk (both the `mailto:` link and the visible value). Verified the served `mailto:` href and the rendered value in the desktop preview.
- 2026-08-06: Added a second Project entry for the HKU COMP2113 group project *Shelter Seconds* (C++ terminal survival game, group leader, Mar–May 2026) with a link to its GitHub repository, and wrapped both Project entries in a `<div class="entry-list">` so the section matches the Experience/Education entry rhythm. Copy kept factual to the repo; leadership stated as the owner's own account. Browser QA passed at mobile width in light and dark; the new entry reuses the already-verified Education `.entry-list` divider/spacing pattern (a true desktop-width screenshot was not capturable because the local preview pane does not render a viewport wider than its native size).
- 2026-08-06: Changed Professional Core from Decision Analytics to Statistics in both the profile metrics and the HKU education entry, and added a Computer Science minor to the education entry. Browser QA passed at desktop and mobile widths in light and dark appearance via the `static-site` local preview.
- 2026-07-14: Rebalanced the four profile metrics with equal distributed whitespace and aligned Contact values to the Capabilities value column; final browser QA remains pending.
- 2026-07-14: Renamed the Decision Analytics label from `Major` to `Professional Core` in both profile and education sections.
- 2026-07-14: Confirmed that `AGENTS.md` and `PROGRESS.md` should be version-controlled and remain outside `.gitignore`.
- 2026-07-14: Removed the Finance minor reference from the HKU education entry.
- 2026-07-14: Initialized `AGENTS.md` and `PROGRESS.md`, removed the approved unused `avatar.png`, and preserved the remaining root-level site structure without renames or file moves.

### 2026-09-06 CCAI9028 subtitle

- Removed the LIGHT Creative Camp phrase from AirHelper at the owner's request. Subtitle now reads `Team Leader · HKU CCAI9028 Course Project`, matching the updated CV.
- Refreshed `cv.pdf` from the regenerated Public variant; verified no phone prefixes and exact byte equality with the CV repository's public PDF.
- HTML parsing, internal anchors/local asset references, and `git diff --check` passed. Local browser preview was blocked by the browser URL policy; desktop/mobile and light/dark visual QA are not claimed. Publication authorized by the owner in the follow-up request; deployment verification follows the push.

### 2026-09-06 CV alignment

- Refreshed the public CV with consistent entry hierarchy: institution/project names align left, subtitles and repository links indent beneath them, bullet text uses hanging indentation, and dates align right.
- Public PDF remains one Letter page, visually inspected, with unchanged text and no phone numbers. Website HTML is unchanged.
