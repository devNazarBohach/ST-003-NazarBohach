---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-10-05T15:28:38.488099+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "4ebce726-27ef-45e0-8d7c-cc41967a1d0b"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "04.D4 Design"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "HackLock design: system overview, design decisions, links to diagrams and pinout."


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
tags: [7ds, design, hacklock]


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-10-05 18:28"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-12-03 23:40"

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

# D4 – Design

The design artifacts live in the team repository and, for the system-thinking and behaviour diagrams, in the class EA model (SSOT, R1). This page gives the overview and links.

- [PIN check – before and after](./01.PinCheck-BeforeAfter/index.md): UML activity diagrams of both variants from Sparx EA, compared as two model versions in LemonTree.
- [Interactive demo: why timing leaks matter](./02.LaptopDemo/index.md): self-contained, offline HTML page — set a password on a fictional laptop login and watch a simulated timing attack recover it (or fail against the constant-time fix).

## System overview

```mermaid
flowchart LR
  K[4x4 keypad] -->|PIN + #| E[ESP32<br/>firmware]
  L[Laptop<br/>attack.py] <-->|USB serial<br/>TRY 1234 / OK, NO| E
  E --> S[SG90 servo<br/>opens lid]
  E --> G[Green LED<br/>granted]
  E --> R[Red LED<br/>denied]
  E --> B[Buzzer]
```

## Design decisions

| Element | Design | Why |
|---|---|---|
| PIN check, learning firmware | compares digit by digit, exits at the first wrong digit, adds `LEAK_US` = 1500 µs per correct digit | makes the leak visible over a noisy USB serial link |
| PIN check, hardened firmware | constant-time comparison of all digits; the whole attempt padded to `RESP_US` = 8000 µs | the response time no longer depends on the input |
| Length check | input must be exactly 4 digits, checked before the comparison | "137999" must not pass; the length is chosen by the attacker, so checking it leaks nothing |
| Protocol | text lines: `TRY 1234` → `OK` / `NO` (with actuation), `PROBE 1234` (measure only), `MODE VULN` / `MODE SAFE`, `RESET`; every answer also prints `RESULT <OK/NO> <µs>` | same protocol for the board (serial) and the emulator (TCP); `PROBE` keeps the servo out of the measurement |
| Variant switch | one sketch, runtime flag `vulnerable` (keypad `A`/`B`, serial `MODE VULN`/`MODE SAFE`); boots in the learning variant | the only difference between the variants is the PIN check; live demo without re-flashing |
| Enrollment | keypad `C` + 4 digits + `#` sets a new code in RAM; `RESET` restores `1379` | the audience chooses the secret, so the demo cannot be faked |
| Outputs | servo, LEDs and buzzer are non-blocking; `OK`/`NO` printed before any actuation | the answer time contains only the PIN check |
| Mechanics | one servo opens a lid | simple before clever (P12) |

## Detailed design (links)

| Artifact | Where |
|---|---|
| Use cases, components, deployment, firmware classes, lock state machine, attack sequences (EA images) | team repo, branch `feature/template`: [`sdlc/03-Design/architecture-diagram.md`](https://github.com/shot0071/brake-password/tree/feature/template/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/03-Design/architecture-diagram.md) |
| 3D model of the device, lid and servo physics, simulated attack | team repo, branch `gh-pages` (3D web viewer) |
| Pinout | team repo [`docs/WIRING.md`](https://github.com/shot0071/brake-password/blob/main/docs/WIRING.md) |
| Firmware | team repo [`firmware/hacklock/hacklock.ino`](https://github.com/shot0071/brake-password/blob/main/firmware/hacklock/hacklock.ino) |
| Enclosure | team repo, branch `feature/template`: `hardware/enclosure/*.scad`, part models in `hardware/parts/` |
| Causal loops, before/after activity diagrams | class EA model, branch `ST003-hacklock-timing`; see [Systems thinking](../03.D3-Analysis/02.SystemsThinking-TimingLeak/index.md) and [before/after](./01.PinCheck-BeforeAfter/index.md) |
| Presentation dashboard | team repo [`tools/show/README.md`](https://github.com/shot0071/brake-password/blob/main/tools/show/README.md) |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../index.md)
