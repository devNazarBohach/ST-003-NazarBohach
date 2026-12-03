---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-03T20:30:00+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "fd9e237c-04af-41cf-9bf5-b37bb9624e99"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "PIN check - before and after"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "UML activity diagrams of the vulnerable and the constant-time PIN check, modelled in Sparx EA and compared as two model versions in LemonTree."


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
tags: [7ds, knife, design, enterprise-architect, lemontree, hacklock]


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-12-03 21:30"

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

# PIN check: before and after (EA + LemonTree)

**Tool:** Sparx Enterprise Architect (UML activity diagrams) · **Diff:** LemonTree · **KNIFE:** K000110 (time travel in SDLC), K000002

## Source

| What | Where |
|---|---|
| Repository | [ea_model_sthdf_2026-2027](https://github.com/06-STH-Projects/ea_model_sthdf_2026-2027), branch `ST003-hacklock-timing` |
| Package | `2026-2027-sthdf-git / ST-003-NazarBohach / 7Ds-HackLock` `/ 04.D4-Design / 05.Solution Design` |
| Diagrams | `PIN check - BEFORE (early exit, leaks timing)`, `PIN check - AFTER (constant time)` |
| Code | [firmware/hacklock/hacklock.ino](https://github.com/shot0071/brake-password/blob/main/firmware/hacklock/hacklock.ino), functions `checkPin()` and `timedCheck()` |

> The team already has EA images of the attack (sequence and activity diagrams, state machine) on team branch `feature/template`, `sdlc/03-Design`. This package adds what they do not show: the causal loops and the before/after comparison as two model versions. Which model is the single source for all diagrams is still open – see SSOT finding 17 in [Rules](../../01.D1-Management/04.Decisions/02.Rules/index.md).

## Before: early exit

![Activity diagram of the vulnerable PIN check](./img/pin-check-before.png)

The loop returns `NO` at the first wrong digit and spends `LEAK_US` on every correct one. A wrong PIN therefore takes `t0 + k · LEAK_US`, where `k` is the number of correct leading digits. The answer time tells the attacker `k`.

## After: constant time

![Activity diagram of the hardened PIN check](./img/pin-check-after.png)

All four digits are always compared (`diff |= input[i] ^ secret[i]`, no `break`). Then the device waits until `RESP_US` (8 ms) has passed since the start. Every input takes the same work and the same total time.

## The change as model history (time travel)

The two versions are two commits of the same model file on branch `ST003-hacklock-timing`:

| Commit | Content |
|---|---|
| 1 `ST003: HackLock analysis - vulnerable PIN check (v1)` | packages, causal loop with R1, BEFORE diagram |
| 2 `ST003: HackLock fix - constant-time PIN check (v2)` | defense element + 2 links, hardened measurement note, AFTER diagram |

What commit 2 adds (nothing is removed or changed):

| Kind | Count |
|---|---:|
| Diagram | 1 (AFTER) |
| Class (defense variable) | 1 |
| Dependency `−` | 2 |
| Action / Decision / Start-End nodes | 10 |
| Control flows | 9 |
| Notes | 2 |

The LemonTree comparison of commit 1 and commit 2 shows exactly these additions, both in the model tree and on the causal loop diagram.

---
**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
