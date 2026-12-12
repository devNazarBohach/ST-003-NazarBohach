---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:37.981132+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "3108aca5-44ae-4001-b645-6d4219be6edf"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "final presentation"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Outline of the HackLock final presentation (10-12 min)."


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
tags: [sthdf, presentation, hacklock]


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

# 🎬 Final Presentation

*Osnova (10–12 min). Slajdy: 3D prezentácia tímu, celá verzia (18 slajdov), prezentované v decembri 2026, odkaz a spustenie na stránke [Pitch](../pitch-presentation/index.md). Demo naživo na skutočnej doske.*

## 🔖 Stav projektu
- See [Project Outcomes](../project-outcomes/index.md) (single source of the current status).

## 🧩 Výstupy podľa SDLC / V-modelu
1. Business požiadavky – scope and success criteria S1–S4
2. Top Level Architecture – system picture
3. Solution Architecture – one sketch, two variants, one protocol
4. Analysis – context (D3), why ESP32, why `LEAK_US`; causal loops R1 from the EA model ([Systems thinking](../../projects/7ds/03.D3-Analysis/02.SystemsThinking-TimingLeak/index.md))
5. Design – pinout; PIN check before/after as EA activity diagrams and the LemonTree diff ([before/after](../../projects/7ds/04.D4-Design/01.PinCheck-BeforeAfter/index.md))
6. Implementation – firmware, emulator, attack tool
7. Verification & Testing – T1–T10, emulator vs. real board
8. Operation – live demo; rebuild test by someone outside the team not done (T9)

## 🏆 Finálny produkt
- Live demo: attack succeeds on learning, fails on hardened
- Plot from the real board (`measurements/board-leak.png`, run of 16 Nov; metadata per R2)
- Repository and photos (links in [Project Outcomes](../project-outcomes/index.md)); live demo instead of a video

## 🧭 Porovnanie s Project Summary
- Planned vs. delivered table from [Project Outcomes](../project-outcomes/index.md)
- Lessons learned: 3 best and 3 bad practices from [D7](../../projects/7ds/07.D7-LessonLearned/index.md)

## ⏱️ Časovanie
- 10–12 minút prezentácia + Q&A

| Min | Slides | Part |
|---|---|---|
| 0:00–0:30 | 1 | title, team |
| 0:30–2:30 | 2–4 | business: who HackLock is for, why, how it reaches classrooms |
| 2:30–2:50 | 5 | plan |
| 2:50–6:20 | 6–9 | two wrong PINs with different times, where the PIN is checked, byte-by-byte compare, the fix |
| 6:20–7:50 | 10–11 | the same bug in real systems (Xbox 360, Keyczar, OpenID) and related attacks |
| 7:50–10:50 | 12–14 | HackLock live: the box, correct and wrong PIN, attack in mode `A` finds the PIN, in mode `B` it fails |
| 10:50–12:10 | 15–16 | measured on the real board, honest limits |
| 12:10–12:55 | 17–18 | team, sources |
| after | – | Q&A |

## Navigácia
- [↩️ Späť](../index.md)
