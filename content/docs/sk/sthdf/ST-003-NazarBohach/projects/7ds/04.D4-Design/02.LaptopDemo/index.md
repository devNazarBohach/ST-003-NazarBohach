---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-03T23:40:00+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "251eb661-a2b3-42ac-b719-f2fa0f9401b7"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Interactive demo: why timing leaks matter (fictional laptop login)"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Self-contained, offline HTML demo that lets a visitor set a password on a fictional \"Laptop X\" and watch a simulated timing attack recover it from a naive early-exit check, then fail against a constant-time check."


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
tags: [7ds, knife, design, timing-side-channel, demo, hacklock]


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-12-03 23:40"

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

# Interactive demo: why timing leaks matter (fictional laptop login)

**KNIFE:** [K003001 – Timing side channel](../../../../../../knifes/K003001-timing-side-channel/index.md) · **Project:** HackLock (ESP32 keypad lock)

## What this is

A single, self-contained, **offline** HTML page: set a password on a fictional device called
**"Laptop X"**, pick how its login checks it (naive early-exit vs. constant-time), then press
**Start attack** and watch a simulated timing attack recover the password one character at a
time from response time alone — or fail completely against the constant-time check. It is the
same idea as the HackLock ESP32 lock, illustrated on an everyday "laptop login" instead of a
4-digit keypad, for an audience that has not seen the physical board.

> **Honesty note.** "Laptop X" is invented for this page — no real product, logo, font or
> login screen is imitated. The page itself carries a permanent banner saying so: *"Simulation.
> No real system is attacked. Modern laptops use constant-time checks, attempt limits and
> hardware-backed secure storage, so this exact attack does not work on them."* Every response
> time on the page is generated with `Math.random()` against a small model, not measured from
> an actual string comparison — there is no code here that could target a real system.

The model's proportions (per-character cost vs. jitter) are **not invented**: they follow the
real board numbers in the team repository's
[`measurements/RESULTS.md`](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md),
the same source used by the [K003001 KNIFE](../../../../../../knifes/K003001-timing-side-channel/index.md)
and by the team's `gh-pages` 3D attack viewer — so this page does not contradict either.

## Open the demo

<a href="/assets/topics/ST003-HackLock-LaptopDemo/index.html" target="_blank" rel="noreferrer noopener">
  🔗 Open the interactive demo in a new tab
</a>

The same file also works completely offline by double-clicking it directly — no server, no
network connection needed.

![Timing attack in progress: the naive check's bars rise with every extra correct character, and the demo reveals "hack42" after 216 simulated attempts, instead of the 2.2 billion a brute force would need.](./img/laptop-demo-screenshot.png)

## What to look at

1. **Naive check, running** – 36 bars per position (one per candidate character), one clearly
   taller than the rest. That is the attack picking the slowest (= most likely correct)
   candidate, exactly like `tools/attack/attack.py recover` does against the real board.
2. **Constant-time check, running** – the bars stay within normal jitter, no clear winner, and
   the final guess is (almost always) wrong — because there is nothing left to measure.
3. **Attempts counter** – the naive attack needs about `36 · n` attempts (one scan per
   position), shown against the brute-force alternative, `36ⁿ`, spelled out in words too
   (e.g. "≈ 2.2 billion").
4. **The reinforcing loop panel** – the same causal-loop idea as the
   [systems-thinking page](../../03.D3-Analysis/02.SystemsThinking-TimingLeak/index.md) and the
   EA causal-loop diagram in [PIN check – before and after](../01.PinCheck-BeforeAfter/index.md),
   drawn here as a small inline SVG.

## Related

- [PIN check – before and after](../01.PinCheck-BeforeAfter/index.md) — the real EA activity
  diagrams and model history this demo illustrates in miniature.
- [K003001 – Timing side channel](../../../../../../knifes/K003001-timing-side-channel/index.md) —
  the full write-up, real board numbers, and the HackLock lab exercise.
- Team repository: [shot0071/brake-password](https://github.com/shot0071/brake-password),
  presentation dashboard [`tools/show/`](https://github.com/shot0071/brake-password/blob/main/tools/show/README.md).

---
**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
