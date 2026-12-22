---
layout: post
title: "I switched tools for faster feedback and ended up with fewer people who could fix a test"
author: KimKitae
date: 2024-07-28 11:42:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/mobile-automation/
translation_url: /posts/mobile-automation/
description: "The harder part of scaling mobile testing was finding a way for the people who knew the scenarios to keep them up to date every week."
categories: [Automation, Testing]
tags: [Testing, Appium, Espresso]
---

A test stops because it can’t find a button. I check the app. The button works. Someone changed the identifier during development. I update the test and run it again. Only now do I get to find out whether the feature I wanted to check works.

I went through this repeatedly in commerce QA in 2018. Jenkins connected our builds and tests, and I used Appium to run both Android and iOS scenarios.

## I used to be happy to get one phone working

When I first picked up [Appium](/en/posts/automation1/) in 2014, there was little material available in Korean. It took me quite a while to get one Android phone running reliably on my own. Eventually I had four or more devices running at once and a reporting system that brought their results together for a release.

I’d put all that effort into running devices in parallel. One change to a shared button could still leave me waiting for another run before I had a useful result. I wanted an earlier warning.

![How the work changed from running devices together to checking the app build and sharing scenario writing](/assets/img/posts/renewal/field-dec-mobile-steps-en.svg)

*The constraint I was trying to solve changed with each decision.*

## Weekly releases meant weekly maintenance

I moved to Espresso on Android and XCUITest on iOS. On Android, when a test referenced an app resource directly, removing that resource could break the build. On iOS I still had to run the parts that looked up elements by name.

We went from releasing every other week to releasing weekly during that period. Several things changed at once, and we didn’t measure the effect of the switch in isolation. It also meant keeping tests in step with development every week. The people who could do that had to have access to the app source and be comfortable with the development tools for each platform.

Someone who knew exactly which condition a scenario needed might still have trouble adding it themselves. That put a limit on how far we could extend coverage.

I chose Katalon next. I grouped common interactions by screen so people writing scenarios could pick them up and combine them. Katalon was built on Appium, and I was able to move the existing automation over in a month. All that time wrestling with Appium came in handy again.

## Skipping a few screens

Later I built a separate API server to prepare test data. I wanted fewer tests to need repairs every time a button changed.

Imagine checking the display of a 10% discount on a ₩10,000 order. If I can prepare the order just before the coupon tap, I can still check that the screen shows ₩9,000 on the day someone changes the search box.

![An example test prepares an order, applies a coupon, compares the displayed and saved totals, then cleans up](/assets/img/posts/renewal/mobile-automation.svg)

*This example checks the coupon. Finding a product and creating the order still need their own test.*

I also experimented with using GPT to repair tests after a screen changed and to draft new tests from existing scenarios. That leaves me with another check. If a model repairs a missing button reference, did it find the particular coupon button I meant to tap?

When I need to know whether someone can get from search to checkout, the prepared order is useless to me. Two things I might casually call an order test need two different starting points.
