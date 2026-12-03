---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.666749+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "a3e1084f-3a51-4b8b-93a8-dce994dc0069"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "03.Plans Roadmaps"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Week-by-week roadmap of HackLock to the final presentation, by role."


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Nazar Bohach"

# Zoznam autorov – generuje skript
authors:
  - "Nazar Bohach"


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
tags: [7ds, roadmap, hacklock]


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

# Plans & Roadmaps

Week-by-week plan to the end of the semester, updated 3 Dec 2026 (finished weeks are struck through). Each week ends with a short note in [Reportings](../06.Reportings/index.md) (principle P11).

| Week | Focus | Firmware & security | Fabrication & enclosure | Documentation & 7Ds |
|---|---|---|---|---|
| ~~16 Nov~~ | ~~Real hardware~~ | ✅ both variants on the ESP32, board measurement | ✅ breadboard assembly | — |
| ~~30 Nov – 6 Dec~~ | Live demo, model | ✅ runtime switch, enrollment, dashboard; EA model + LemonTree diff (push + PR) | enclosure files into `hardware/` | 7Ds pages, KNIFE |
| 7–13 Dec | Clean repository, close the SSOT findings | `.gitignore`, remove `__pycache__`, dated measurement folder with metadata, tags | print the enclosure, one budget figure | merge the template branch, rename the repo to `PRJ-711-HackLock`, team table with Viktor |
| 14–20 Dec | Verify and present | hardened `recover` on the board (T7), rebuild test fixes | photos and short video for the docs | rebuild test, D6 report, pitch slides |
| Jan | Finish | stretch goal only if S1–S4 are done | — | final presentation, Reflexia |

Order of work follows the V-model in [Principles](../04.Decisions/01.Principles/index.md), P3: every step on the left side has its check on the right side.

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
