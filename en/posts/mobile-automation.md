---
layout: post
title: "I switched tools for faster feedback and ended up with fewer people who could fix a test"
author: KimKitae
date: 2024-07-28 11:42:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/mobile-automation/
translation_url: /posts/mobile-automation/
description: "Each tool change started from a different problem. First it was getting one phone to run reliably. Later it was letting more people keep the tests up to date every week."
categories: [Automation, Testing]
tags: [Testing, Appium, Espresso]
---

I open the app and the button works fine. My test still stops because it can’t find it. The name the test used to look up that button has changed. Only after I fix the name and run the test again can I answer my original question. Does the button work in the build we’re releasing today?

I went through this repeatedly in commerce QA in 2018. Jenkins connected our builds and tests, and I used Appium to run both Android and iOS scenarios.

## I used to be happy to get one phone working

When I first picked up [Appium](/en/posts/automation1/) in 2014, there was little material available in Korean. It took me quite a while to get one Android phone running reliably on my own. Eventually I had four or more devices running at once and a reporting system that brought their results together for a release.

Even with devices running in parallel, one change to a shared button meant waiting for another run to finish. I wanted to hear about that change sooner.

![How the work changed from running devices together to checking the app build and sharing scenario writing](/assets/img/posts/renewal/field-dec-mobile-steps-en.svg)

*The constraint I was trying to solve changed with each decision.*

## Weekly releases meant weekly maintenance

I then moved to Espresso on Android and XCUITest on iOS. On Android, some direct references to things in the app would fail at build time once those things were gone. On iOS I still had to run the parts that looked up elements by name.

We went from releasing every other week to releasing weekly during that period. Several things changed at once, and we didn’t measure the effect of the switch in isolation. It also meant keeping tests in step with development every week. The people who could do that had to have access to the app source and be comfortable with the development tools for each platform.

Someone who knew exactly which condition a scenario needed could still struggle to add it themselves. The wider we wanted coverage to go, the more that limit mattered.

I chose Katalon next. I grouped common interactions by screen so people writing scenarios could pick them up and combine them. Katalon was built on Appium, and I was able to move the existing automation over in a month. All that time wrestling with Appium came in handy again.

## Skipping a few screens

Later I built a separate API server to prepare test data. I wanted fewer tests to need repairs every time a button changed.

Say a test applies a 10% coupon to a ₩10,000 order. If it starts with product search, a redesigned search box can stop it before it ever reaches the coupon. Should checking the discount have to wait for that fix? With the order prepared in advance, I can tap the coupon right away and check that the total drops to ₩9,000.

![An example test prepares an order, applies a coupon, compares the displayed and saved totals, then cleans up](/assets/img/posts/renewal/field-polish-coupon-en.svg)

*This example checks the coupon. Finding a product and creating the order still need their own test.*

I also experimented with using GPT to repair tests after a screen changed and to draft new tests from existing scenarios. That leaves me with another check. If a model repairs a missing button reference, did it find the particular coupon button I meant to tap?

A coupon test that starts with a ready-made order can pass on a day when search is broken. So when I see a pass, I also want to know where the test started. To check the whole trip from search to checkout, I still need to start with an empty cart.
