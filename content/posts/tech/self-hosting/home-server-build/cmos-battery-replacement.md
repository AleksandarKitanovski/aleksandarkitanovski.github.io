---
title: "Diagnosing and Replacing a Failing CMOS Battery"
date: 2026-12-09
weight: 2
tags:
  - server
  - hardware
  - diagnostics
  - repair
summary: A short explanation of what CMOS is, why it needs a battery, and finally a guide on diagnosing and replacing a failing battery.
draft: true
---

## What exactly is CMOS?

CMOS (Complementary Metal–Oxide–Semiconductor) is a type of manufacturing process used to build low-power microchips and sensors. But, in the context of PCs, CMOS usually refers to the memory on a motherboard that keeps your system clock and basic hardware/BIOS/UEFI settings when the PC is unplugged. To be able to store this data when the PC is unplugged a small battery is needed, since CMOS is volatile memory (i.e. it gets wiped out when there is no electricity).

## Diagnosing a failing battery

The explanation above is itself a hint: if your PC loses its date, time or BIOS settings after being unplugged, the most likely culprit is the CMOS battery. You may also see a "CMOS checksum error" at boot, or certificate warnings in your browser because the clock is wrong. On many newer motherboards the settings survive and only the clock resets.

To confirm it, power off and unplug the PC, take out the battery (usually a CR2032 coin cell) and measure it with a multimeter. It's rated at 3 V, so a reading below about 2.8 V means it should be replaced.

*NOTE:* Removing the battery itself resets the settings, so be sure to note any custom settings you may have before removing the battery. If you use software like BitLocker, have you recovery key handy too.

## Replacing the battery


## After the replacement
