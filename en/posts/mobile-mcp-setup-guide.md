---
layout: post
title: "How I got AI to find and tap a button on a test phone"
author: KimKitae
date: 2025-07-15 12:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/mobile-mcp-setup-guide/
translation_url: /posts/mobile-mcp-setup-guide/
description: "In May 2025 I was using Appium MCP to find a History icon in Settings. On iOS the screenshot and the tap used different coordinate units."
categories: [Automation, MobileTest]
tags: [Mobile-MCP, MCP, Cursor, Claude, Appium, 모바일테스트]
---

> Find the History icon on the user settings screen and create a locator for it.

That’s my translation of a line from [my LinkedIn post on May 24, 2025](https://kr.linkedin.com/posts/%EA%B8%B0%ED%83%9C-%EA%B9%80-88597817a_ai-%EA%B8%B0%EC%88%A0%EC%9D%98-%EA%B8%89%EC%86%8D%ED%95%9C-%EB%B0%9C%EC%A0%84%EC%9C%BC%EB%A1%9C-%EC%9A%B0%EB%A6%AC%EA%B0%80-%EC%9D%BC%ED%95%98%EB%8A%94-%EB%B0%A9%EC%8B%9D%EC%9D%B4-%EA%B7%BC%EB%B3%B8%EC%A0%81%EC%9C%BC%EB%A1%9C-%EB%B3%80%ED%95%98%EA%B3%A0-%EC%9E%88%EC%8A%B5%EB%8B%88%EB%8B%A4-activity-7331843118981402625-OFn7). I was using Appium MCP to write mobile tests at the time.

[A week later, on May 31, I added two tools to my Appium MCP project.](https://github.com/kimkitae/appium-mcp/commit/5d3b65f735f7a90999d2e3ff511a4d6e77617dbb) One let the assistant inspect a screenshot alongside the structure of the screen. The other let it tap the phone at coordinates it picked.

Here’s one of the cases I had to account for when testing that second tool. Say I pick a spot 40 across and 60 down in a screenshot from a 2× display. The tap has to go to 20, 30, because the screenshot is measured in pixels and the iPhone takes touches in points. At 2×, one point is two pixels in each direction, so both numbers get divided by two.

Today [Phone Harness](https://github.com/phone-harness/phone-harness) can read and control an iPhone mirrored to a Mac. While revisiting this project, I lined up the two repository histories. [The first Phone Harness commit](https://github.com/phone-harness/phone-harness/commit/22abed41df1ce5862b289e06e5534bc72704b21d) is dated August 7, 2026. That’s 14 months after I added those two tools.

![I wrote about using Appium MCP on May 24, 2025 and implemented screen inspection and taps on May 31. The first Phone Harness commit came on August 7, 2026.](/assets/img/posts/renewal/field-dec-priority-en.svg)

## Why ask an AI to find one button?

I can usually see what to tap as soon as I open the app. To write a test, though, I need a way to find that same control the next time the app opens. That’s what a locator gives me.

I used to walk through the screens and inspect the elements myself. When I was [running tests across several phones](/en/posts/mobile-automation/), I’d often find out during a run that an app change had left the old button name out of date.

For new tests, I asked the assistant to find the control on the screen in front of me. When maintaining a test, I used MCP to update locators and check whether existing ones still worked. Sometimes I wanted a list of every text element on a screen and a way to locate each one.

![A reconstructed Settings screen showing the History icon and the information needed to find it again](/assets/img/posts/renewal/field-dec-appium-history-en.svg)

*I drew this fictional screen around the request I’d shared in May.*

## The tap needed half the coordinates

Before the assistant could inspect a screen in [my appium-mcp project](https://github.com/kimkitae/appium-mcp), we had to settle a question that comes up as soon as there’s more than one test phone. [Which device should it connect to?](https://github.com/kimkitae/appium-mcp/commit/efe36e5ed272499116032c2ed75a12a7b7ee391b) Once I’d chosen one, the assistant could use [the screenshot and the screen structure together](https://github.com/kimkitae/appium-mcp/commit/5d3b65f735f7a90999d2e3ff511a4d6e77617dbb) to find the button.

I tried two different places to handle the conversion.

In [a test I added on June 11](https://github.com/kimkitae/appium-mcp/pull/46), I asked for a tap at 40 across and 60 down on a 2× display. The test passed only if the driver received **20 across and 30 down**. For a swipe, I had to get both the starting point and the destination right.

![On a sample 2× display, 40 by 60 pixels in a screenshot maps to a tap at 20 by 30 points](/assets/img/posts/renewal/field-dec-appium-coordinates-en.svg)

*The numbers come from the mock test. They aren’t measurements from a physical phone.*

In June I kept the original screenshot and converted the coordinates just before tapping. [On December 29](https://github.com/kimkitae/appium-mcp/commit/833f8d4a4e16fbac3ece631506b459717ae1a728), I changed the iOS side to resize the image to match the points used for touch input. Now I could use the position picked from the image without dividing it again.

[The next day I trimmed the element list and compressed the images](https://github.com/kimkitae/appium-mcp/commit/9c48d2b22ad9e140d3093cf4f402e79913160e0b). I’d started by making it easy to fetch a whole screen. By the end of the year I was asking whether I needed an image for every button I could already identify from the text.

## Pause at 13 seconds and there’s another test to write

When I first published this article in July 2025, I walked through connecting [Mobile Next’s Mobile MCP](https://github.com/mobile-next/mobile-mcp) to Cursor and Claude Desktop. Parts of my repository also draw on that project. The player below uses the link to **Mobile Next’s public demo** shared by both repositories.

<video controls playsinline preload="metadata" aria-label="Mobile Next demo. An agent opens the first YouTube result that meets a view-count requirement." style="width:100%;height:auto;aspect-ratio:16/9;background:#102129;border-radius:10px" src="https://github.com/user-attachments/assets/c4e89c4f-cc71-4424-8184-bdbc8c638fa1"></video>

[Open the video separately](https://github.com/user-attachments/assets/c4e89c4f-cc71-4424-8184-bdbc8c638fa1) · 42 seconds · No audio

**Around six seconds in**, the request is to search YouTube for Linus Tech Tips videos about MacBooks and open the first one with more than a million views.

**Pause at 13 seconds.** The first result has 2.1 million views. The second has 1.6 million. **Around 17 seconds**, the first video opens.

This is where an old testing habit kicks in. Whether an agent checked the view counts or simply tapped the top result, I’d be looking at exactly the same screen.

In May 2025 I didn’t hand over the whole test to AI. The assistant could find and tap a button, and I still had to decide what values to put on the screen and what had to happen for the test to pass.

If I wrote just one test for this scene, I’d drop the first video’s count from 2.1 million to 800,000 and leave the second at 1.6 million. **The second video is now the one that has to open for the test to pass.** An assistant that always taps the top result would fail.
