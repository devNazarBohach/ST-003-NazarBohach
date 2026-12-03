---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.572573+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "ca11469a-ad87-4939-8c12-26e5860faad6"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "06.HowTo"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Short how-tos: run the attack without hardware, trusted measurement run, good commit."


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
tags: [7ds, howto, git, hacklock]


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

# HowTo

## Run the whole story on the board

```bash
cd tools/attack
python attack.py --target serial:COM3:115200 recover --length 4   # learning variant (the board boots in it)
# press B on the keypad (or send MODE SAFE) and run the same command: the attack fails
cd ../show && python server.py --target serial:COM3:115200          # the same, as a dashboard for an audience
```

## EA model in Git with LemonTree

See [How to – EA model in Git with LemonTree](./01.EA-Model-Git-LemonTree/index.md).

## Run the whole story without hardware

See the team repo [`docs/USAGE.md`](https://github.com/shot0071/brake-password/blob/main/docs/USAGE.md) (single source). Short version:

```bash
cd tools/emulator && python emulator.py --mode vulnerable      # terminal 1
cd tools/attack   && python attack.py --target tcp:127.0.0.1:5555 recover --length 4   # terminal 2
# restart the emulator with --mode hardened and run the same command: the attack fails
```

## Make a trusted measurement run (R2)

```bash
mkdir measurements/$(date +%F)-emulator
python attack.py --target tcp:127.0.0.1:5555 measure --samples 25 --out ../../measurements/<run>/learning.csv
python plot.py ../../measurements/<run>/learning.csv ../../measurements/<run>/hardened.csv --out ../../measurements/<run>/leak.png
# write measurements/<run>/README.md: date, setup, firmware variant + commit, LEAK_US, RESP_US, samples, script commit
```

## Commit with a good message (R5)

```bash
git switch -c docs/wiring-update
git add docs/WIRING.md firmware/hacklock/hacklock.ino
git commit -m "fix(firmware): move servo to GPIO 18" -m "Pinout changed in WIRING.md in the same commit (R4). Refs: K000106"
git push -u origin docs/wiring-update      # then open a Pull Request
```

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
