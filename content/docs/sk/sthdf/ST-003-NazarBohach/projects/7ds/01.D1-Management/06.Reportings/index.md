---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.697837+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "55f6eab5-4ba1-4d7b-a6ba-c5fe32265def"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "06.Reportings"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Weekly status notes of HackLock (done / next / blockers)."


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
tags: [7ds, reporting, hacklock]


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

# Reportings

Short weekly status notes (principle P11). Newest first. Each note: done / next / blockers.

### Week of 30 Nov – 6 Dec 2026
- **Done:** enrollment, `PROBE` and the presentation dashboard; EA model of HackLock (causal loops, before/after) prepared for the class model repository; all 7Ds pages and the KNIFE updated with the board results.
- **Next:** push the EA branch and open the PR; repository cleanup (M5); enclosure files into `hardware/`.
- **Blockers:** documentation & 7Ds role still not written in the team README.

### Week of 23–29 Nov 2026
- **Done:** variant switch at runtime (no re-flash); Principles P16–P19, Rules R5–R6, SSOT re-check (drafts).
- **Next:** live demo tooling, model in EA.

### Week of 16–22 Nov 2026
- **Done:** board assembled on a breadboard; first measurement on the real ESP32 – PIN `1379` recovered in 601 attempts, hardened variant flat; live demo tool and keypad monitor.
- **Next:** demo without re-flashing.

### Week of 2–8 Nov 2026
- **Done:** emulator, attack tool, plot; first full show → measure → fix run on the emulator.
- **Next:** clean up measurements, start hardware.

### Week of 26 Oct – 1 Nov 2026
- **Done:** Principles and Rules, SSOT check of the team repository.
- **Next:** emulator and measurement tooling.

### Week of 19–25 Oct 2026
- **Done:** first Wokwi sketch, README and scope.
- **Next:** principles, analysis.

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
