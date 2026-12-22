---
layout: post
title: "We were deploying at least twice a day. I bought a machine to tap a phone."
author: KimKitae
date: 2024-07-31 15:52:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/makingAutomationTesterWhoNeverBeTired/
translation_url: /posts/makingAutomationTesterWhoNeverBeTired/
description: "I assembled an XY plotter to share the work of testing. The connection between the mechanism and the test software remained unfinished."
categories: [Automation, Testing]
tags: [Testing, Appium]
---

When I wrote about this in 2024, we were deploying the backend at least twice a day. Each release meant checking the path from ordering to payment with each payment method.

I’d already worked on [running phones in parallel and collecting their results](/en/posts/mobile-automation/). The machine running the automation was busy too. I’d seen CPU usage exceed 90% on that particular setup. I wanted to see how much of the work I could move off the computer.

## One machine per phone

I bought an off-the-shelf XY plotter. I wanted a mechanism that moved along two axes to do the tapping. My ambition was to pair one plotter with each phone and have the pairs repeat their assigned scenarios around the clock.

![How I pictured the setup. Test software, Plotter, Camera](/assets/img/posts/renewal/field-dec-makingAutomationTesterWhoNeverBeTired-1-en.svg)

*My proposed division of work, illustrated with a practice screen. The software integration remained unfinished.*

I assembled the hardware. I didn’t finish the part where the program requests an action, reads what happened on the screen and decides what to do next.

## The first thing I’d do is take the phone out

If I picked this up again, I’d put one dot on a practice screen. After a successful tap, I’d take the phone out of its holder, put it back and try the same tap again.

![A physical tap experiment. Assembled · A plotter and its moving parts / Still to test · Can it hit the same spot again? / Still to connect · The motion and the app’s response](/assets/img/posts/renewal/field-makingAutomationTesterWhoNeverBeTired.en.svg)

*Consistency after reseating the phone is a check I’d like to run.*

If the app stayed the same and the check failed only after I reseated the phone, I’d inspect the holder before investigating the latest release. Conversely, even a perfect movement shouldn’t send the scenario to its next step without some sign that the app registered the tap.

I started out wanting a machine to do the tapping for me. If I built it again, I’d first want a way to keep a missed tap from turning into a false bug report for an app developer.
