---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.001316+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "7738cee1-846b-4d95-aed7-8440e0e33c9b"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "pitch presentation"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Outline of the HackLock pitch (5-7 min)."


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
tags: [sthdf, pitch, hacklock]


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

# 🎤 Pitch Presentation

*Osnova pitchu (5–7 min). Slajdy: 3D prezentácia v tímovom repozitári, [tools/web3d/site](https://github.com/shot0071/brake-password/tree/main/tools/web3d/site) (spustenie: `python -m http.server -d tools/web3d/site 8000`, potom `http://localhost:8000/#/talk`).*

## 1. Problém
One early `return` in a PIN or password check leaks the secret through timing. It is invisible in the code and students usually never see it happen.

## 2. Riešenie
HackLock: a keypad lock you can break with a stopwatch – and then fix. Learning firmware leaks, hardened firmware does not; a laptop tool shows the difference live.

## 3. Hodnota
- Teachers get a 10-minute hands-on demo of a real vulnerability class.
- Students learn to *measure* a security claim, not only read about it.
- The kit costs about €25–30 and can be rebuilt from the repository.

## 4. Biznis model
Hypothesis: open-source kit + paid workshops / ready-made kits for schools and security meetups.

## 5. Tím
- Nazar Bohach (ST003) – firmware & security
- Mykola Malesh (ST028) – fabrication & enclosure
- Viktor Hutsuliak (ST005) – documentation, 7Ds, diagrams & 3D web viewer

## 6. Call to action
Feedback on the demo scenario; FabLab time for the enclosure; classmates to try the rebuild test.

## 🛠️ Štruktúra pitchu (slajdy)
Pitch path of the team deck (12 slides, about 6:50), presented in December 2026:
1. **HackLock** – what it is, the same bug in Xbox 360 (2007) and Google Keyczar (2009)
2. **Who it is for** – secondary schools, universities, self-learners and communities, companies
3. **Why HackLock** – today vs. with HackLock, a proposed 45-minute lesson
4. **How it reaches classrooms** – open project, kit (parts about 25–30 €), workshop
5. **Two tries, two NOs** – `0000` and `1000` are both wrong, but `1000` answers about 1 ms later (measured on the board)
6. **Where the PIN is checked** – keypad → ESP32 → chip → four bytes in memory
7. **It happened outside school** – timeline 2003–2024
8. **This is HackLock** – the box in 3D, modes `A` and `B`
9. **Try it** – wrong PIN → red LED, right PIN → the lid opens
10. **40 tries instead of 10 000** – the attack finds the PIN in mode `A`, fails in mode `B`
11. **Team and what next** – roles, a kit for school labs
12. **Sources**

## ⏱️ Časovanie
- 5–7 min + 2–3 min Q&A

## 📊 Podklady
- 12 slides, live demo on the board with the offline dashboard; backup: the simulation built into the slides

## Navigácia
- [↩️ Späť](../index.md)
