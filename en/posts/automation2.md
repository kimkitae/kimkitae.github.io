---
layout: post
title: "I found an extra exclamation mark in my Espresso exercise"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/automation2/
translation_url: /posts/automation2/
description: "I put the greeting in my Android layout next to the one I’d told the test to expect."
categories: [Automation, Android, Espresso]
tags: [Espresso]
---

I opened two files from the [Espresso example](https://github.com/kimkitae/PracticeAutomationEspressoAndroid) I built for Android practice. The layout went on one side of my screen and the test on the other.

The greeting I’d put on the opening screen was “Hello World”. The test was waiting for “Hello World!”

![One character on the first screen. Layout, Test, Difference](/assets/img/posts/renewal/field-dec-automation2-1-en.svg)

*The strings come from the public exercise. I reconstructed the layout for this comparison.*

## We haven’t tapped anything yet

The name the test used for the first button differed from the one in the layout too. I compared files in the repository for this revision. I haven’t established how far the exercise runs on a device today.

What interaction did I want to demonstrate? The first button changes the result text. The second takes what you typed in the input field and displays it in the result area.

![Where to look after each tap. First button, Input field, Second button](/assets/img/posts/renewal/field-dec-automation2-2-en.svg)

*The first result is translated from Korean. “Good morning” is an example input.*

For the second check I’d type something the result area doesn’t already say. If “Good morning” is already there, a button that does nothing can leave me with the exact final screen I wanted.

## The two exercises side by side

In the [Appium exercise](/en/posts/automation1/) I introduced the same day, I tapped twice without checking the results. Here I’d have to agree on the opening text first.

Next time I’d start with two lines on paper. What should I see at the beginning? What should I see only because I tapped? I’d include the punctuation this time.
