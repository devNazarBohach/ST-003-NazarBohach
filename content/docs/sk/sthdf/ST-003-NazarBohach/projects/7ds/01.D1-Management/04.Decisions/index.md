---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.679805+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "91b0580c-0486-46b7-86f1-fdc413310187"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "04.Decisions"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Overview of HackLock decisions: principles, rules, SWOT, risks, measures and key decisions log."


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
tags: [7ds, decisions, hacklock]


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

# Decisions

| Page | Content |
|---|---|
| [Principles](./01.Principles/index.md) | P1–P19: how the team works, each taken from a KNIFE article |
| [Rules](./02.Rules/index.md) | R1–R6: SSOT register, trusted measurements, glossary, change rules, Git workflow, Definition of Done |
| [SWOT](./03.SWOT/index.md) | strengths, weaknesses, opportunities, threats |
| [Risks](./04.Risks/index.md) | risk register with mitigation and owner role |
| [Measures](./05.Measures/index.md) | how we measure success and progress |

## Key decisions so far

| Date | Decision | Why | Where |
|---|---|---|---|
| Sep 2026 | Topic HackLock: timing side channel on our own lock | cheap parts, clear demo, fits my security background | [D3](../../03.D3-Analysis/index.md) |
| Oct 2026 | ESP32 + Arduino framework | runs in Wokwi, 1 µs `micros()`, team knows it | [D3](../../03.D3-Analysis/index.md) |
| Oct 2026 | One sketch with a `VULNERABLE` switch instead of two separate firmwares | the only difference between variants is the PIN check | team repo `firmware/hacklock/hacklock.ino` |
| Oct 2026 | Artificial delay `LEAK_US` per correct digit | the natural leak (µs) is below the noise of the USB serial link | [Rules](./02.Rules/index.md), R3 |
| Nov 2026 | Emulator over TCP with the same `TRY` protocol | develop the attack tool before the parts arrive | team repo `tools/emulator/` |
| 23 Nov 2026 | Variant becomes a runtime switch (`A`/`B`, `MODE VULN`/`MODE SAFE`) instead of a compile-time `#define` | live demo of leak and fix on one board, no re-flash in front of the audience | team repo `461b130` |
| 3 Dec 2026 | Measure-only `PROBE` command; servo and LEDs only on `TRY` | the servo move added ~30 ms to a full match and disturbed the timing (prefix 4 in `RESULTS.md`) | team repo `1b7048e` |
| 3 Dec 2026 | Enrollment: the audience sets its own code (kept only in RAM) | proves the attack does not rely on a known default PIN | team repo `d413d17` |
| 3 Dec 2026 | Model the leak in the class EA model (own package, v1 before / v2 after, LemonTree diff) | course tools and KNIFE K000002 / K000110; the model is the source for our diagrams (SSOT) | [Systems thinking](../../03.D3-Analysis/02.SystemsThinking-TimingLeak/index.md) |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
