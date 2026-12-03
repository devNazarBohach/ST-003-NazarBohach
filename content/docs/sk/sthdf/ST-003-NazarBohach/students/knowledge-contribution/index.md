---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:37.991866+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "0cc4acf3-8cda-46dc-afec-9fe8713f4e08"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "knowledge contribution"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "My knowledge contribution: KNIFE K003001 on timing side channels (summary and link)."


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
tags: [sthdf, knife, security]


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

# 📚 Knowledge Contribution

Toto deliverable je v systéme reprezentované ako **KNIFE**. Celý článok je tu:
**[K003001 – Timing side channel: measuring and fixing an early-exit PIN check](../../../../knifes/K003001-timing-side-channel/index.md)**

*(`K003001` je pracovné ID odvodené od ST003; finálne ID potvrdí vyučujúci.)*

## 🔖 Názov a stručný popis
- **Téma:** how a single early `return` in a PIN comparison leaks the PIN through response time, how to measure it, and how to fix it with a constant-time check.
- **Prečo je dôležitá:** the same bug appears in passwords, API tokens and MAC checks; it is invisible in code review unless you know what to look for.

## 🎯 Čo rieši (účel, cieľ)
Makes an invisible class of security bug visible and measurable, so a student can see it, reproduce it and fix it.

## 🧩 Ako to rieši (princíp)
If the check time depends on how many leading characters are correct, an attacker can guess one character at a time: 4 × 10 tries instead of 10 000. Constant-time comparison plus a fixed total response time removes the dependency.

## 🧪 Ako to použiť (aplikácia)
A checklist for any secret comparison and a step-by-step lab with the HackLock emulator or board – see the KNIFE.

## ⚡ Rýchly návod (Top)
On the board (or the emulator) in the learning variant `attack.py recover` finds the PIN → press `B` (hardened) → the same attack fails. On the real ESP32 the PIN `1379` was recovered in 601 attempts (16 Nov 2026).

## 📜 Detailný článok
In the KNIFE [K003001](../../../../knifes/K003001-timing-side-channel/index.md).

## 💡 Tipy a poznámky
Measure on the attacker's side; median, not mean; check the input length first; one switch between variants.

## ✅ Hodnota / Zhrnutie
A reusable, measured example of a timing side channel and its fix, tied to KNIFE K000103 (context) and K000106 (trusted measurements).

## 🗂️ Taxonómia KNIFE
- **Kategória:** IT Security / Embedded
- **Typ:** tutorial, case study
- **Tagy:** knife, security, side-channel, embedded, esp32, tutorial

## 🌍 Referencie
- P. Kocher, *Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems*, CRYPTO 1996
- Python `hmac.compare_digest` documentation
- HackLock team repository: [shot0071/brake-password](https://github.com/shot0071/brake-password)

## Navigácia
- [↩️ Späť](../index.md)
