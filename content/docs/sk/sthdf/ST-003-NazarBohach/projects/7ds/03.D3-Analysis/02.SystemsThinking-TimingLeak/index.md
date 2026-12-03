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
guid: "37e342c6-21d6-4c1e-8a1a-11dd1a737dd9"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Systems thinking - timing leak (causal loops)"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Causal loop diagram of the HackLock timing side channel, modelled in Sparx EA: reinforcing attack loop R1 and the constant-time fix as a structural intervention."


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
tags: [7ds, knife, analysis, systems-thinking, enterprise-architect, hacklock]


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

# Systems thinking: the timing leak as causal loops

**Tool:** Sparx Enterprise Architect (course model `model/2026-sthdf-git.qea`) · **Versioning:** Git + LemonTree · **KNIFE:** K000002, K000106, K000110

## Where the model lives (SSOT)

The diagram on this page is a *view*. The source is the EA model, following KNIFE K000106 (one source of truth):

| What | Where |
|---|---|
| Repository | [ea_model_sthdf_2026-2027](https://github.com/06-STH-Projects/ea_model_sthdf_2026-2027), branch `ST003-hacklock-timing` |
| Package | `2026-2027-sthdf-git / ST-003-NazarBohach / 7Ds-HackLock` `/ 03.D3-Analysis / 01.Domain Analysis` |
| Diagram | `HackLock - causal loops: timing leak, attack vs defense` |
| Evidence | [measurements/RESULTS.md](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md) in the team repo |

If the picture and the model disagree, the model wins. Re-export the image from EA after every change (`Diagram > Save as Image`).

> The team already has EA images of the attack (sequence and activity diagrams, state machine) on team branch `feature/template`, `sdlc/03-Design`. This package adds what they do not show: the causal loops and the before/after comparison as two model versions. Which model is the single source for all diagrams is still open – see SSOT finding 17 in [Rules](../../01.D1-Management/04.Decisions/02.Rules/index.md).

![Causal loop diagram of the HackLock timing leak](./img/hacklock-causal-loops.png)

## How to read it

Each arrow is a cause. `+` means both sides move in the same direction, `−` means the opposite direction.

| Link | Polarity | Why |
|---|---|---|
| Early-exit compare → response time grows with correct digits | + | the loop stops at the first wrong digit, and every correct digit adds `LEAK_US` |
| Response time → timing info leaked per attempt | + | a longer answer tells the attacker that more digits are right |
| Timing info → correct digits known to attacker | + | the attacker keeps the digit with the slowest answer |
| Correct digits known → response time (next guess) | + | with a correct prefix, the next guess runs one step further, so the next digit is visible too |
| Correct digits known → remaining search space | − | every confirmed digit removes a factor of 10 |
| Remaining search space → time to find the PIN | + | fewer candidates, less time |
| **Constant-time compare + RESP_US → response time grows** | **−** | the comparison never exits early, and every answer is padded to the same time |
| **Constant-time compare + RESP_US → timing info leaked** | **−** | equal times carry no information |

## R1: the attack loop (reinforcing)

`response time → info leaked → digits known → response time` is a **reinforcing loop**. Each digit the attacker confirms makes the next one measurable. That is why the search drops from `10^n` guesses to about `10·n` (each guess repeated to average out noise). On our board the loop recovered PIN `1379` with 20 samples per candidate.

| Correct prefix | Vulnerable (µs, median) | Hardened (µs, median) |
|---:|---:|---:|
| 0 | 2 921 | 10 788 |
| 1 | 4 066 | 10 793 |
| 2 | 5 928 | 10 377 |
| 3 | 7 062 | 10 345 |

Source: [RESULTS.md](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md). The full-match row (4 digits) is left out on purpose, because the servo and the `OK` path add time that is not part of the leak.

## Where to intervene (leverage point)

- **Changing a parameter does not fix it.** A smaller `LEAK_US` only makes each step smaller. The loop stays, and the attacker just needs more samples.
- **Changing the structure fixes it.** The hardened firmware cuts the link *correct digits → response time*. Without that link R1 cannot run, and the measured times become flat (≈ 10.4–10.8 ms).

## How this diagram was made

1. Own package `ST-003-NazarBohach` in the course parent model, on own branch `ST003-hacklock-timing` (KNIFE K000002: one package, one owner).
2. Commit 1 = analysis of the vulnerable design (attack loop R1 only).
3. Commit 2 = the fix (green element and the two `−` links).
4. The difference between the two commits is shown with LemonTree, see [PIN check before/after](../../04.D4-Design/01.PinCheck-BeforeAfter/index.md).

---
**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
