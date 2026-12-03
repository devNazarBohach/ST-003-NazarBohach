---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.581090+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "abfe71de-1287-444f-90a3-ddce4baf5439"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "07.TroubleShooting"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Problems met in HackLock and their solutions."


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
tags: [7ds, troubleshooting, hacklock]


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

# TroubleShooting

| Problem | Cause | Solution |
|---|---|---|
| The first attempts after opening the serial port are lost | opening the port resets the ESP32 | wait ~2 s after opening (the tool does this) |
| Keys land in the wrong place | row/column order of the keypad module is reversed | swap the two groups of four wires, or edit `rowPins` / `colPins` (see team repo `docs/WIRING.md`) |
| ESP32 resets when the servo moves | brown-out from servo current | separate 5 V supply for the servo, grounds connected |
| `recover` finds a wrong PIN on the learning firmware | too few samples for the noise | raise `--samples`, or raise `LEAK_US` in firmware and emulator together |
| Why must `137999` be rejected separately? | the comparison looks only at the first 4 digits | the firmware checks the length first; the length is chosen by the attacker, so this check leaks nothing |
| The full match (4 correct digits) takes ~39 ms in both variants | the servo and LEDs move on `OK` and disturb the serial timing | measure with `PROBE`, which never actuates (since 3 Dec) |
| Only one tool can talk to the board | a serial port can be opened by one program at a time | close the Arduino Serial Monitor, `monitor.py`, `live.py` before `attack.py` or the dashboard |
| `.qea` file is ~130 bytes after cloning the class model | Git LFS missing, only the pointer was checked out | `git lfs install`, then `git lfs pull` |
| `git push` asks for a password | GitHub no longer accepts account passwords over HTTPS | use a Personal Access Token (PAT) or SSH key |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
