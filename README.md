# LI Zhuofei | Professional Profile

Professional personal profile for LI Zhuofei, published with GitHub Pages at [lizhuofei.com](https://lizhuofei.com/).

## Overview

This repository contains a single-page personal profile built with plain HTML, inline CSS, and a small inline JavaScript enhancement. There is no framework, package manager, build step, or JavaScript dependency. The page presents LI Zhuofei's Statistics and Computer Science background, research interests, project contributions, internship experience, and campus service. All content and links remain usable with JavaScript disabled.

## Files

- `index.html` - the full single-page professional profile, including inline styles and progressive-enhancement script.
- `favicon.svg` - browser tab icon for the site.
- `cv.pdf` - the public CV (no phone number), synced automatically from the separate private CV repository `lzffelix/cv`.
- `CNAME` - custom domain configuration for GitHub Pages.
- `AGENTS.md` - repository working instructions; `CLAUDE.md` is a symlink to it.
- `PROGRESS.md` - cross-session handoff and verification status.
- `design-qa.md` - visual QA findings and evidence for the reviewed revision.

An optional, git-ignored `CV` symlink can point to a local checkout of the private CV repository. Never include that repository or its private deliverables in this public site.

## CV sync

When the Public PDF at the root of `lzffelix/cv` changes on its `main`, that repository's `sync-site-cv.yml` workflow checks it (one page, name and email present, no phone number) and commits it here as `cv.pdf`. Only `cv.pdf` is changed; page text and the `Last updated` date are edited by hand. See the CV repository's README for the deploy key and how to stop or rotate it.

## Local Preview

Open `index.html` directly in a browser, or run a simple local server from the repository root:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:4173`.

There is no test, lint, format, or build command. Verification consists of checking HTML and references, reviewing the diff, and previewing desktop and mobile layouts at both widths. Consult `PROGRESS.md` and `design-qa.md` for the checks actually completed; the instructions below are requirements, not verification results.

## Design Style — read before changing the UI

The page is a plain terminal session that works as a table of contents: a large
block-letter name, then directories to open. Each directory opens as a block below, and a
prompt at the end accepts typed or tapped commands. It was approved by the owner on 2026-12-24
so the site no longer reads like a second copy of the CV. The interface should explain
itself; decoration that reads as generated (glows, gradients, cards, captions, slogans)
stays out. The working rules are in `AGENTS.md`.

**Content**

- The supplied CV and LinkedIn profile are the content sources. The owner specified that LinkedIn dates take precedence where the sources differ; keep the public CV consistent with the approved website dates.
- Copy must reflect the actual scope of each role. Preserve "Participated in" and "Attended" where those describe the contribution. Do not strengthen roles, ownership, or outcomes without confirmation from the owner.
- Entry titles follow the Public CV headings: `Role, Organisation` for projects, experience, and activities (the institution for Education). Subtitles hold the remaining context (degree, course project, location); dates use a separate `.entry-meta` line.
- Dates use month-level precision, with an en dash for ranges. Distinguish course grades from project scores, and research interests from completed research experience.
- The subdued footer `Last updated` line records the actual website update date as static text. When content or interface changes, update both its `<time datetime="YYYY-MM-DD">` value and visible date together; never substitute the visitor's current date or `document.lastModified`.
- Page copy uses HTML entities such as `&ndash;` and contains no em dashes.
- The bio line under the name (`.role`) and the `<meta name="description">` / `og:description` should stay in sync with each other.
- The `h1` draws `LI ZHUOFEI` and is labelled `LI Zhuofei`, with the preferred name `Felix` below it. The page title and `og:title` are `LI Zhuofei (Felix) | Statistics Undergraduate at HKU`, preserving the owner's preferred name and explicit undergraduate status.
- `cv.pdf` comes only from the CV repository's root `LI_ZHUOFEI_Resume_Public_2026.pdf`, through the sync workflow. Never copy the phone-bearing Base or an archived CV into this repository.
