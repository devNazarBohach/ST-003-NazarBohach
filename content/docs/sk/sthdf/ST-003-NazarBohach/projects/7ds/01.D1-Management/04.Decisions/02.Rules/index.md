---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.728453+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "09eaba3b-7d91-40ae-8179-bd3fc44cb87c"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "02.Rules"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Concrete HackLock team rules: SSOT register, trusted measurements (TSSOT), glossary, change rules, Git workflow, Definition of Done, SSOT checks of 26 Oct and 23 Nov 2026."


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Nazar Bohach"

# Zoznam autorov – generuje skript
authors:
  - "Nazar Bohach"
  - "Mykola Malesh"
  - "Viktor Hutsuliak"


# 🗂 CLASSIFICATION ---------------------------------------------------

# Nadradená kategória – môže doplniť používateľ
category: ""

# Typ dokumentu (guide, case, tutorial...) – používateľ (voliteľné)
type: ""

# Priorita (low/medium/high) – voliteľné
priority: ""

# Tagy – odporúča sa 2–6 tagov.
# Typy tagov:
#   - rámce: knife, 7ds, sdlc, q12
#   - účel: tutorial, guide, pattern, case-study
#   - téma: git, backup, ai, communication
#   - úroveň: beginner, intermediate, advanced
tags: [7ds, knife, rules, ssot, git, hacklock]


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-10-05 18:28"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-12-03 22:00"

# Stav dokumentu – default "backlog"
status: "in-progress"

# Viditeľnosť – default "public"
privacy: "public"


# ⚖ INTELLECTUAL PROPERTY -------------------------------------------

# Držiteľ práv k obsahu – dopĺňa skript
rights_holder_content: "Nazar Bohach"

# Systémový vlastník práv
rights_holder_system: "CAA / KNIFE / LetItGrow"

# Licencia
license: "CC-BY-NC-SA-4.0"

# Disclaimer
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."

# Copyright
copyright: "© 2026 Nazar Bohach"


# 🔗 ORIGIN / PROVENANCE ---------------------------------------------

# Repozitár pôvodu
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: ""

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

# Systém pôvodu (CAA/KNIFE/STHDF…)
origin_system: "CAA"

# Pôvodný autor
origin_author: "Roman Kazicka"

# Importovaný zdroj
origin_imported_from: ""

# Dátum importu
origin_import_date: ""


# 🧱 RESERVED ---------------------------------------------------------

fm_reserved1: ""
fm_reserved2: ""
---

<!-- SDLC_INSTANCE_ID: ST-003-NazarBohach -->

# Rules

Concrete rules that put the [Principles](../01.Principles/index.md) into practice, mainly KNIFE [K000106 – SSOT and TSSOT](https://knifes.systemthinking.sk/en/knifes/K000106-SSOTandTSSOT/). Proposed on 26 Oct 2026; to be confirmed by the team.

Owners are given as **roles**. Who holds each role is written only in the Team section of the team README, so names are not repeated here.

## R1 – Where each thing lives (SSOT register)

The six SSOT questions (owner, master, how it is fed, how it is verified, who uses it, what happens on change), answered for each item:

| Item | Master: the only place it is edited | Owner | Verified by | Used by | On change |
|---|---|---|---|---|---|
| Scope and success criteria | team repo `docs/scope.md` | documentation & 7Ds | team review | Project Summary, presentations | edit there; other documents only link |
| Firmware: learning and hardened | team repo `firmware/hacklock/hacklock.ino` (one sketch; variant switched at runtime since 23 Nov) | firmware & security | run in Wokwi, then on the board | Wokwi project, measurements | commit to the repo first, then copy into Wokwi |
| Wokwi project | not a master: a copy of the sketch from the repo | firmware & security | sketch in Wokwi matches the repo | demo, teammates without hardware | never edited only in Wokwi |
| Diagrams of the system (causal loops, PIN check before/after) | class EA model repository, branch `ST003-hacklock-timing`, package `ST-003-NazarBohach` | firmware & security | opened in Enterprise Architect; versions compared in LemonTree | 7Ds pages D3, D4, slides | change the model, then re-export the images; never edit the PNG |
| Wiring and pinout | team repo `docs/WIRING.md` | fabrication & enclosure | the board works with this wiring | firmware pin constants, README | change the pinout here and in the sketch in the same commit |
| Parts list and prices | team repo README → Hardware (later `hardware/`) | fabrication & enclosure | parts actually bought | scope, presentations | other documents link; prices are not repeated |
| Measurements: raw data, scripts, plots | team repo `measurements/` | firmware & security | the plot regenerates from the raw data (R2) | report, presentations | a new run gets a new dated folder; old runs stay |
| Team members, roles, PRJ number | team repo README → Team | documentation & 7Ds | confirmed by the teacher | Project Summary, About Me | edit there; other documents link |
| Glossary | this page, R3 | documentation & 7Ds | team review | code, README, docs, slides | change here first, then rename in code and docs |
| My deliverables (About Me, Knowledge Contribution, Reflexia) | this repository | me | – | course dashboard | – |

Team repository: [shot0071/brake-password](https://github.com/shot0071/brake-password)

## R2 – When a measurement counts (TSSOT)

A result is used in docs or presentations only if its dated folder in `measurements/` contains:

- raw data as CSV, one row per attempt;
- the commit of the script that collected the data and drew the plot;
- the firmware variant and its commit, with the values of `LEAK_US` and `RESP_US` used;
- the date, the setup (board or Wokwi) and the number of attempts;
- the plot, generated by the script from the raw data. No screenshots without data.

## R3 – Glossary: one term for one thing

| Use this term | Instead of | Meaning |
|---|---|---|
| HackLock | brake-password | the project and the team repository (rename pending) |
| learning firmware | weak, vulnerable, leaky, unsafe | variant with `vulnerable = true` (keypad `A`, serial `MODE VULN`; the board boots in it): early exit at the first wrong digit plus an artificial delay per correct digit |
| hardened firmware | fixed, safe, secure | variant with `vulnerable = false` (keypad `B`, serial `MODE SAFE`): constant-time comparison plus a fixed total response duration |
| `PROBE` | measure, test | serial command that checks a PIN and reports its time **without** moving the servo or lighting the LEDs; used for all measurements |
| enrollment | new PIN, reset | keypad `C`: set a new code that lives only in RAM; serial `RESET` restores the default `1379` |
| attempt | try, guess | one PIN entry: digits ending with `#` on the keypad, or one serial line `TRY 1234` |
| response time | delay, timing | time measured **on the laptop** from sending a `TRY` line to receiving `OK` or `NO`; this is what the attack sees |
| check time | – | time measured **on the ESP32** with `micros()` around the PIN check; for debugging only, the attack never sees it |
| leak | – | the part of the response time that depends on how many leading digits were correct |
| `LEAK_US` | amplification | the artificial delay per correct digit in the learning firmware, in µs; its value lives only in the firmware |
| `RESP_US` | – | the fixed total response duration of the hardened firmware, in µs; its value lives only in the firmware |

## R4 – Change rules

- The real version of every file is the one in the repository. A file sent in a chat is only a draft.
- If a change makes another document wrong (a new pin, a new price, a renamed term), that document is fixed or flagged in the same commit.
- A firmware variant used for a measurement or a demo gets a git tag, for example `learning-v1` or `hardened-v1`, so results point to exact code.

## R5 – Git workflow

From KNIFE K000110 and K000002 (Principles, P16).

- `main` in the team repository is always working. Every change is made on a branch (`feat/…`, `fix/…`, `docs/…`, `data/…`) and merged through a Pull Request.
- Every Pull Request is reviewed by one other team member before the merge. Small PRs: one topic, reviewed within two days (P18).
- Commit messages follow Conventional Commits: `type(scope): what changed`, where type is `feat`, `fix`, `docs`, `data`, `refactor` or `chore`. The body says why, and names the KNIFE or rule it applies, e.g. `Refs: K000106 (R2)`.
- One logical change per commit. No "update", "fix stuff" or repeated identical messages.
- Generated files are never committed (`__pycache__/`, `*.pyc`, build output, editor files); `.gitignore` keeps them out.
- Firmware variants used for a measurement or a demo get tags (`learning-v1`, `hardened-v1`), see R4.
- Pushed history is not rewritten (no force-push on `main`).

## R6 – Definition of Done

A task is done only when all of these are true:

1. The code or document is merged to `main` through a reviewed Pull Request (R5).
2. Every document that the change makes wrong is updated in the same PR (R4, P10).
3. If the change affects timing: a new dated measurement run with full metadata exists (R2).
4. Terms follow the glossary (R3).
5. The weekly note in [Reportings](../../06.Reportings/index.md) mentions it.

## SSOT check – 26 Oct 2026

Comparison of the team repository with the rules above. Maturity on the K000106 scale (0–4): **level 2 – one source designated, other copies still exist**. Target for November: level 3 for firmware, parts list and team list; level 4 (trusted) for measurements.

| # | Finding | Fix | Owner |
|---|---|---|---|
| 1 | The budget appears three times with three values: README rows add up to about €12–19, the README total says about €25–30, the scope says about €15–20. | Agree on one figure; keep prices only in the README Hardware table; the scope links to it. | fabrication & enclosure |
| 2 | The README says an LED turns green on success; the sketch has only a red error LED. | Align the README with the sketch, or add a green LED to the design. | firmware & security |
| 3 | The README describes `python emulator.py` and `tools/emulator/README.md`, which do not exist; the folder holds only the Wokwi sketch. | Describe the Wokwi sketch as the current emulator, or add the script. | firmware & security |
| 4 | The README talks about a leak of a few microseconds but does not say that the learning firmware amplifies it to milliseconds with `LEAK_US`. | Explain the amplification and why it is needed over a serial link. | firmware & security |
| 5 | The same things have several names (see R3). | Use the glossary terms in code and docs. | everyone |
| 6 | The documentation & 7Ds role and the PRJ number are not filled in. | Assign the role; confirm the PRJ number and team with the teacher. | team |

## SSOT re-check – 23 Nov 2026

Second comparison of the team repository with R1–R6. Maturity on the K000106 scale (0–4): **still level 2**; firmware is at level 3 (one sketch, one place), measurements are not yet at level 4.

### Findings of 26 Oct

| # | Status | Note |
|---|---|---|
| 1 | open | Budget still appears with different values: README total ~€25–30, `docs/scope.md` ~€15–20, prices also in `docs/WIRING.md`. |
| 2 | ✅ closed | The sketch now has a green "granted" LED (GPIO 19). |
| 3 | partly closed | `tools/emulator/emulator.py` now exists; the README still points to a non-existing `tools/emulator/README.md` and shows a layout with `firmware/learning/` and `firmware/hardened/`. |
| 4 | open | The README still does not explain the `LEAK_US` amplification. |
| 5 | open | Glossary terms not yet used everywhere (e.g. "vulnerable" in file names). |
| 6 | ✅ closed | PRJ ID confirmed in the class evidence table: `PRJ_711_ST003_ST005_ST028` (ST003 Nazar Bohach, ST005 Viktor Hutsuliak, ST028 Mykola Malesh). |

### New findings

| # | Finding | Fix | Owner role |
|---|---|---|---|
| 7 | `__pycache__/*.pyc` files are committed and change with every run. | Add `.gitignore`; `git rm -r --cached` the folders (R5). | firmware & security |
| 8 | Measurements are overwritten in place, without metadata (script commit, firmware variant, `LEAK_US`, setup, samples). | Move the run to `measurements/2026-11-07-emulator/` with a `README.md` (R2). | firmware & security |
| 9 | The README promises MIT and CC-BY licences, but there are no licence files. | Add `LICENSE` and `LICENSE-DOCS`. | documentation & 7Ds |
| 10 | The branch `feature/template` (course template, diagrams) is not merged; it uses the placeholder `PRJ-000-HackLock`. | Rebase on `main`, rename the folder to `PRJ-711-HackLock`, merge through a PR. | documentation & 7Ds |
| 11 | The team table lists two members; Viktor Hutsuliak (ST005) is missing. | Add him and the PRJ ID to the README. | documentation & 7Ds |
| 12 | Repository name `brake-password` does not follow the course naming `PRJ-YYY-Name`. | Rename to `PRJ-711-HackLock` (owner of the repository). | team |
| 13 | No firmware tags yet (R4). | Tag `learning-v1` / `hardened-v1` on the commit used for measurements. | firmware & security |

## SSOT re-check – 3 Dec 2026

Third comparison, after the board measurement (16 Nov) and the runtime switch (23 Nov). Maturity: **level 2–3**. Firmware and diagrams have one source each (sketch, EA model); measurements are on the board now but still not trusted (level 4) because the metadata is missing.

| # | Status | Note |
|---|---|---|
| 1 | open | Budget: README ~€25–30, `docs/scope.md` ~€15–20, prices also in `docs/WIRING.md`. |
| 3 | open | README still shows `firmware/learning/` + `firmware/hardened/` and `tools/emulator/README.md`, which do not exist. |
| 4 | open | README still does not explain the `LEAK_US` amplification. |
| 7 | open | `__pycache__/*.pyc` still committed. |
| 8 | open, worse | The board run (16 Nov) is again stored in `measurements/` root next to the emulator files, without the script commit and firmware commit (R2). |
| 9 | open on `main` | no licence files on `main`; `LICENSE` and `LICENSE-DOCS` exist on `feature/template`. |
| 10 | partly closed | `feature/template` already uses `PRJ-711-HackLock` (renamed 31 Oct, `04ff72a`) and keeps up with `main` (merged 2 Dec). It holds the team 7Ds and SDLC pages, EA diagrams (31 Oct, `ffb4f45`), the breadboard photo and board plot (16 Nov, `242527e`), OpenSCAD enclosure and part models (`c852218`) and the 3D web viewer (2 Dec). Still not merged into `main`. |
| 11–12 | open | Viktor (ST005) not in the README team table on `main`; repository not renamed. |
| 13 | open | no tags; since 23 Nov the variant is a runtime switch, so a tag per measurement commit (e.g. `board-run-2026-11-16` on `7f00f63`) is enough. |
| 14 | new | README Quick start says “set `#define VULNERABLE 1`” – out of date since `461b130` (runtime switch). |
| 15 | new | `measurements/RESULTS.md` describes the setup with `#define VULNERABLE` – correct for that run, but it does not name the firmware commit, so a reader cannot tell. |
| 16 | new | Two long-lived branches: `main` shows only firmware and tools; most of the documentation, diagrams, enclosure and the 3D viewer live only on `feature/template` (18 commits). A reader of `main` does not see half of the team's work. Fix: merge `feature/template` through a PR. |
| 17 | new | Two sources for design diagrams: the team's EA images on `feature/template` (`sdlc/03-Design/img/`, source model not stated) and our package in the class EA model (`ST003-hacklock-timing`). Fix: agree on one model – ideally the team diagrams move into the class model package too – and state its location next to every exported image (R1). |

---
**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../../index.md)
