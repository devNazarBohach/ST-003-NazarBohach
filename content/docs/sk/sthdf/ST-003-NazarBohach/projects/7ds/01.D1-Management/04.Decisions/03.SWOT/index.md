---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.741768+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "0b34dc0e-1bfc-455c-b6aa-6d6e7d15f3ec"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "03.SWOT"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "SWOT analysis of the HackLock project."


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
tags: [7ds, swot, hacklock]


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

# SWOT

| | Helpful | Harmful |
|---|---|---|
| **Internal** | **Strengths**<br/>• Firmware, emulator and attack tool work end-to-end, on the emulator **and on the real ESP32** (PIN recovered in 601 attempts)<br/>• Live demo without re-flashing (runtime switch, offline dashboard)<br/>• Security background in the team (side channels)<br/>• Cheap, common parts<br/>• One clear story: show → measure → fix | **Weaknesses**<br/>• Work is split over two branches: firmware and tools on `main`, course template, EA diagrams, enclosure and 3D viewer on `feature/template` – not merged yet<br/>• Board measurement not yet stored with full metadata (R2)<br/>• Enclosure designed (OpenSCAD) but not printed yet<br/>• Documentation was spread over several places (fixed by the SSOT rules) |
| **External** | **Opportunities**<br/>• Reusable teaching kit for other courses (security, embedded)<br/>• KNIFE article can be reused by future students<br/>• Stretch goal: attack detection with a small ML model | **Threats**<br/>• ~~Parts arrive late~~ (arrived)<br/>• Physical side effects (servo) disturb timing – handled with `PROBE`<br/>• Presentation dates not fixed yet<br/>• Exam period in December–January reduces available time |

## What we do with it

- **Use strengths against threats:** the emulator and the recorded run let us present the full story even if the board fails in the classroom.
- **Fix weaknesses:** Git workflow with PRs and weekly commits from each member (R5, P11); measurement runs on the real board get their own dated folders (R2).

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../../index.md)
