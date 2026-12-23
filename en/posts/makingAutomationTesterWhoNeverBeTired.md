---
layout: post
title: "We were deploying at least twice a day. I bought a machine to tap a phone."
author: KimKitae
date: 2024-07-31 15:52:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/makingAutomationTesterWhoNeverBeTired/
translation_url: /posts/makingAutomationTesterWhoNeverBeTired/
description: "I assembled an XY plotter to take on some of the testing. The hardware came together, but I never finished connecting it to the test software."
categories: [Automation, Testing]
tags: [Testing, Appium]
---

When I wrote about this in 2024, we were deploying the backend at least twice a day. After each release, I had to check the path from order to completed payment again, switching between payment methods.

I'd already worked on [running phones in parallel and collecting their results](/en/posts/mobile-automation/). The computer running the automation was busy too. On that setup I had seen CPU usage go past 90%. I wanted to try moving some of the work off the computer.

## One machine per phone

So I bought an off-the-shelf XY plotter. The idea was to let this two-axis machine tap the phone screen. Each phone would get its own plotter, and each pair would repeat its assigned scenarios day and night.

![How I pictured the setup. Test software, Plotter, Camera](/assets/img/posts/renewal/field-dec-makingAutomationTesterWhoNeverBeTired-1-en.svg)

*My proposed division of work, illustrated with a practice screen. The software integration remained unfinished.*

I got as far as assembling the hardware. I didn't finish the loop where the program asks the machine to move, reads what appeared on the screen, and decides what to do next.

## If I picked it up again, I'd take the phone out first

I haven't run this yet, but here is the first test I'd try. I'd put one dot on a practice screen and tap it. Then I'd take the phone out of its holder, put it back, and go for the same dot again. A miss there would need fixing before I attached any long scenario.

![A physical tap experiment. Assembled · A plotter and its moving parts / Still to test · Can it hit the same spot again? / Still to connect · The motion and the app’s response](/assets/img/posts/renewal/field-makingAutomationTesterWhoNeverBeTired.en.svg)

*Consistency after reseating the phone is a check I’d like to run.*

If the app hadn't changed and the check failed only after I reseated the phone, I'd look at the holder first. And even if the machine moved correctly, I wouldn't let the scenario continue without a sign that the app had registered the tap.

If I came in the next morning and couldn’t tell whether to open the app or adjust the holder, I’d still have to investigate every failed tap myself.
