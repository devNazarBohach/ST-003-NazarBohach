---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.759171+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "aa243ce5-3c42-481d-939e-4702349c16de"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "05.Measures"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Product measures (S1-S4 with emulator values) and process measures (lead time, commits, SSOT findings)."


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
tags: [7ds, measures, qrm, hacklock]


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

# Measures

How we know whether the project works and whether our way of working works.

## Product measures (success criteria S1–S4)

| # | Measure | Target | Emulator (7 Nov) | ESP32 board (16 Nov) | Source |
|---|---|---|---|---|---|
| S1 | Median response time per number of correct leading digits (learning firmware) | grows by about `LEAK_US` per digit, clearly above the noise | 47 µs → 1 613 → 3 161 → 4 653 → 6 147 µs for 0–4 correct digits | 2 921 → 4 066 → 5 928 → 7 062 µs for 0–3 correct digits ✅ | team repo `measurements/` |
| S2 | Attempts needed to recover a 4-digit PIN | far below 10 000 (brute force) | 601 attempts (10 digits × 4 positions × 15 samples + 1 check) | 601 attempts, PIN `1379` recovered and verified with `TRY 1379 → OK` ✅ | `tools/attack/attack.py`, `measurements/run-recover.log` |
| S3 | Difference between the medians of the hardened firmware | within the noise; no trend with the prefix | 8 149–8 221 µs, no trend | 10 345–10 793 µs for 0–3 correct digits, no trend (spread ≈ 450 µs) ✅ | team repo `measurements/` |
| S4 | Rebuild test by a person outside the team | succeeds from the repository alone | – | not done yet ⏳ | [D6](../../../06.D6-Verification-Testing/index.md) |

The full match (4 correct digits) is left out of S1 and S3 on purpose: on the board it took ~39 ms in both variants because the servo moved, which is not part of the leak (see `measurements/RESULTS.md`; fixed since 3 Dec with `PROBE`). The board run is not yet stored in a dated folder with full metadata (R2), so it counts as level 3, not yet level 4 (trusted).

## Process measures

| Measure | Why (KNIFE) | Target |
|---|---|---|
| Lead time of an issue: opened → merged | K000108 QRM: waiting is the biggest waste | ≤ 7 days |
| Commits per member per week | P11: small steps, visible every week | ≥ 1 for each member |
| Open SSOT findings | K000106: one trusted source | 0 before the final presentation |
| Measurement runs with full metadata (R2) | K000106 TSSOT | 100 % of runs used in slides |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../../index.md)
