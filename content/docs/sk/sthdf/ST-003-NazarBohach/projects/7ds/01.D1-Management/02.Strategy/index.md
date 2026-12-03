---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.627639+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "f63e3f45-b95c-4d28-ae0e-e9c848c8b283"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "02.Strategy"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Strategy of HackLock (simulator first, show-measure-fix, one switch) and the KNIFE articles we apply."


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
tags: [7ds, strategy, knife, hacklock]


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

# Strategy

## Three strategic choices

1. **Simulator first, hardware second.** Firmware, emulator and the attack tool were built before the parts arrived (Wokwi + Python emulator). This removes the biggest waiting time from the project (principle P18, lead time).
2. **One story: show → measure → fix.** Every output (code, plot, demo, slides) serves this story (P13). Anything that does not serve it waits for later.
3. **Same hardware, same tool, one switch.** Both firmware variants are one sketch. Since 23 Nov the variant is a runtime switch (keypad `A` / `B`, serial `MODE VULN` / `MODE SAFE`), so a live demo shows the leak and the fix on the same board without re-flashing. Both are measured with the same script, so the only difference in the results is the PIN check itself.

## KNIFE articles we use and where

| KNIFE | Used for | Where in our docs |
|---|---|---|
| [K000101 – Cynefin](https://knifes.systemthinking.sk/en/knifes/K000101-CYNEFIN_Framework/) | probe–sense–respond for the noisy timing measurement | Principles P5 |
| [K000103 – Context Aware Approach](https://knifes.systemthinking.sk/en/knifes/K000103-CAA_IN_SDLC/) | context before technology, V-model | Principles P1–P3, [D3](../../03.D3-Analysis/index.md) |
| [K000106 – SSOT and TSSOT](https://knifes.systemthinking.sk/en/knifes/K000106-SSOTandTSSOT/) | one source for each artifact, trusted measurements | Principles P6–P7, Rules R1–R2 |
| [K000107 – Taxonomy and Ontology](https://knifes.systemthinking.sk/en/knifes/K000107_TaxonomyAndOntology/) | glossary, APV (asset–perspective–view) | Principles P8, P17; Rules R3; [D2](../../02.D2-Motivation/01.StakeholderAnalysis/index.md) |
| [K000104 – KERNARO / AI in SDLC](https://knifes.systemthinking.sk/en/knifes/K000104-SPARX_AI_KERNARO_IN_SDLC/) | AI as a catalyst on top of our SSOT | Principles P9 |
| [K000108 – QRM](https://knifes.systemthinking.sk/en/knifes/K000108-QRM/) | lead time as the main metric | Principles P18, [Measures](../04.Decisions/05.Measures/index.md) |
| [K000109 – ESCO, SFIA, CAA](https://knifes.systemthinking.sk/en/knifes/K000109-ESCO-SFIA-CAA/) | roles described by skills | Principles P19 |
| [K000110 – Time Travel in SDLC](https://knifes.systemthinking.sk/en/knifes/K000110-Time-Travel-SDLC/) and [K000002 – Git workflow for EA models](https://knifes.systemthinking.sk/en/knifes/K000002-git-workflow-for-ea-models/) | branch → PR → merge, tags | Principles P16, Rules R5 |
| K000031 – Document-as-Code | docs in Git next to the code | Principles P10 |
| Systems thinking (causal loops), modelled in Sparx EA | why the leak is a reinforcing loop and why only a structural fix helps | [Systems thinking](../../03.D3-Analysis/02.SystemsThinking-TimingLeak/index.md), [PIN check before/after](../../04.D4-Design/01.PinCheck-BeforeAfter/index.md) |

My own contribution: [K003001 – Timing side channel](../../../../../../knifes/K003001-timing-side-channel/index.md).

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
