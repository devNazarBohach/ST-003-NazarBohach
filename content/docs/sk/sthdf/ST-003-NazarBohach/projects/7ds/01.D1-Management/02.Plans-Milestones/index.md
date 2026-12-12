---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.618994+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "240b20f0-a68b-4f29-b94d-1eb10ad40e3e"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "02.Plans Milestones"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "HackLock milestones M1-M11 with dates, status and evidence (commits)."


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
tags: [7ds, plan, milestones, hacklock]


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

# Plans & Milestones

Status as of 3 Dec 2026. Evidence for each finished milestone is a commit in the team repository [shot0071/brake-password](https://github.com/shot0071/brake-password/commits/main).

| # | Milestone | Target | Status | Evidence |
|---|---|---|---|---|
| M1 | Topic, team and scope agreed | 28 Sep | ✅ done | team repo created; `docs/scope.md` |
| M2 | First firmware in Wokwi (learning + hardened in one sketch) | 19 Oct | ✅ done | commit `d7eb069` |
| M3 | Project README, scope, principles and rules | 26 Oct | ✅ done | team README; [Principles](../04.Decisions/01.Principles/index.md), [Rules](../04.Decisions/02.Rules/index.md) |
| M4 | Emulator, attack tool, first measurements and plot | 2 Nov | ✅ done | commits `a5eb910`, `ab8a8c3` |
| M5 | Repository cleanup: `.gitignore`, licences, README fixes, dated measurement folder, merge of the template branch | end of Nov → mid Dec | ⏳ open (late) | SSOT re-check of 3 Dec in [Rules](../04.Decisions/02.Rules/index.md) |
| M6 | Hardware assembled, firmware flashed on the real ESP32 | early Dec | ✅ done 16 Nov (breadboard) | team repo `8800e2a`, `7f00f63`; breadboard photo on `feature/template` (`242527e`) |
| M7 | Measurement on the real board (both variants) | early Dec | ✅ done 16 Nov | team repo `7f00f63`, [`measurements/RESULTS.md`](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md); metadata per R2 still incomplete |
| M7b | Live demo without re-flashing: runtime mode switch, enrollment, `PROBE`, presentation dashboard | early Dec | ✅ done 3 Dec | team repo `461b130`, `d413d17`, `1b7048e` |
| M8 | Enclosure made in FabLab | mid Dec | ✅ done – printed in FabLab, the kit is assembled in it; OpenSCAD models on `feature/template` (`c852218`) | `hardware/enclosure/` |
| M9 | Pitch (5–7 min) | date set by the teacher | ✅ presented, Dec 2026 | [Pitch](../../../../students/pitch-presentation/index.md) |
| M10 | Rebuild test by someone outside the team | before the final presentation | ⏳ open | notes in [D6](../../06.D6-Verification-Testing/index.md) |
| M12 | EA model of HackLock in the class model repository (own package, two versions, LemonTree diff) | early Dec | ⏳ prepared 3 Dec, waiting for push + PR | branch `ST003-hacklock-timing`, [Systems thinking](../../03.D3-Analysis/02.SystemsThinking-TimingLeak/index.md) |
| M11 | Final presentation (10–12 min), KNIFE, Reflexia | Dec / Jan (date set by the teacher) | ✅ presented, Dec 2026 | [Final presentation](../../../../students/final-presentation/index.md) |

Presentation dates are not fixed yet; the class notebook says they will be announced later.

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
