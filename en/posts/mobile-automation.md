---
layout: post
title: "I switched tools for faster feedback and ended up with fewer people who could fix a test"
author: KimKitae
date: 2024-07-28 11:42:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/mobile-automation/
translation_url: /posts/mobile-automation/
description: "Each tool change started from a different problem. First it was getting one phone to run reliably. Later it was letting more people keep the tests up to date every week."
categories: [Automation, Testing]
tags: [Testing, Appium, Espresso]
---

I open the app and the button works. My test stops because it can’t find it. Someone changed the name the test used to look it up. Only after I fix that name and run everything again can I answer the question I started with. Does the button work in today’s build?

I went through this repeatedly in commerce QA in 2018. Jenkins connected our builds and tests, and I used Appium to run both Android and iOS scenarios.

## I used to be happy to get one phone working

When I first picked up [Appium](/en/posts/automation1/) in 2014, there was little material available in Korean. It took me quite a while to get one Android phone running reliably on my own. Eventually I had four or more devices running at once and a reporting system that brought their results together for a release.

Even with devices running in parallel, one change to a shared button meant waiting for another run to finish. I wanted to hear about that change sooner.

![How the work changed from running devices together to checking the app build and sharing scenario writing](/assets/img/posts/renewal/field-dec-mobile-steps-en.svg)

*The constraint I was trying to solve changed with each decision.*

## Weekly releases meant weekly maintenance

I moved to Espresso on Android and XCUITest on iOS. On Android, when a test referenced an app resource directly, removing that resource could break the build. On iOS I still had to run the parts that looked up elements by name.

We went from releasing every other week to releasing weekly during that period. Several things changed at once, and we didn’t measure the effect of the switch in isolation. It also meant keeping tests in step with development every week. The people who could do that had to have access to the app source and be comfortable with the development tools for each platform.

Someone who knew exactly which condition a scenario needed could still struggle to add it themselves. The wider we wanted coverage to go, the more that limit mattered.

I chose Katalon next. I grouped common interactions by screen so people writing scenarios could pick them up and combine them. Katalon was built on Appium, and I was able to move the existing automation over in a month. All that time wrestling with Appium came in handy again.

## Skipping a few screens

Later I built a separate API server to prepare test data. I wanted fewer tests to need repairs every time a button changed.

Say I want to apply a 10% coupon to a ₩10,000 order. Today the search box changed and my test can’t find the product. Should checking the discount have to wait? If I prepare the order first, I can tap the coupon and check that the total drops to ₩9,000.

![An example test prepares an order, applies a coupon, compares the displayed and saved totals, then cleans up](/assets/img/posts/renewal/mobile-automation.svg)

*This example checks the coupon. Finding a product and creating the order still need their own test.*

I also experimented with using GPT to repair tests after a screen changed and to draft new tests from existing scenarios. That leaves me with another check. If a model repairs a missing button reference, did it find the particular coupon button I meant to tap?

The coupon test can pass on a day when search is broken. That’s why I want to know where a passing test started. To check the whole trip from search to checkout, I still need to start with an empty cart.
