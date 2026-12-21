---
layout: post
title: "I got Appium to tap a button. Did I test anything?"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/automation1/
translation_url: /posts/automation1/
description: "A small Android practice project and a deliberately wrong expectation show how to check the check itself."
categories: [Automation, Android, Appium]
tags: [Appium]
---

The Android exercise I put together gives Appium a short itinerary. Open the app, find an element, tap it and check what appears next.

## Get it wrong once

If I were teaching from this example today, I’d start by changing the last step. Imagine an app that shows “Saved” after a tap. On the first run, look for “Saved.” On the second, tap the same button but ask for a word the screen will never show, such as “Sent.”

![Two runs, one button. First run · Expect the word Saved / Second run · Ask for Sent instead / The result I want · Only the second run fails](/assets/img/posts/renewal/field-automation1.en.svg)

*A fictional save screen, run twice. Failure is the desired outcome on the second run.*

Two green results would make me distrust the first one. Did the test ever reach the check? If the check failed, did that failure reach the final report? Adding more taps wouldn’t answer either question.

## A small exercise worth keeping

The [Android practice project](https://github.com/kimkitae/PracticeAutomationAppiumAndroid) walks through that short sequence. I wasn’t enrolled as an Apple developer at the time, so I couldn’t provide an iOS sample app. If you run the project now, compare the setup notes with your versions of Appium and the Android SDK first.

The moment I’d like to see again is when a single wrong expectation stops the test for exactly the reason I intended.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
