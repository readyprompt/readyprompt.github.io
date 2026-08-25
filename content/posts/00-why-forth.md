---
title: "Why Forth, on a chip with nothing on it"
num: 0
part: "Part 0 — The pitch"
date: 2026-08-25
summary: "What this series builds, why the board matters, and what already exists that I'm not going to rewrite."
draft: true
---

I learned computers by typing `POKE 53280,0` at a prompt that had no compiler
behind it. This is that instinct, thirty years later, except this time the
prompt compiles and I wrote it.

<!--more-->

## What this is

A Forth on a naked STM32F411. Nothing runs before my code — BOOT0 low, the
core fetches the initial stack pointer from `0x08000000` and the reset vector
four bytes later, and that vector is mine:

{{< code file="src/f411/kernel.S" lines="6-13" lang="armasm" title="Reset vector" >}}

Listings like that one are pulled out of the repo by line range at build time,
so they can't drift from the code. If a refactor breaks the range, the build
fails instead of publishing a stale listing.

## What already exists

Brad Rodriguez's *Moving Forth*, Jonesforth, eForth. The gap all three share:
none of them reaches a machine that reorders instructions, and none of them
reaches a collector or an optimizing backend.

## What you'll need to follow along

A WeAct STM32F411 Black Pill, a 3.3V USB-serial adapter, and a willingness to
read a datasheet.
