---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.751284+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "c243883b-6789-4b9b-b2de-b06238bda3b0"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "04.Risks"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "HackLock risk register R-1 to R-8 with likelihood, impact, mitigation and owner role."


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
tags: [7ds, risks, hacklock]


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

# Risks

Updated 3 Dec 2026. The main risks are first listed in the team repository [`docs/scope.md`](https://github.com/shot0071/brake-password/blob/main/docs/scope.md); this register adds likelihood, impact and the owner role. Owners are roles; who holds each role is in the team README (R1).

| # | Risk | Likelihood | Impact | Mitigation | Owner role |
|---|---|---|---|---|---|
| R-1 | Parts arrive late or are faulty | ~~medium~~ closed | high | parts arrived; board works since 16 Nov | fabrication & enclosure |
| R-2 | Timing difference disappears in USB serial noise on the real board | ~~medium~~ low | high | `LEAK_US` amplification; median over many samples; probe–sense–respond cycles (P5). On the board each correct digit stood out by 1.1–1.9 ms (16 Nov) | firmware & security |
| R-3 | Servo causes brown-out resets of the ESP32 | medium | medium | separate 5 V supply with shared GND (see team repo `docs/WIRING.md`) | fabrication & enclosure |
| R-4 | Uneven work in the team, one person carries the project | medium | high | issues with owners, PR reviews, at least one commit per week per member (P11, R5) | documentation & 7Ds |
| R-5 | Docs and code drift apart (wrong pins, prices, names) | high | medium | SSOT register R1, glossary R3, Definition of Done R6 | everyone |
| R-6 | Live demo fails in the classroom | low | high | offline dashboard (no Wi-Fi needed), runtime switch (no re-flash), the simulation built into the presentation slides as backup | firmware & security |
| R-9 | Physical side effects (servo, LEDs) distort the timing | ~~medium~~ low | medium | measure with `PROBE` (no actuation); actuation only on `TRY` (since 3 Dec) | firmware & security |
| R-7 | Not enough time before presentations (exam period) | medium | medium | roadmap with weekly scope; stretch goal only after S1–S4 | documentation & 7Ds |
| R-8 | Project is misread as an attack tool | low | medium | clear scope: only our own device, teaching purpose | everyone |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../../index.md)
