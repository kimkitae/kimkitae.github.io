---
layout: post
title: "I found an extra exclamation mark in my Espresso exercise"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/automation2/
translation_url: /posts/automation2/
description: "I put the greeting in the layout next to the text my test was waiting for. They differed by one exclamation mark, and that was before any button got tapped."
categories: [Automation, Android, Espresso]
tags: [Espresso]
---

I opened the [Espresso example](https://github.com/kimkitae/PracticeAutomationEspressoAndroid), built for Android practice, with the layout on one side of my screen and the test on the other.

I put “Hello World” on the opening screen. The test was waiting for “Hello World!” Read them aloud and you’d hear the same greeting. An exact text check treats them as two different answers.

![One character on the first screen. Layout, Test, Difference](/assets/img/posts/renewal/field-dec-automation2-1-en.svg)

*The strings come from the public exercise. I reconstructed the layout for this comparison.*

## We haven’t tapped anything yet

The first button name didn’t match either. The test looked for one name and the layout used another. I found this by comparing the files in the repository. I haven’t confirmed how far the exercise gets on a device today.

What interaction did I want to demonstrate? The first button changes the result text. The second takes what you typed in the input field and displays it in the result area.

![Where to look after each tap. First button, Input field, Second button](/assets/img/posts/renewal/field-dec-automation2-2-en.svg)

*The first result is translated from Korean. “Good morning” is an example input.*

For the second check, type something the result area doesn’t already show. If “Good morning” is already on screen, a button that does nothing can leave the same final screen I was hoping for.

## The two exercises side by side

In the [Appium exercise](/en/posts/automation1/) I introduced the same day, I tapped twice and never checked the results. This one needed the right opening text before the first tap.

Next time I practice with someone, I’ll write two lines on paper before we open the screen. One is what should be visible at the start. The other is what should appear only because I tapped. Punctuation included this time.
