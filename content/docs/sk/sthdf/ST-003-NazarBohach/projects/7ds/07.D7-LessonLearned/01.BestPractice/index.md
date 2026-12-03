---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.528064+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "45d02da6-8b80-4d15-aee3-b02de81372c7"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "01.BestPractice"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "What worked in HackLock and why."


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
tags: [7ds, best-practice, hacklock]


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

# Best Practice

| # | Practice | Why it worked | Principle |
|---|---|---|---|
| B1 | Simulator first (Wokwi + Python emulator), hardware second | firmware and attack tool were finished before the parts; no waiting | P18 |
| B2 | One sketch with a variant switch, since 23 Nov at runtime | both variants always share the same pins, protocol and timing code; leak and fix are shown on one board without re-flashing | P13 |
| B3 | Same text protocol `TRY 1234` for the board and the emulator | one attack tool for both targets | P12 |
| B4 | Artificial `LEAK_US` delay in the learning firmware | the leak is visible in seconds even over a noisy USB link | P2 |
| B5 | Writing the context (D3) before choosing technology | the ESP32 vs. Nano decision took minutes | P2 |
| B6 | SSOT register with owners as roles | names change, roles stay; one place to update | P6 |
| B7 | Separate measuring (`PROBE`) from acting (`TRY` moves the servo) | the servo no longer adds ~30 ms to a full match | P13 |
| B8 | Two versions of the EA model (before / after) instead of one picture | LemonTree shows exactly what the fix changed; the history is the explanation | P16 |
| B9 | Let the audience set the PIN (enrollment) | nobody can say the attack knew the code in advance | P13 |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
