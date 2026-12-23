---
layout: post
title: "One check, two taps and the gap in my Appium example"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/automation1/
translation_url: /posts/automation1/
description: "Tap one button, then the other, and the test is done. When I reopened the example, the only place it checked the screen sat above both taps."
categories: [Automation, Android, Appium]
tags: [Appium]
---

I put together a small [Appium practice project](https://github.com/kimkitae/PracticeAutomationAppiumAndroid) in 2021 to teach the basics of Android automation. I wanted a beginner to have a place to find a button, tap it and check some text on the screen.

I reopened the example and looked for places where it compared screen text with an expected value. That didn't take long. The greeting on the opening screen was the only one.

![What the example does. Opening view, First button, Second button](/assets/img/posts/renewal/field-dec-automation1-1-en.svg)

*The sequence in the public example. I reviewed the files without running them on a phone.*

## How much did I check?

The example checks the greeting. Then it taps the first button, taps the second and ends. Neither tap is followed by a check of what changed on the screen.

A missing button could stop the run. But suppose both taps went through and the app displayed the wrong result. Reading the greeting correctly at the start wouldn't catch that.

## Get one expectation wrong on purpose

If I were teaching this exercise now, I'd pause right after the first tap, before adding another button. I'd pick a practice phrase and check that it appears on the screen. Then I'd run the same tap again and expect a deliberately wrong phrase.

![Two runs, one button. First run · Expect the word Saved / Second run · Ask for Sent instead / The result I want · Only the second run fails](/assets/img/posts/renewal/field-automation1.en.svg)

*“Saved” and “Sent” are fictional labels for the exercise. I want the second run to fail.*

If both runs pass, I’d first verify that the new check actually ran. Watching it fail in the intended place once is what makes the first pass believable.

I didn't have Apple developer enrollment at the time, so I couldn't provide an iOS sample. Compared with the [Espresso project](/en/posts/automation2/) I made around the same time, there's a difference you can see before any tap. It's a single exclamation mark at the end of the greeting.
