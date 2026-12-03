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
guid: "cfa57710-c3c1-40fd-82f9-554ac064f42d"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "How to - EA model in Git with LemonTree"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Own package in the course EA model, one branch per student, before/after commits and a LemonTree diff, following KNIFE K000002 and K000110."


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
tags: [7ds, knife, howto, git, enterprise-architect, lemontree]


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

# How to: own EA package in Git, before/after with LemonTree

A short procedure that we used for HackLock. It follows the README of the [course model repository](https://github.com/06-STH-Projects/ea_model_sthdf_2026-2027) and KNIFE K000002 (Git workflow for EA models) and K000110 (parallel modelling and version control for EA).

## 1. Get the model

```bash
git lfs install                      # once; the .qea file is stored in Git LFS
git clone https://github.com/06-STH-Projects/ea_model_sthdf_2026-2027.git ea-model
cd ea-model
git switch -c ST003-hacklock-timing               # own branch: ST0XX-name
```

## 2. Change only your own package

Open `model/2026-sthdf-git.qea` in Enterprise Architect. Work only inside your package (`ST-003-NazarBohach`). Save, and **close EA** before every commit, so the file is released.

## 3. One commit per meaningful state

```bash
git add model/2026-sthdf-git.qea
git commit -m "ST003: what changed"
```

For a before/after story, make the "before" commit first and the "after" commit second. The history itself is then the comparison.

## 4. Compare two versions in LemonTree

```bash
git show HEAD~1:model/2026-sthdf-git.qea | git lfs smudge > before.qea
git show HEAD:model/2026-sthdf-git.qea   | git lfs smudge > after.qea
```

(`git show` alone would give the small LFS pointer, `git lfs smudge` turns it into the real model.)

Open LemonTree Desktop, choose a **two-way diff**, put `before.qea` on the left and `after.qea` on the right, and filter on your package. Added elements, links and diagrams are marked. Take a screenshot for the documentation.

## 5. Push and open a Pull Request

```bash
git push -u origin ST003-hacklock-timing
```

Open a Pull Request on GitHub and fill in the template. **Never** merge a `.qea` in the GitHub web UI: if there is a conflict, resolve it locally in LemonTree with a three-way merge (parent / ours / theirs).

## Pitfalls we hit

| Problem | Cause | Fix |
|---|---|---|
| `.qea` is only ~130 bytes after clone | Git LFS is not installed, you have the pointer file | `git lfs install`, then `git lfs pull` |
| `git add` does nothing / file locked | EA still has the model open | save and close EA |
| Diagram images in docs are out of date | the picture was edited, not the model | change the model, re-export (`Diagram > Save as Image`) |

---
**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../../index.md)
