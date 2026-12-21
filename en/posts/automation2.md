---
layout: post
title: "The screen I’d add to my Espresso exercise"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/automation2/
translation_url: /posts/automation2/
description: "A test can pass for the wrong reason when the expected result is already there before the first tap."
categories: [Automation, Android, Espresso]
tags: [Espresso]
---

I built a small [Espresso practice project](https://github.com/kimkitae/PracticeAutomationEspressoAndroid) for Android. Find an element, tap it and check the result. If I were walking someone through it again, I’d spend more time on one extra screen, the one just before the tap.

## When the answer is already on the screen

Imagine a settings page where the test taps a notification switch and looks for “On.” Yesterday’s choice survived the last run. Today the switch starts on.

A misplaced tap that leaves the switch alone could pass the final check. A perfectly aimed tap would turn it off and fail. One starting condition would reward the mistake and penalize the correct interaction.

![A setting that has to change. Before the tap · Confirm the setting is off / Action · Tap the setting once / After the tap · Confirm the setting is on](/assets/img/posts/renewal/field-automation2.en.svg)

*This fictional setting makes the initial screen part of the test.*

## Two kinds of preparation

The project assumes Android Studio, the SDK and an emulator. I didn’t have Apple developer enrollment at the time, so there’s no iOS example. Check Gradle and SDK versions if you build it today.

Once the build is ready, I’d check the state of the installed app. If notifications are already on, that’s the first finding to report. I don’t want to file a defect against a switch I haven’t properly exercised yet.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
