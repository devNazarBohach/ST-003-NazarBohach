---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.505394+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "77e410ab-5c0a-488f-a1bf-867f9c33374f"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "06.D6 Verification Testing"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "HackLock test plan T1-T9 with results on the emulator and the ESP32."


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
tags: [7ds, testing, v-model, hacklock]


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

# D6 – Verification & Testing

Each design level has its check (V-model, principle P3).

## Test plan and results

| # | Test | Level | Expected | Result (emulator) | Result (ESP32) |
|---|---|---|---|---|---|
| T1 | Correct PIN `1379` | unit | `OK`, servo opens, green LED | ✅ `OK` (servo/LED only on board) | ✅ 16 Nov: `TRY 1379 → OK` (end of `recover`) |
| T2 | Wrong PIN | unit | `NO`, red LED | ✅ | ✅ every wrong candidate in the 16 Nov run answered `NO` |
| T3 | Too long input `137999` | unit | `NO` (length check) | ✅ `NO` | not run on the board (the same length check runs in the same firmware) |
| T4 | Learning firmware: response time by number of correct leading digits | integration | grows by about 1.5 ms per digit | ✅ medians 47 µs, 1.61, 3.16, 4.65, 6.15 ms | ✅ 16 Nov: medians 2.92, 4.07, 5.93, 7.06 ms for 0–3 digits |
| T5 | `attack.py recover` on the learning firmware | system | recovers `1379` | ✅ 23 Nov: recovered `1379` in 601 attempts, margin ≈ 1.5 ms per digit | ✅ 16 Nov: recovered `1379` in 601 attempts, margins 1.15 / 1.86 / 1.38 ms for digits 1–3 |
| T6 | Hardened firmware: response time by prefix | integration | flat, within noise | ✅ medians 8.15–8.22 ms, no trend | ✅ 16 Nov: medians 10.35–10.79 ms, no trend |
| T7 | `attack.py recover` on the hardened firmware | system | fails to recover the PIN | ✅ 23 Nov: guessed `1405` → `NO`; margins 3–66 µs (noise) | ✅ Dec 2026: dashboard “Machine reveal” in hardened mode guessed a wrong PIN (`0390`) → `NO`; bars flat. Log file not stored |
| T8 | Keypad entry by a human | acceptance | same behaviour as over serial | n/a | ✅ 6 Dec: dashboard “Live keypad”, wrong PIN → `NO`, right PIN → `OK`, same `RESULT` line as over serial |
| T10 | Full match is not part of the leak | integration | with `PROBE`, 4 correct digits take about as long as 3 + `LEAK_US` | n/a | not re-measured. On 16 Nov the full match took ~39 ms in both variants because the servo moved; since 3 Dec the attack scans with `PROBE`, which does not move the servo |
| T9 | Rebuild test by someone outside the team | acceptance | kit works from the repository alone | not done | not done |

Emulator: T4 and T6 from the run of 7 Nov 2026 (25 samples per prefix); T1–T3, T5 and T7 re-run on 23 Nov 2026. ESP32: run of 16 Nov 2026 on `serial:COM3:115200`, 20 samples per prefix for `measure`, 15 per candidate for `recover`; data, logs and plot in team repo [`measurements/`](https://github.com/shot0071/brake-password/tree/main/measurements) with [`RESULTS.md`](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md). The board files still need the R2 metadata (firmware commit `7f00f63`, script commit) – SSOT finding 8.

## How results count

A result is used in docs or slides only if it meets the TSSOT rule R2 in [Rules](../01.D1-Management/04.Decisions/02.Rules/index.md): raw CSV, script commit, firmware variant and commit, `LEAK_US` / `RESP_US`, date, setup and number of samples.

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../index.md)
