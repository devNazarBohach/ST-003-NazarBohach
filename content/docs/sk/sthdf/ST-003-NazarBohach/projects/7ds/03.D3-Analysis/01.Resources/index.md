---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.590588+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "a3d70ce2-9607-4cf4-b7d5-38aef9604dfe"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "01.Resources"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Resources for HackLock: repositories, tools, libraries, course links, background papers."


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
tags: [7ds, resources, hacklock]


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

# Resources

## Project resources

| Resource | Link |
|---|---|
| Team repository | [shot0071/brake-password](https://github.com/shot0071/brake-password) |
| Wokwi simulation | [wokwi.com/projects/476424977323738113](https://wokwi.com/projects/476424977323738113) |
| Wiring and pinout (SSOT) | team repo [`docs/WIRING.md`](https://github.com/shot0071/brake-password/blob/main/docs/WIRING.md) |
| How to run emulator, attack and plot | team repo [`docs/USAGE.md`](https://github.com/shot0071/brake-password/blob/main/docs/USAGE.md) |
| Board measurement (16 Nov) | team repo [`measurements/RESULTS.md`](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md) |
| Presentation dashboard | team repo [`tools/show/README.md`](https://github.com/shot0071/brake-password/blob/main/tools/show/README.md) |
| EA model (class model repository) | [ea_model_sthdf_2026-2027](https://github.com/06-STH-Projects/ea_model_sthdf_2026-2027), branch `ST003-hacklock-timing` |

## Tools and libraries

| Tool | Use |
|---|---|
| Arduino IDE + ESP32 core (Espressif) | build and flash the firmware |
| Libraries `Keypad`, `ESP32Servo` | keypad scanning, servo control |
| Python 3, `pyserial`, `matplotlib` | attack and measurement tool, plots |
| Wokwi | simulation before the hardware |
| FabLab / SmartLab (3D printer, laser cutter) | enclosure |
| Sparx Enterprise Architect | modelling: causal loops, activity diagrams (class model `.qea`) |
| LemonTree (LieberLieber) | diff and merge of EA model versions in Git |
| Git LFS | the class model `.qea` file is stored in LFS |

## Course resources

| Resource | Link |
|---|---|
| Class portal | [sthdf.systemthinking.sk](https://sthdf.systemthinking.sk) |
| KNIFE knowledge base | [knifes.systemthinking.sk](https://knifes.systemthinking.sk) |
| 7Ds book | [leanpub.com/7D](https://leanpub.com/7D) |
| Last year's projects (inspiration) | [sthdf-2025.systemthinking.sk](https://sthdf-2025.systemthinking.sk/) |

## Background on the topic

- P. Kocher, *Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems*, CRYPTO 1996 – the original timing-attack paper.
- Constant-time comparison as used in cryptographic libraries (e.g. `CRYPTO_memcmp` in OpenSSL, `hmac.compare_digest` in Python).

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
