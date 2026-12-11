---
title: "Turning an old PC into a Home Server"
date: 2026-12-03
weight: 1
tags:
  - server
  - hardware
summary: How to find an old PC, get it working, and clean it up before turning it into a home server.
---

## Series Introduction

In this series I will explain how to turn an old PC into a home server. Why on Earth would you need a home server, you ask? Well, lots of reasons, but the main one is that it's fun to build, and it can be quite useful.

I will also write a series where I tell you what I'm hosting on my home server, and how I did it. Of course, you're welcome to host anything you find useful on your own server.

## How to get an old PC?

Step `0` of turning an old PC into a server is getting an old PC. If you don't have an old PC just lying around collecting dust, the easiest and cheapest way of getting one is a cousin who has one lying around and collecting dust. In lieu of a cousin, you could also have a sibling, parent, grandparent or even a friend with an old PC. If none of these people have an old PC they are willing to gift to you, you will have to resort to the last option - search eBay, Amazon, Facebook groups, or any local online marketplace (here in Macedonia we have Pazar3 and Reklama5) and buy one.

## Where to start?

If you have successfully completed step `0`, it's time for step `1`. Check that the computer can turn on; if it can, that's great and you can move on to step `3`. If the computer cannot turn on, step `2` is diagnosing the failures. I will not go into every detail on diagnosing a PC in this series, but I will tell you about the repairs I had to do, and how I diagnosed them.

I will give you one or two tips here, though. If the computer doesn't give any signs of life, it's either not plugged in, or probably the PSU (power supply unit) is fried. It could also be a dead power button, a bad motherboard, or a bad power cable. Not plugged in includes the internals too; open it and check if all components are plugged into the PSU. If the computer does turn on, but still doesn't work, listen to the number and length of beeps during boot; those are used for diagnostics. Using your favorite search engine (or an LLM), search for the beep meaning (e.g. "Dell PC not turning on, 3 short beeps during boot"). On some systems blinking LED patterns are used for diagnostics instead of beeps.

## My computer works, what now?

Now it's time for step `3`: get a small screwdriver, soft brush (I used a small wall painting brush, but an anti-static brush is a better choice), rubber gloves, a face mask and get ready for cleaning. Unplug the PC, and hold the power button for a few seconds to get rid of any residual electricity. Next, ground yourself, put on the gloves and mask, and open up the PC. It's very probable you will not have access to every component, so it's best to unplug everything inside, and get every component out of the case. Clean every component. Then remove the old thermal paste with isopropyl alcohol, apply fresh paste to the CPU (and GPU, if you're comfortable taking it apart), and put everything back.

If you're wondering why the rubber gloves and face mask, you need them because it's highly probable that PC has been collecting dust for over 10 years, and you don't want any of the dust on (let alone in) you.

## Is this even worth it anymore?

I know, I know, it takes a while to clean a PC, and it can get boring, but hang on, we're getting to the fun part. Besides, cleaning the PC gives you a chance to see where each component goes, and you're extending its life. Computers hate dust as much as you do, and a little thermal paste goes a long way.

Still motivated? Good, time for step `4`. Test every component for damage. Just because the PC can boot doesn't mean everything works properly. If you're too lazy to test everything else, at least test your storage drives before storing any important data on them. And ALWAYS have backups, even if your drives are in perfect working order.

## Is that all?

For now, yes. In the other posts in this series I will go into a bit more detail on how to test your PC components, how to diagnose some common failures, and how to get replacement parts.
