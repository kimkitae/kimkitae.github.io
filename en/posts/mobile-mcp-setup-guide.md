---
layout: post
title: "Why my first Mobile MCP example asked for a list of devices"
author: KimKitae
date: 2025-07-15 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/mobile-mcp-setup-guide/
translation_url: /posts/mobile-mcp-setup-guide/
description: "In my guide to connecting Cursor and Claude Desktop to a phone, I started by asking which device the assistant could see."
categories: [Automation, MobileTest]
tags: [Mobile-MCP, MCP, Cursor, Claude, Appium, 모바일테스트]
---

“Show me the available mobile devices and simulators.”

That was my first example in a 2025 guide to [Mobile MCP](https://github.com/mobile-next/mobile-mcp). Opening an app and tapping a button would probably have made a livelier demonstration. Imagine an Android phone on the desk and an iPhone simulator open on the Mac. Both have a Settings app. “I opened Settings” wouldn’t even tell me whether the client could see the device I had in mind.

## Where would I look for evidence of a connection?

I described configuring Cursor and Claude Desktop and restarting each client. The next examples picked a simulator from the list, opened Settings and asked for a screenshot together with a list of the elements on screen.

![The first exercise · Device list / Settings / Inspection](/assets/img/posts/renewal/field-dec-mobile-mcp-setup-guide-1-en.svg)

*Examples from the guide. These are instructions, not a record of a device run.*

There’s a useful reason to ask for both views. Suppose I can see two switches in the screenshot but both appear in the list as “Notifications.” How should I describe the one I want to tap? Finding the screen can still leave the next instruction ambiguous.

## What survives the tap?

When I reopened [my old Appium exercise](/en/posts/automation1/), I found a check of the opening greeting and no check of the result after tapping two different buttons. I can easily make the same omission in natural language.

Say I want to turn off marketing alerts. Switching off that preference inside the app and blocking every notification from the app in the phone settings could both earn the reply “Notifications are off.”

![A notification preference. Explore · Find the setting inside the app / Check · Which switch changed? / Reopen · Did the choice stick?](/assets/img/posts/renewal/field-mobile-mcp-setup-guide.en.svg)

*In this fictional app I’d reopen the screen and make sure order notifications stayed on.*

If I wanted to reuse the example at the next release, I’d save two pictures next to the original request. One would show which setting I used on which device. The second would show that only marketing alerts were off when I came back.
