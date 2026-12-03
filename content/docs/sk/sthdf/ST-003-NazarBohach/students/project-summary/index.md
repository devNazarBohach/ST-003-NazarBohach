---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.020983+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "0fd6cede-05c0-401d-b9c1-ee030951ba38"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "project summary"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Project Summary of HackLock (PRJ_711_ST003_ST005_ST028): team, goal, solution, plan, risks."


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
tags: [sthdf, project-summary, hacklock]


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

# 📝 Project Summary

## 🔖 Identifikácia
## 1️⃣ Názov projektu
- **Názov projektu:** `PRJ_711_HackLock_ST003_ST005_ST028` (ID v evidencii triedy: `PRJ_711_ST003_ST005_ST028`)
- **Stručný popis:** HackLock is an educational ESP32 keypad lock that can be broken by a timing side-channel attack and then fixed. A laptop tool measures how long the lock takes to answer, recovers the PIN from timing alone on the learning firmware, and fails against the hardened, constant-time firmware.

## 2️⃣ Členovia tímu

| ST ID | Meno | Rola v tíme | Kompetencie |
|-------|------|-------------|-------------|
| ST003 | Nazar Bohach | Firmware & security | embedded C, side-channel analysis, Python tooling |
| ST028 | Mykola Malesh | Fabrication & enclosure | hardware assembly, FabLab (3D print / laser cut) |
| ST005 | Viktor Hutsuliak | Documentation & 7Ds *(to be confirmed in the team README)* | diagrams, course template, documentation |

The single source of the team list and roles is the team README (R1).

## 3️⃣ Motivácia tímu
- Timing side channels are common and invisible: one early `return` in a comparison can leak a secret. Students usually see them only on slides.
- Security of embedded devices is my academic focus; the project turns it into something people can touch and measure.
- The project is cheap (common parts), fits one semester and has a clear live demo.

## 4️⃣ Cieľ a pridaná hodnota projektu
- **Goal:** a rebuildable teaching kit that tells one story – show the leak, measure it, fix it.
- **Success:** (1) the leak is measurable and repeatable on the learning firmware; (2) the tool recovers a 4-digit PIN far faster than brute force; (3) on the hardened firmware the same tool fails; (4) someone outside the team rebuilds the kit from the repository. Single source: team repo `docs/scope.md`.

## 5️⃣ Popis riešenia
- **Hardware:** ESP32, 4×4 keypad, SG90 servo (opens a lid), green/red LED, buzzer, enclosure from FabLab.
- **Firmware:** one Arduino sketch with two variants, switched at runtime (keypad `A` learning / `B` hardened); the audience can set its own PIN (enrollment).
- **Tools:** Python attack and measurement tool over USB serial; desktop emulator with the same protocol; plot of response time vs. number of correct digits; offline presentation dashboard.
- **Models:** causal loop diagram and before/after activity diagrams in Sparx Enterprise Architect (class model), versions compared in LemonTree.
- **Method:** 7Ds, V-model, SSOT/TSSOT (KNIFE K000103, K000106).

## 6️⃣ Projektový plán
- Odhadovaný čas na prácu: _about 4–6 hours / week per member_
- Predpokladaný stav v čase prezentácie: _working prototype on real hardware + documentation_
- Hlavné míľniky (detail: [Plans & Milestones](../../projects/7ds/01.D1-Management/02.Plans-Milestones/index.md)):
  - [x] Príprava – topic, scope, principles, analysis
  - [x] Implementácia – firmware, emulator, attack tool, dashboard
  - [ ] Testovanie – ✅ measurement on the real ESP32 (16 Nov: PIN recovered in 601 attempts, hardened flat); ⏳ rebuild test
  - [ ] Prezentácia

### 📅 Míľniky a výstupy
- **Do januára dodáme:**
  - [ ] prototyp (hardware stand in an enclosure, both firmware variants)
  - [ ] prezentáciu (pitch + final, live demo)
  - [ ] dokumentáciu (README, wiring, usage, 7Ds, KNIFE, demo video)

## 7️⃣ Zákazník a hodnoty
- **Users:** teachers and students of security / embedded courses; workshop organisers.
- **Value:** a 10-minute hands-on demo of a real vulnerability class and its fix, for about €25–30 of parts.

## 8️⃣ Očakávané výstupy
- Dokumentácia: team README, `docs/WIRING.md`, `docs/USAGE.md`, 7Ds pages, KNIFE [K003001](../../../../knifes/K003001-timing-side-channel/index.md)
- Artefakty: hardware prototype, firmware (2 variants), emulator, attack tool, measurement data and plots, demo video

## 📚 Kontext
- KNIFE: K000101 Cynefin, K000103 CAA, K000106 SSOT/TSSOT, K000107 Taxonomy & Ontology, K000108 QRM, K000110 Time Travel in SDLC
- P. Kocher, *Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems*, 1996

## 🧭 Riziká a závislosti
- Risks: serial noise hiding the leak (retired after the board run), servo disturbing the timing (handled), uneven work in the team (open). Full register: [Risks](../../projects/7ds/01.D1-Management/04.Decisions/04.Risks/index.md).
- Dependencies: parts delivery, FabLab machine time, presentation dates.

## 9️⃣ Reflexia a ďalšie kroky
- I expect to learn how to take a security concept to a measured physical demo, and how to keep a small team's work in one trusted source.
- The kit could become a lab exercise for a security course; a stretch goal is detecting automated probing.

## Navigácia
- [↩️ Späť](../index.md)
