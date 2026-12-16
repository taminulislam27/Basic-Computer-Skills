# AGENTS.md

## What this repo is

- A static website for a beginner "Basic Computer Skills" course (instructor: Taminul Islam), deployed on GitHub Pages from branch `main` (repo root = site root): https://taminulislam27.github.io/Basic-Computer-Skills/
- `index.html` (root) is the homepage: cards linking to each lecture, plus disabled "coming soon" placeholder cards for lectures 05–15.
- `lectures/lecture-NN-<slug>.html` are the standalone interactive decks. `README.md` is the 24-session curriculum plan.
- Deck ↔ curriculum mapping is **not** 1:1: `lecture-00` = Week 1 / sessions 1–6 and `lecture-01` = Week 2 / sessions 7–12 (`data-s` = session numbers). `lecture-02`–`04` are topic decks (parts 1–4 + final) re-scoping overlapping README sessions. Lectures 05–15 (PDFs, spreadsheets, cloud, safety, notes, citations, calendar, learning platforms, CV/LinkedIn, responsible AI, troubleshooting) are planned; see the coming-soon cards in `index.html`.

## Run / verify

- There are **no** install/build/lint/test commands (no `package.json`, Makefile, or CI). Do not invent any. GitHub Pages deploys branch `main` as-is; pushing to `main` publishes.
- Verify locally by opening `index.html` directly (double-click) **and** via `python -m http.server` from the repo root: click through cards and decks, exercise widgets, check the browser console for JS errors. After pushing, re-verify on the live Pages URL.
- Each deck is one self-contained HTML file. The only external requests are Google Fonts; everything else is inline CSS/JS/SVG, so decks work offline (fallback fonts) except that hosting gives them a shared origin.
- **All links must be relative** (`lectures/lecture-04-presentations.html`, `../index.html` from inside a deck). Never use absolute paths like `/lectures/…` — the Pages project site lives under the `/Basic-Computer-Skills/` subpath, and relative links also keep `file://` use working.

## Anatomy of every lecture file (same skeleton)

- Lines 1–6: minified artifact-export head shim (safe-area reset style, `<title>` *after* `</head>`, `claude:viewport-fit-sides` meta) plus font links. Leave this alone; browsers tolerate it. (`index.html` deliberately uses a proper `<head>` instead — don't "fix" the decks to match, or vice versa.)
- Main `<style>` from line 7: theme CSS variables in `:root`, then slide/widget CSS. The first ~36.6 kB is byte-identical core CSS shared by all decks; per-lecture CSS (including an `upgrade:` block) is appended after it. `index.html` copies the same `:root` variables (light + `prefers-color-scheme: dark`) but has its own small stylesheet and **no JavaScript** — its cards are plain `<a>` links.
- Deck body: `header.bar` (brand, Home link to `../index.html`, XP chip, who/progress), `main#deck` with `section.slide[data-s][aria-label]` slides, `aside#notes`, and `nav` (prev/next, `#chips`, `#count`).
- One `<script>` IIFE at the end of each deck: `ICONS` map → `XP CORE` → `DECK NAVIGATION` → one immediately-invoked widget per slide (`/* ----- NAME ----- */` sections) → quiz/boss, badges, wrap-up, teacher-notes sections (order varies slightly in lecture-00/01) → `setCur(0);` (lecture-02–04 call `journey(...)` just before).

## Coupling that breaks silently

- `data-s` on slides must match the `SESS` array in DECK NAVIGATION (drives chips/roadmap); in lecture-02–04 the trailing `journey([...])` badge-id lists must also match `award('<id>', ...)` calls and the `BADGES` array. Rename in one place only and the chip/roadmap/badge silently dies.
- Teacher-notes map `N` is keyed by the **exact** slide `aria-label`. Renaming a label without updating `N` silently falls back to a generic 5-minute note.
- Widget IIFEs run at load and look elements up by id (`qs('#...')`). A missing/renamed id throws and kills the rest of the script, including `setCur(0)` — frozen deck, all later widgets dead. Every id referenced in JS must exist in markup or be JS-generated (e.g. `bd-*` badges).
- `data-ic="<name>"` must exist in the `ICONS` map or the icon renders empty.
- `localStorage` keys are unique per lecture (`bcs-xp`, `bcs2-xp`, `l2-xp`, `l3-xp`, `l4-xp`, plus `*-wrap`; L00 also `bcs-typing`, `bcs-race`). Keep them unique — when served from one origin (GitHub Pages, `http.server`) duplicate keys share XP/progress across decks. Don't rename existing keys; that wipes student progress. Use the next number for new lectures (`l5-xp`, `l6-xp`, …).
- `mcq(container, [[question, [options], correctIndex, why], ...], passXP, onPass, failMessage)` is the quiz/boss helper in lecture-02–04 only; lecture-00/01 quizzes use older inline code. Helper definition order varies (`mcq`/`journey`/`scene` early in L04, late in L02/L03) — check where a helper is defined before calling it from a load-time IIFE in that file.

## Duplication — the main trap

- There is **no generator or shared assets**: core CSS/JS is copy-pasted into every deck. A fix to shared behaviour (navigation, XP, icons, theme) must be hand-applied to all of them.
- For a new lecture, copy the newest deck (`lectures/lecture-04-presentations.html`) as the template → save as `lectures/lecture-NN-<slug>.html` (lowercase-hyphen slug; the decks were renamed from spaced filenames at deploy time — don't reintroduce spaces) → then change its localStorage keys, ids, `SESS`/`journey` data, badge ids, and teacher notes to match the new slides.
- Adding a slide to an existing deck means wiring all of: `section.slide` (unique `aria-label` + correct `data-s`), its widget IIFE + any `#id` element it queries, an `award()` id + matching `BADGES` entry, and a teacher-notes entry. (In lecture-02–04 the final quiz/boss slides use `data-s="5"`.)
- Publishing a new lecture also means flipping its `index.html` coming-soon card into a live `<a class="lec">` card with the new relative `lectures/…` href, description, and slide/session meta.

## Content conventions

- Audience: complete-beginner HSC science student, Windows laptop, Microsoft Office where available else Google Docs/Sheets/Slides. Keep language simple English; mention both Office and Google equivalents where relevant.
- Every slide is interactive ("something to click, type or try") and most award XP via `award(id, pts, label)` once per activity id. Teacher notes carry per-slide minute budgets for the 60-minute session shape in `README.md`.
