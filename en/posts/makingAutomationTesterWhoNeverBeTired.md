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

I’d already worked on [running phones in parallel and collecting their results](/en/posts/mobile-automation/). The computer running the automation was busy too. On that setup I had seen CPU usage pass 90%. Moving part of the automation work off the computer seemed worth trying.

## One machine per phone

I bought an off-the-shelf XY plotter. I imagined a mechanism moving along two axes tapping the phone screen, one plotter per phone, with the pairs repeating their assigned scenarios around the clock. That was the design I set out to build.

![How I pictured the setup. Test software, Plotter, Camera](/assets/img/posts/renewal/field-dec-makingAutomationTesterWhoNeverBeTired-1-en.svg)

*My proposed division of work, illustrated with a practice screen. The software integration remained unfinished.*

I assembled the hardware. What I didn’t finish was the loop where the program requests a motion, reads what appeared on the screen, and decides the next motion. So the assembled machine still had to prove that its movement reached a result on the screen.

## The first thing I’d do is take the phone out

If I picked this up again, I’d put a single dot on a practice screen. After a successful tap, I’d take the phone out of its holder, put it back, and tap the same spot again. If the second tap lands somewhere else, that has to be settled before any long scenario gets attached to it.

![A physical tap experiment. Assembled · A plotter and its moving parts / Still to test · Can it hit the same spot again? / Still to connect · The motion and the app’s response](/assets/img/posts/renewal/field-makingAutomationTesterWhoNeverBeTired.en.svg)

*Consistency after reseating the phone is a check I’d like to run.*

If the app stayed the same and the check failed only after I reseated the phone, I’d inspect the holder before investigating the latest release. Conversely, even a perfect movement shouldn’t send the scenario to its next step without some sign that the app registered the tap.

I started out wanting a machine to do the tapping for me. If I built it again, I’d begin with a practice screen for checking that the plotter hits the same spot twice, and a way to keep a missed tap from reaching an app developer as a false bug report.
