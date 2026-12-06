---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.496215+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "c96bd968-572f-4182-a41c-3b7fd6337333"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "05.D5 Implementation"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "What is implemented in HackLock and where in the team repository."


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
tags: [7ds, implementation, hacklock]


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

# D5 – Implementation

What is implemented and where (team repository [shot0071/brake-password](https://github.com/shot0071/brake-password)).

| Part | Path in the team repo | State |
|---|---|---|
| Firmware (both variants, runtime switch, enrollment, `PROBE`) | `firmware/hacklock/hacklock.ino` | ✅ Wokwi and the real ESP32 |
| Wokwi project files | `wokwi/diagram.json`, `wokwi/libraries.txt` | ✅ |
| Desktop emulator (same timing, TCP) | `tools/emulator/emulator.py` | ✅ |
| Attack / measurement tool (`recover`, `measure`) | `tools/attack/attack.py` | ✅ emulator and real board |
| Self-test of the whole experiment on the emulator | `tools/attack/selftest.py` | ✅ |
| Live timing view, read-only serial monitor | `tools/attack/live.py`, `tools/attack/monitor.py` | ✅ |
| Presentation dashboard (machine reveal, live keypad, human vs machine), offline | `tools/show/` | ✅ |
| Plot of the leak | `tools/attack/plot.py` → `measurements/` | ✅ |
| Wiring guide | `docs/WIRING.md` | ✅ |
| Usage guide | `docs/USAGE.md` | ✅ |
| Enclosure and part models (OpenSCAD) | `hardware/` on branch `feature/template` | ✅ designed and printed in FabLab; ⏳ merged into `main` |
| 3D web viewer (model, lid physics, simulated attack, short course) | branch `gh-pages` | ✅ 2 Dec |
| EA model (causal loops, activity diagrams) | class model repo, branch `ST003-hacklock-timing` | ✅ prepared, ⏳ PR |

## How to run it

The steps are in the team repo [`docs/USAGE.md`](https://github.com/shot0071/brake-password/blob/main/docs/USAGE.md) (single source). In short: on the board, run `attack.py --target serial:COM3:115200 recover --length 4` in the learning variant, press `B` (hardened) and run it again – it fails. Without hardware the same works with the emulator (`--mode vulnerable` / `--mode hardened`). For an audience: `tools/show/server.py`.

## Implementation notes

- On the ESP32 the timing is taken on the laptop (response time), not on the board (check time), because that is what an attacker sees (glossary, R3).
- The serial port open resets the ESP32; the tool waits 2 s before the first attempt.

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../index.md)
