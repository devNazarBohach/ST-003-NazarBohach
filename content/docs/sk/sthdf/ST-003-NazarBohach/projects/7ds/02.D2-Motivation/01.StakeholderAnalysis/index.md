---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.600440+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "7bba22a5-a522-4d3a-b043-4b2059b03928"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "01.StakeholderAnalysis"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "HackLock stakeholders analysed with APV (asset, perspective, view) from KNIFE K000107."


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
tags: [7ds, stakeholders, apv, knife, hacklock]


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

# Stakeholder Analysis

Built with APV from KNIFE [K000107 – Taxonomy and Ontology](https://knifes.systemthinking.sk/en/knifes/K000107_TaxonomyAndOntology/) (principle P17): for each stakeholder we ask **what asset** they care about, **from which perspective**, and **what view** they need.

## Stakeholder map

| Stakeholder | Interest | Influence | Asset | Perspective | View they need |
|---|---|---|---|---|---|
| Teacher (course owner) | high | high | the whole project | assessment: method, results, documentation | Project Summary, 7Ds pages, final presentation |
| Team members | high | high | firmware, tools, enclosure, docs | delivery: what is done, what is next | team repo, issues, PRs, Reportings |
| Classmates | medium | low | the attack and the fix | learner: "how does the leak work?" | live demo, response-time plot, KNIFE article |
| Future students / teachers | medium | low | the kit | rebuilder: "can I repeat it?" | rebuild guide, wiring, parts list, usage |
| FabLab / SmartLab staff | low | medium | the enclosure | resources: machine time, materials | enclosure files, material list |
| Security community (secondary) | low | low | the concept | practitioner: constant-time comparison | KNIFE article, code |

## Engagement

| Group | How we keep them informed |
|---|---|
| High interest, high influence (teacher, team) | weekly commits and notes, questions raised at the lab session |
| High interest, low influence (classmates, future students) | demo, published repository, KNIFE article |
| Low interest, medium influence (FabLab) | ask early for machine time, bring ready files |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
