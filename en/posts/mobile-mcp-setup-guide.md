---
layout: post
title: "The AI said it turned notifications off. Which ones?"
author: KimKitae
date: 2025-07-15 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/mobile-mcp-setup-guide/
translation_url: /posts/mobile-mcp-setup-guide/
description: "A fictional settings screen shows what I’d keep from a Mobile MCP exploration for the next release."
categories: [Automation, MobileTest]
tags: [Mobile-MCP, MCP, Cursor, Claude, Appium, 모바일테스트]
---

“Turn off notifications.” It’s a reasonable request for an assistant that can operate a phone. Would I want that sentence running as a test before every release?

After writing about connecting development tools to a phone through [Mobile MCP](https://github.com/mobile-next/mobile-mcp), I sketched a fictional app to think through that question. This is a thought experiment, not a device run.

## One request, two quite different outcomes

Inside the app there’s a switch for marketing notifications. In the phone’s settings there’s a switch that blocks every notification from the app. Either path could earn the reply “I turned notifications off.” For someone who wanted the first change, the second also cuts off order updates.

The same answer twice still wouldn’t tell me which switch moved. A short request is handy while finding my way around a screen. Its ambiguity bothers me once I want to keep the check.

![A notification preference. Explore · Find the setting inside the app / Check · Which switch changed? / Reopen · Did the choice stick?](/assets/img/posts/renewal/field-mobile-mcp-setup-guide.en.svg)

*I’d record both the screen the assistant used and the preference I found after reopening it.*

## What the next person should be able to check

I’d start with marketing notifications enabled on a test account. I’d switch off just that preference inside the app, reopen the screen and inspect it. If order updates were on at the start, I’d check that they were still on.

Now I can see what the original request left out. I’d described the change I wanted and said nothing about what had to stay the same. I’d keep both outcomes in the test for the next release.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
