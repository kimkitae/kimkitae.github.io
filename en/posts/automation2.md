---
layout: post
title: "I found an extra exclamation mark in my Espresso exercise"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/automation2/
translation_url: /posts/automation2/
description: "I lined up the greeting in the layout with the text my test was waiting for, and the difference was one exclamation mark. It was already wrong before any button got tapped."
categories: [Automation, Android, Espresso]
tags: [Espresso]
---

I opened the [Espresso example](https://github.com/kimkitae/PracticeAutomationEspressoAndroid), built for Android practice, with the layout on one side of my screen and the test on the other.

I put “Hello World” on the opening screen. The test was waiting for “Hello World!” Read them aloud and you might hear the same greeting. An exact text check sees two different answers.

![One character on the first screen. Layout, Test, Difference](/assets/img/posts/renewal/field-dec-automation2-1-en.svg)

*The strings come from the public exercise. I reconstructed the layout for this comparison.*

## We haven’t tapped anything yet

The first button name was off too. The name the test looked for differed from the one attached to the layout. I compared the files in the repository for this, and I haven’t established how far the exercise runs on a device today.

What interaction did I want to demonstrate? The first button changes the result text. The second takes what you typed in the input field and displays it in the result area.

![Where to look after each tap. First button, Input field, Second button](/assets/img/posts/renewal/field-dec-automation2-2-en.svg)

*The first result is translated from Korean. “Good morning” is an example input.*

For the second check, type something the result area doesn’t already show. If “Good morning” is already on screen, a button that does nothing can leave the same final screen I was hoping for.

## The two exercises side by side

In the [Appium exercise](/en/posts/automation1/) I introduced the same day, I tapped twice without checking the results. Here I’d have to agree on the opening text first.

Next time I practice with someone, I’ll write two lines on paper before opening the screen. What should be visible at the start, and what should appear only because I tapped. Punctuation included this time.
