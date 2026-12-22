---
layout: post
title: "One check, two taps and the gap in my Appium example"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/automation1/
translation_url: /posts/automation1/
description: "I reopened an Android exercise I made in 2021. Its only check happened before either button was pressed."
categories: [Automation, Android, Appium]
tags: [Appium]
---

I put together a small [Appium practice project](https://github.com/kimkitae/PracticeAutomationAppiumAndroid) in 2021 to teach the basics of Android automation. I wanted a beginner to have a place to find a button, tap it and check some text on the screen.

I reopened the example and counted the places where it compared text with an expected value. That didn’t take long. I found one.

![What the example does. Opening view, First button, Second button](/assets/img/posts/renewal/field-dec-automation1-1-en.svg)

*The sequence in the public example. I reviewed the files without running them on a phone.*

## How much did I check?

The example checks the greeting. Then it taps the first button, taps the second and ends. Neither tap is followed by a check of what changed on the screen.

An absent button could stop the run. But suppose both taps went through and the app displayed the wrong result. Reading the greeting correctly at the beginning wouldn’t catch that.

## Get one expectation wrong on purpose

If I were teaching this exercise now, I’d pause after the first tap. Pick the words we expect to appear and check for them. Then change the expectation to something deliberately wrong and try the very same tap.

![Two runs, one button. First run · Expect the word Saved / Second run · Ask for Sent instead / The result I want · Only the second run fails](/assets/img/posts/renewal/field-automation1.en.svg)

*“Saved” and “Sent” are fictional labels for the exercise. I want the second run to fail.*

Two passes would send me looking for evidence that the new check ran at all. Seeing it fail in the right place once would make me much happier about the first pass.

I didn’t have Apple developer enrollment at the time, so I couldn’t provide an iOS sample. In the [Espresso project](/en/posts/automation2/) I made around the same time, something caught my eye before the first tap. A single exclamation mark.
