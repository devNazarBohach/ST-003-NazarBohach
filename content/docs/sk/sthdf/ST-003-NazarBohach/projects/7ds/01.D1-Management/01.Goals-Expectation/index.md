---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.609088+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "df4b51f5-9efe-4515-9f96-07af9f586de4"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "01.Goals Expectation"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "HackLock goal (show, measure, fix a timing leak), success criteria S1-S4, stretch goal and my personal goals."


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
tags: [7ds, goals, hacklock]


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

# Goals & Expectations

## Project goal

Build **HackLock**, an educational ESP32 keypad lock that tells one story in three steps:

1. **Show** a timing side-channel leak in the learning firmware (early-exit PIN check).
2. **Measure** it with a laptop tool and recover the PIN much faster than brute force.
3. **Fix** it with the hardened firmware (constant-time check, fixed response time) and show that the same tool now fails.

The project is a teaching aid, not a security product (see [D3 – Analysis](../../03.D3-Analysis/index.md)).

## Success criteria

The single source of the success criteria is the team repository [`docs/scope.md`](https://github.com/shot0071/brake-password/blob/main/docs/scope.md). In short:

| # | Criterion | How we check it (see [Measures](../04.Decisions/05.Measures/index.md)) |
|---|---|---|
| S1 | The leak is measurable and repeatable on the learning firmware | response time grows with each correct leading digit |
| S2 | The tool recovers a 4-digit PIN far faster than brute force | number of attempts vs. 10 000 |
| S3 | On the hardened firmware the leak is gone and the tool fails | response time does not depend on the prefix |
| S4 | Someone outside the team can rebuild the kit from the repository | rebuild test before the final presentation |

## Stretch goal (grade A)

A small model that tells human PIN entry from automated probing (timing between attempts) and reacts to it. Only if S1–S4 are done first (principle P12, simple before clever).

## My personal goals

- Turn a side-channel concept I know from theory into a working physical demo.
- Practise structured work (7Ds, V-model, SSOT) instead of "coding until it works".
- Write a KNIFE article that a classmate can follow without asking me.

## Expectations from the team

- Everyone pushes at least one meaningful commit per week (P11).
- Decisions are written down in the repository, not only said in a call (P1).

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
