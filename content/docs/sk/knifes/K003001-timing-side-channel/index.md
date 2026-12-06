---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-03T20:28:26.708994+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript
id: "K003001"

# Unikátne UUID – generuje skript
guid: "2b1296e2-9d4d-4f23-93d8-267934e503cd"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "knife"

# Názov zápisu – dopĺňa používateľ
title: "K003001 – Timing side channel: measuring and fixing an early-exit PIN check"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "How an early-exit PIN comparison leaks the PIN through response time, how to measure it and how to fix it with a constant-time check. Example: HackLock (ESP32)."


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Nazar Bohach"

# Zoznam autorov – generuje skript
authors:
  - "Nazar Bohach"


# 🗂 CLASSIFICATION ---------------------------------------------------

# Nadradená kategória – môže doplniť používateľ
category: "IT Security / Embedded"

# Typ dokumentu (guide, case, tutorial...) – používateľ (voliteľné)
type: "tutorial"

# Priorita (low/medium/high) – voliteľné
priority: "medium"

# Tagy – odporúča sa 2–6 tagov.
# Typy tagov:
#   - rámce: knife, 7ds, sdlc, q12
#   - účel: tutorial, guide, pattern, case-study
#   - téma: git, backup, ai, communication
#   - úroveň: beginner, intermediate, advanced
tags: [knife, security, side-channel, embedded, tutorial, hacklock]


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-12-03 21:28"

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

# K003001 – Timing side channel: measuring and fixing an early-exit PIN check

> KNIFE – Knowledge In Friendly Examples · Series: Systemic Thinking in IT & Digital Fabrication · Level: beginner – intermediate
> Example project: HackLock (`PRJ_711_ST003_ST005_ST028`), team repository [shot0071/brake-password](https://github.com/shot0071/brake-password)

## 🎯 Čo rieši (účel, cieľ)

Most people check a PIN, password or token like this:

```c
for (int i = 0; i < 4; i++)
    if (input[i] != secret[i]) return false;   // stop at the first wrong digit
return true;
```

The code is correct: it accepts the right PIN and rejects every wrong one. But it is **not secure**: a wrong first digit returns almost immediately, a correct first digit takes a little longer. The response time tells an attacker how many leading digits were right. This is a **timing side channel**.

It is a classic bug (Kocher, 1996) and it still appears in password checks, API token checks and MAC verification. It is hard to see in a code review and impossible to see in a functional test. This KNIFE shows how to **make it visible, measure it and fix it**.

## 🧩 Ako to rieši (princíp)

**The leak.** With an early-exit comparison, the response time grows with the number of correct leading digits. The attacker does not need to guess the whole PIN at once: they try `0xxx … 9xxx`, keep the slowest first digit, then repeat for the second digit, and so on.

| Attack | Attempts for a 4-digit PIN |
|---|---|
| Brute force | up to 10 000 |
| Digit by digit from timing | 4 positions × 10 digits (× samples per try to beat the noise) |

**The fix** has two parts:

1. **Constant-time comparison** – always look at every digit and never branch on the secret:

   ```c
   uint8_t diff = 0;
   for (int i = 0; i < 4; i++) diff |= input[i] ^ secret[i];
   return diff == 0;
   ```

2. **Fixed response time** – pad the whole attempt (check + reaction) to the same duration, so nothing around the comparison leaks either.

Check the **input length first**: the length is chosen by the attacker, not secret, so this check leaks nothing; without it `137999` would pass a check that only looks at four digits.

## 🧪 Ako to použiť (aplikácia)

**Checklist for any secret comparison** (PIN, password, token, MAC):

- [ ] No `return` / `break` inside the loop that depends on the secret.
- [ ] Use the library function where one exists (`hmac.compare_digest` in Python, `CRYPTO_memcmp` in OpenSSL).
- [ ] The total response time does not depend on the input (pad it, or make every path do the same work).
- [ ] Length is checked before the comparison.
- [ ] You **measured** it: response time vs. number of correct leading characters is flat.

**Lab with HackLock** (no hardware needed – the emulator has the same timing as the firmware):

```bash
# terminal 1
cd tools/emulator && python emulator.py --mode vulnerable
# terminal 2
cd tools/attack && python attack.py --target tcp:127.0.0.1:5555 recover --length 4
# restart terminal 1 with --mode hardened, run the same attack again
```

With a real ESP32 use `--target serial:COM3:115200` (Windows; your COM number may differ) or `--target serial:/dev/ttyUSB0:115200`. On the board you do not restart anything: press `A` (learning) or `B` (hardened) on the keypad, or send `MODE VULN` / `MODE SAFE`.

**No hardware, no terminal:** try the same idea on a fictional laptop login, fully in the browser (offline, no real system touched) — [interactive demo](../../sthdf/ST-003-NazarBohach/projects/7ds/04.D4-Design/02.LaptopDemo/index.md).

## ⚡ Rýchly návod (Top)

```mermaid
flowchart LR
  A[Learning firmware<br/>early exit] -->|measure| B[Staircase:<br/>+1.5 ms per correct digit]
  B -->|recover| C[PIN found<br/>in 601 attempts]
  C -->|fix| D[Hardened firmware<br/>constant time + fixed duration]
  D -->|measure again| E[Flat line:<br/>attack fails]
```

**Results from the HackLock emulator** (median response time, 25 samples per prefix, `LEAK_US` = 1500 µs, `RESP_US` = 8000 µs):

| Correct leading digits | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Learning firmware | 47 µs | 1 613 µs | 3 161 µs | 4 653 µs | 6 147 µs |
| Hardened firmware | 8 199 µs | 8 209 µs | 8 149 µs | 8 163 µs | 8 221 µs |

- Learning: `recover` found `1379` in 601 attempts; each correct digit stood out by about 1.5 ms.
- Hardened: the same attack guessed `1405` (wrong); the "best" digit was only 3–66 µs ahead of the second – noise.

**Results from the real ESP32** (16 Nov 2026, USB serial, median response time, 20 samples per prefix):

| Correct leading digits | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Learning firmware | 2 921 µs | 4 066 µs | 5 928 µs | 7 062 µs |
| Hardened firmware | 10 788 µs | 10 793 µs | 10 377 µs | 10 345 µs |

- Learning: `recover` (15 samples per candidate) found `1379` in 601 attempts and `TRY 1379` answered `OK`; digits 1–3 stood out by 1.15, 1.86 and 1.38 ms.
- Hardened: flat within ≈ 450 µs, no staircase. The ~2.4 ms above `RESP_US` is the USB round trip, the same in both variants.
- The full match (4 digits) is left out: on that run it took ~39 ms in **both** variants because the servo moved. It is a physical side effect, not the leak – which is why the firmware now has a measure-only `PROBE` command.

Plot and raw data: team repo [`measurements/`](https://github.com/shot0071/brake-password/tree/main/measurements) and `RESULTS.md`.

## 📜 Detailný článok

### 1. Why the leak is amplified in the teaching version

On an ESP32 one extra comparison costs well under a microsecond. Over a USB serial link the jitter of a single answer is far larger, so the natural leak would need a huge number of samples. The learning firmware therefore adds an artificial delay `LEAK_US` per correct digit. This is honest as long as it is said openly: it **models** a slow check (e.g. hashing per character, or a slow external memory) and makes the effect visible in seconds. An experiment worth doing: lower `LEAK_US` step by step and see where the leak disappears in the noise (Cynefin probe → sense → respond, KNIFE K000101).

### 2. Measure what the attacker sees

There are two different times:

- **check time** – measured on the device around the comparison (`micros()`); useful for debugging, the attacker never sees it;
- **response time** – measured on the attacker's laptop from sending `TRY 1234` to receiving `OK`/`NO`; this is what leaks.

Always evaluate the fix on the **response time**.

### 3. Use the median, not the mean

Single answers have outliers (USB scheduling, OS). The median of 15–25 samples per candidate is robust; the mean is pulled by outliers.

### 4. One switch between the variants

Build both variants from one source with one switch and measure them with the same tool on the same hardware. In HackLock the switch is a runtime flag (keypad `A`/`B`), so the leak and the fix are shown on one board in one minute, without re-flashing. Then the only difference in the results is the comparison itself (principle: show → measure → fix).

### 5. Keep measuring separate from acting

A device that moves a servo, lights an LED or writes to flash after a correct answer adds that time to the measurement. Measure with a command that only checks and reports (`PROBE` in HackLock) and actuate only on the real attempt (`TRY`).

### 6. See it as a loop (systems thinking)

The attack is a **reinforcing loop**: response time → information leaked → correct digits known → the next guess is measurable too. That is why the search collapses from 10ⁿ to about 10·n. Turning a parameter down (smaller `LEAK_US`) only slows the loop; the fix has to cut a link of the loop (time no longer depends on the input). In HackLock this is modelled in Sparx Enterprise Architect as a causal loop diagram, and the fix as a second model version compared in LemonTree – see the [Systems thinking page](../../sthdf/ST-003-NazarBohach/projects/7ds/03.D3-Analysis/02.SystemsThinking-TimingLeak/index.md).

### 7. Make the result trusted (TSSOT, KNIFE K000106)

A plot counts only if anyone can regenerate it. Store together: raw CSV, the commit of the script, the firmware variant and its commit (or tag), `LEAK_US` / `RESP_US`, date, setup (board or emulator) and the number of samples.

## 💡 Tipy a poznámky

- The serial port open resets the ESP32: wait about 2 s before the first attempt.
- Pad the **whole** attempt to a fixed time in the hardened version; a constant-time compare followed by a variable-time reaction can still leak.
- `RESP_US` must be longer than the worst-case check time, otherwise the padding does not hide anything.
- Lockout after N wrong attempts is a good extra defence, but it does not replace constant time.
- Only test devices you own. HackLock attacks only its own firmware.

## ✅ Hodnota / Zhrnutie

- An early-exit comparison is functionally correct and still insecure.
- The leak turns a 10 000-try brute force into a digit-by-digit search.
- The fix: constant-time comparison + fixed response time + length check first.
- A security claim counts only when it is measured – and the measurement counts only when it can be regenerated.

**Related KNIFE:** [K000110 – Time Travel in SDLC](https://knifes.systemthinking.sk/en/knifes/K000110-Time-Travel-SDLC/) · [K000101 – Cynefin](https://knifes.systemthinking.sk/en/knifes/K000101-CYNEFIN_Framework/) · [K000103 – Context Aware Approach](https://knifes.systemthinking.sk/en/knifes/K000103-CAA_IN_SDLC/) · [K000106 – SSOT and TSSOT](https://knifes.systemthinking.sk/en/knifes/K000106-SSOTandTSSOT/)

**References:** P. Kocher, *Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems*, CRYPTO 1996 · Python documentation of `hmac.compare_digest`.

<!-- body:start -->

<!-- nav:knifes -->
> [⬅ KNIFES – Prehľad](../knifes_overview/KNIFE_Overview_Blog.md) • [Zoznam](../knifes_overview/KNIFE_Overview_List.md) • [Detaily](../knifes_overview/KNIFE_Overview_Details.md)
---
