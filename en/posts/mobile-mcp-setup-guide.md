---
layout: post
title: "Phone Harness made me reopen the Appium MCP project I built in 2025"
author: KimKitae
date: 2025-07-15 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/mobile-mcp-setup-guide/
translation_url: /posts/mobile-mcp-setup-guide/
description: "In May 2025 I was already asking an AI assistant to find a History icon in a mobile app. Getting it to tap the right spot led me to revisit how I represented the screen."
categories: [Automation, MobileTest]
tags: [Mobile-MCP, MCP, Cursor, Claude, Appium, 모바일테스트]
---

Looking at how [Phone Harness](https://github.com/phone-harness/phone-harness) lets an agent find and tap text on an iPhone mirrored to a Mac, I went back to see what I’d asked an assistant to do the year before.

> Find the History icon on the user settings screen and create a locator for it.

That’s my translation of a line from [my LinkedIn post on May 24, 2025](https://kr.linkedin.com/posts/%EA%B8%B0%ED%83%9C-%EA%B9%80-88597817a_ai-%EA%B8%B0%EC%88%A0%EC%9D%98-%EA%B8%89%EC%86%8D%ED%95%9C-%EB%B0%9C%EC%A0%84%EC%9C%BC%EB%A1%9C-%EC%9A%B0%EB%A6%AC%EA%B0%80-%EC%9D%BC%ED%95%98%EB%8A%94-%EB%B0%A9%EC%8B%9D%EC%9D%B4-%EA%B7%BC%EB%B3%B8%EC%A0%81%EC%9C%BC%EB%A1%9C-%EB%B3%80%ED%95%98%EA%B3%A0-%EC%9E%88%EC%8A%B5%EB%8B%88%EB%8B%A4-activity-7331843118981402625-OFn7). I was already using Appium MCP to write mobile tests.

## Why ask an AI to find one button?

I can usually see what to tap as soon as I open the app. To write a test, though, I need a way to find that same control the next time the app opens. That’s what a locator gives me.

I used to walk through the screens and inspect the elements myself. When I was [running tests across several phones](/en/posts/mobile-automation/), I’d often find out during a run that an app change had left the old button name out of date.

For new tests, I asked the assistant to find the control on the screen in front of me. When maintaining a test, I used MCP to update locators and check whether existing ones still worked. Sometimes I wanted a list of every text element on a screen and a way to locate each one.

![A reconstructed Settings screen showing the History icon and the information needed to find it again](/assets/img/posts/renewal/field-dec-appium-history-en.svg)

*I drew this fictional screen around the request I’d shared in May.*

## The tap needed half the coordinates

A week after that post, on May 31, I started [my appium-mcp repository](https://github.com/kimkitae/appium-mcp). I began with Appium connections, taps and swipes. That same day I added [device selection](https://github.com/kimkitae/appium-mcp/commit/efe36e5ed272499116032c2ed75a12a7b7ee391b) and [a way to get the screenshot and the structure of the screen together](https://github.com/kimkitae/appium-mcp/commit/5d3b65f735f7a90999d2e3ff511a4d6e77617dbb).

Once I’d found a button in the picture, tapping it seemed like the easy part. Except that the screenshot and the iPhone’s touch interface measured distance in different units.

In [a test I added on June 11](https://github.com/kimkitae/appium-mcp/pull/46), I asked for a tap at 40 across and 60 down on a 2× display. The test passed only if the driver received **20 across and 30 down**. For a swipe, I had to get both the starting point and the destination right.

![On a sample 2× display, 40 by 60 pixels in a screenshot maps to a tap at 20 by 30 points](/assets/img/posts/renewal/field-dec-appium-coordinates-en.svg)

*The numbers come from the mock test. They aren’t measurements from a physical phone.*

In June I kept the original screenshot and converted the coordinates just before tapping. [On December 29](https://github.com/kimkitae/appium-mcp/commit/833f8d4a4e16fbac3ece631506b459717ae1a728), I changed the iOS side to resize the image to match the points used for touch input. Now I could use the position picked from the image without dividing it again.

[The next day I trimmed the element list and compressed the images](https://github.com/kimkitae/appium-mcp/commit/9c48d2b22ad9e140d3093cf4f402e79913160e0b). I’d started by making it easy to fetch a whole screen. By the end of the year I was asking whether I needed an image for every button I could already identify from the text.

## Where I paused a 42-second demo

When I first published this article in July 2025, I walked through connecting [Mobile Next’s Mobile MCP](https://github.com/mobile-next/mobile-mcp) to Cursor and Claude Desktop. Parts of my repository also draw on that project. This is **Mobile Next’s public demo**, linked from both repositories.

<video controls playsinline preload="metadata" aria-label="Mobile Next demo. An agent opens the first YouTube result that meets a view-count requirement." style="width:100%;height:auto;aspect-ratio:16/9;background:#102129;border-radius:10px" src="https://github.com/user-attachments/assets/c4e89c4f-cc71-4424-8184-bdbc8c638fa1"></video>

[Open the video separately](https://github.com/user-attachments/assets/c4e89c4f-cc71-4424-8184-bdbc8c638fa1) · 42 seconds · No audio

**Around six seconds in**, the request is to search YouTube for Linus Tech Tips videos about MacBooks and open the first one with more than a million views.

**Pause at 13 seconds.** The first result has 2.1 million views. The second has 1.6 million. **Around 17 seconds**, the first video opens.

This is where an old testing habit kicks in. An agent that checked the view counts and one that simply tapped the top result would leave me looking at exactly the same screen.

If I were turning the demo into a test, I’d change just the first number to 800,000. Leave the second at 1.6 million. **Now the second video has to open.**

Back in May 2025 I was already happy to hand off a lot of the work of finding that History icon again. I didn’t hand over the whole test. Deciding which single number to change in this example is the part I still enjoy.
