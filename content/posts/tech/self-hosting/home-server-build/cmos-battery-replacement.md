---
title: "Diagnosing and Replacing a Failing CMOS Battery"
date: 2026-12-16
weight: 2
tags:
  - server
  - hardware
  - diagnostics
  - repair
summary: A short explanation of what CMOS is, why it needs a battery, and finally a guide on diagnosing and replacing a failing battery.
---

## What exactly is CMOS?

CMOS (Complementary Metal–Oxide–Semiconductor) is a type of manufacturing process used to build low-power microchips and sensors. However, in the context of PCs, CMOS usually refers to the memory on a motherboard that keeps your system clock and basic hardware/BIOS/UEFI settings. Since this memory is volatile (i.e. it gets wiped when there's no electricity), a small battery is needed to keep it powered when the PC is unplugged.

## Diagnosing a failing battery

The explanation above is itself a hint: if your PC loses its date, time or BIOS settings after being unplugged, the most likely culprit is the CMOS battery. You may also see a "CMOS checksum error" at boot, or certificate warnings in your browser because the clock is wrong. On some newer motherboards the settings survive and only the clock resets.

To confirm it, power off and unplug the PC, take out the battery (usually a CR2032 coin cell) and measure it with a multimeter. It's rated at 3 V, so a reading below about 2.8 V means it should be replaced. As you can see on the multimeter below, with a reading of 0.95V my battery is quite dead.

![Multimeter reading 0.95V on the old CMOS battery](/images/posts/cmos-battery/battery-empty.jpeg)

*NOTE:* Removing the battery itself resets the settings, so be sure to note any custom settings you may have before removing the battery. If you use software like BitLocker, have your recovery key handy too.


## Replacing the battery

Replacing the battery is one of the simplest repairs you can do on a PC. Hopefully it's in an easily reachable place on your motherboard and you can swap it out easily. Use a plastic prying tool (or a fingernail) to push back the retaining clip holding it in place, and the battery should pop up for you to remove.

![CMOS battery on a motherboard](/images/posts/cmos-battery/pc-battery.jpeg)

It's a good idea to measure it with a multimeter to make sure it's dead and that's the cause of your problems. After taking it out, put in the new battery, oriented the same way as the old one, and that's it! Your repair is complete!

A quick sanity check never hurts, and we can see the new battery is fully charged! Here the reading is a bit higher than 3V, which is quite normal for a fresh 3V battery.

![Multimeter reading 3.28V on the new CMOS battery](/images/posts/cmos-battery/battery-full.jpeg)

## After the replacement

As a final step, you can change some settings in the BIOS, turn off your PC and wait a few minutes. Plug your PC back in, turn it on and open the BIOS. If your custom settings are still there, you know the battery works. See you in the next post!
