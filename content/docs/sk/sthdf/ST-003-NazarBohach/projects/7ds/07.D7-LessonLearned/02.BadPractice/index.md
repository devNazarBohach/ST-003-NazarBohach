---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.537415+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "dbb627f2-75f6-4712-9665-29cadec7a7c8"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "02.BadPractice"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "What went wrong in HackLock and how we fixed it."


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
tags: [7ds, bad-practice, git, hacklock]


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

# Bad Practice

| # | What happened | Effect | Fix |
|---|---|---|---|
| X1 | `__pycache__/*.pyc` committed to the team repository | noise in every commit diff | `.gitignore`, remove from the index (R5) |
| X2 | The budget written in three places with three values | nobody knew the real figure | prices only in the README Hardware table (R1) |
| X3 | Measurement CSVs overwritten in place, without metadata | an old plot could not be traced to code | dated run folders with a README (R2) |
| X4 | The same commit message pushed three times in my repository ("Add authors …") | unreadable history | one logical change per commit, Conventional Commits (R5) |
| X5 | Template branch with diagrams left unmerged for weeks | work of a team member not visible on `main` | small PRs, review within two days (R5, P18) |
| X6 | README described folders and files that did not exist | readers followed wrong instructions | Definition of Done: docs updated in the same PR (R6) |
| X7 | The first board run measured the full match together with the servo move | the 4-digit point jumped to ~39 ms in both variants and looked like a leak | measure with `PROBE`; actuation only on `TRY` |
| X8 | Board results stored in `measurements/` root again, without commits of firmware and script | the run cannot be tied to exact code (repeat of X3) | dated folder + README for every run (R2), tag the firmware commit |
| X9 | Two long-lived branches (`main` for code, `feature/template` for docs, diagrams, enclosure, 3D viewer) and firmware commits straight to `main` | no review; half of the team's work is not visible on `main` | small branches merged through PRs within days (R5, P18) |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
