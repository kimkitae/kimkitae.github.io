---
layout: post
title: "I spent years getting phones to tap through an app. Then I started taking taps out."
author: KimKitae
date: 2024-07-28 11:42:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/mobile-automation/
translation_url: /posts/mobile-automation/
description: "Moving from Appium to native tools and Katalon changed what I wanted a single failed test to tell me."
categories: [Automation, Testing]
tags: [Testing, Appium, Espresso]
---

In 2014, getting one Android phone to run reliably was a project in itself. I was new to Appium and there was little material available in Korean. Eventually I went from controlling one phone to running several in parallel, collecting the results and feeding them into the release process.

Once I could make the phones tap through more screens more often, I found myself asking the opposite question. How many of those taps did this test actually need?

## When would I find out that a button had changed?

In 2018 I was working in commerce QA, using Appium on Android and iOS with Jenkins connecting builds and tests. Missing or changed element identifiers repeatedly stopped tests before they reached the feature I wanted to check.

I moved to Espresso on Android and XCUITest on iOS. On Android, a test that referenced an app resource directly could fail to build when that resource disappeared. On iOS, the test looking up an accessibility identifier by name still had to run before I could see the failure. I’d switched tools on both platforms, but the earlier warning I wanted came from how each test referred to the button.

Later I wanted more people to be able to write scenarios. I adopted Katalon and grouped interactions by screen so the person writing a scenario didn’t have to work out how to find each button all over again.

## How many screens does it take to check a discount?

In 2024 I wrote about using an API to prepare the starting state and narrowing the interaction I checked on screen. Here’s the example I’d use today.

Imagine a ₩10,000 order. Applying a 10% coupon should put ₩9,000 on the screen. If every run starts with a product search, a change to the search box could leave us with no evidence about the discount display that day.

For this check I’d prepare the order just before the coupon is applied. I’d tap once on the screen. Checking both the amount recorded by the server and the amount on the display would let me distinguish a discount that was never calculated from one the screen failed to show.

![A proposed test separates order setup, a coupon tap and result checks](/assets/img/posts/renewal/mobile-automation.svg)

*I kept the coupon tap. A separate test still has to cover finding the product and creating the order.*

## The work I still owe

A prepared order tells me nothing about whether a shopper could have created it. I’d keep a journey that runs from search through ordering, too.

When I’m deciding whether to split a long test, I pick a button somewhere in the middle. If it breaks tomorrow, am I comfortable making a release decision without knowing whether the feature behind it still works? If that gives me pause, I have a reason to check the two features separately.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
