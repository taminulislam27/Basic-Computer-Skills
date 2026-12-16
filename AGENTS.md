# AGENTS.md

## Repo shape

- Static site with **no** install/build/lint/test tooling (no `package.json`, Makefile, or CI — don't invent commands). GitHub Pages serves the repo root from branch `main`: pushing to `main` publishes.
- `index.html` = homepage (no JavaScript; cards are plain `<a>` links). `lectures/lecture-NN-<slug>.html` = standalone decks. `README.md` = curriculum + learner journey, **not** 1:1 with decks: L00 = Week 1 / sessions 1–6, L01 = Week 2 / sessions 7–12; L02–04 are topic decks (parts 1–4 + final) re-scoping overlapping sessions. L05–15 exist only as coming-soon cards in `index.html`.

## Run / verify

- Verify by opening `index.html` directly (`file://`) **and** via `python -m http.server` from the repo root: click through cards and decks, exercise widgets, check the browser console. Re-verify on the live Pages URL after pushing.
- **All links relative** (`lectures/lecture-04-presentations.html`, `../index.html` from a deck). Never `/lectures/…` — the Pages project site lives under `/Basic-Computer-Skills/`, and relative links keep `file://` working.
- Decks are self-contained: Google Fonts is the only load-time external request (fallback fonts offline). Everything else is inline CSS/JS/SVG; one shared origin is what makes per-deck `localStorage` collisions possible (below).

## Deck anatomy (same skeleton in all 5 decks)

- Lines 1–6: minified artifact-export head shim (`<title>` on line 2, *after* `</head>`; line 2 is per-deck) plus font links. **Leave it alone** — browsers tolerate it, and `index.html` deliberately uses a proper `<head>` instead. Don't "fix" either to match the other.
- Main `<style>` from line 7: its first **36,573 chars are byte-identical across all decks** (theme `:root` + core CSS), then per-deck CSS; L02–04 append an `upgrade:` CSS block. A shared `MOBILE RESPONSIVE` block is appended at the end of the main `<style>` in every deck (`index.html` has its own smaller one) — keep the 5 deck copies identical, and keep phone tap targets ≥44px / inputs ≥16px there. `index.html` copies the core `:root` palette from L04 (light + dark values) — mirror theme-variable changes there.
- Body: `header.bar` (brand, Home → `../index.html`, `#xpchip`, `#prog`), `main#deck` with `section.slide[data-s][aria-label]`, `aside#notes`, `nav` (`#prev`/`#next`/`#chips`/`#count`/`#notesbtn`). Containers `#roadmap`, `#bd-g`, `#wr-list` (and `#jn` in L02–04) are filled by JS.
- One `<script>` IIFE at the end: `qs`/`qsa` → `ICONS` → XP CORE → DECK NAVIGATION → helper(s) → one immediately-invoked widget IIFE per slide → quiz/boss → BADGES → WRAP-UP → TEACHER NOTES → `journey(...)` (L02–04 only) → `setCur(0);`. Exceptions in placement: `mcq` is early in L04 but after navigation in L02/L03; in L02/L03 the UPGRADE FX block (and the `scene()`/`routeScene()` *calls*) sits after TEACHER NOTES, in L04 before the widgets. Function declarations hoist, but scene calls and FX init run in place — put new `scene()` calls in the trailing upgrade section in L02/L03.
- Several lines are thousands of chars long on one line (teacher-notes map, boss-quiz `mcq(...)` calls). Edit exact substrings; don't rewrap or reformat whole files.

## Coupling that breaks silently

- **`data-s`**: `0` = Title + Roadmap. `SESS` ids (chips + roadmap cards) = real sessions/parts: L00 `1–6`, L01 `7–12`, L02–04 `1–4`. The final quiz/boss/badges/wrap-up group is **not** in `SESS` — its slides use L00 `7` / L01 `13` / L02–04 `5`, matched by a separately hard-coded Quiz chip literal in DECK NAVIGATION. New session/part ⇒ add a `SESS` entry; don't add the final group to `SESS`.
- **Teacher notes** map `N` is keyed by the **exact** slide `aria-label` (`N[label] = [minutes, "text"]`). Renaming a label without updating `N` silently falls back to a generic 5-minute note.
- **Widget ids**: load-time IIFEs run in script order and use unguarded `qs('#id')` lookups. A missing/renamed id throws and kills the rest of the script including `setCur(0)` — frozen deck, all later widgets dead. Every queried id must exist in markup or be JS-created first (`bd-*` badges, L00's on-demand `#sg-again`). `scene(id, steps)` (L02–04) expects `#id` containing `.stg`, `.cap`, `.sdots` and `[data-sc="back|next|replay"]` buttons.
- **Icons**: every `data-ic="name"`, `ic('name')`, and `routeScene` node icon name must exist in `ICONS`, or it renders empty.
- **Badges triple-sync** (all decks): `award('<id>', pts, label)` ↔ `B` entry `['<id>','Label',pts]` in the BADGES section ↔ (L02–04) the `journey([...])` id list for that part. `B`'s pts must equal the `award()` pts — badge total and level thresholds (`LV`, plus `LVN` in the L02–04 upgrade FX) are computed from them. Missing from `B`, the badge/XP-total never shows; missing from `journey`, the part never marks complete. Repeated `award()` calls with the same id are deduped by `BCS.done` (existing decks group several widgets under one badge, e.g. L02 `cc` ×3) — don't create duplicate `B` entries for those.
- **`localStorage` keys are per-lecture and must stay unique** (one origin on Pages/`http.server` ⇒ duplicates share XP/progress): L00 `bcs-xp`, `bcs-week1`, `bcs-typing`, `bcs-race`; L01 `bcs2-xp`, `bcs2-wrap`; L02 `l2-xp`, `l2-wrap`; L03 `l3-xp`, `l3-wrap`; L04 `l4-xp`, `l4-wrap`. Don't rename existing keys (wipes student progress). New lectures: next number (`l5-xp`, `l5-wrap`, …).
- **`mcq(root, items, need, onPass, doneText)`** exists only in L02–04; L00/L01 quizzes are older inline code. Item shape: `[question, [options], correctIndex, why, optionalRawHtmlPrompt]`. `onPass` runs only when score ≥ `need`; `doneText` shows on the finish screen either way.

## Duplication — the main trap

- **No generator or shared assets**: core CSS/JS is copy-pasted into every deck. A fix to shared behaviour (navigation, XP, icons, theme) must be hand-applied to all 5 decks (and the `index.html` palette if theme vars change).
- **New lecture**: copy `lectures/lecture-04-presentations.html` → `lectures/lecture-NN-<slug>.html` (lowercase-hyphen, no spaces — decks were renamed to URL slugs at deploy). Then grep the copy for `l4-` and `Lecture 04` and fix everything: `<title>` (line 2), header brand, storage keys, `SESS` + Quiz-chip/`PART_C` data-s literals, `B`/`LV`/`LVN`, widget ids, teacher-notes `N`. Keep the `0 / parts / 5-final` data-s convention unless you update all of those together.
- **Adding a slide to an existing deck** means wiring all of: `section.slide` (unique `aria-label`, correct `data-s`), its widget IIFE + any `#id` it queries (or scene markup), `award()` id + matching `B` entry (pts in sync) + `journey` entry in L02–04, a teacher-notes `N` entry, a wrap-up list item if it's a checklist skill, and the slide count in the deck's `index.html` card meta.
- **Publishing a new lecture** also means: move its card from the coming-soon grid into Available (live `<a class="lec">`, relative href, accurate slide/session meta), update the hard-coded hero counts (`05 ready` / `11 coming soon`), and update the README journey-table row (link + **Ready**) plus its "Lectures 00–04 ready" mentions.

## Content conventions

- Audience: complete-beginner HSC science student, Windows laptop, Microsoft Office where available else Google Docs/Sheets/Slides. Simple English; name both Office and Google equivalents where relevant.
- Every slide is interactive ("something to click, type or try") and awards XP via `award(id, pts, label)` once per badge id. Teacher notes carry per-slide minute budgets for the 60-minute session shape in `README.md`.
