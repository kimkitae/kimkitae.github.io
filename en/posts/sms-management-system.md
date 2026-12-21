---
layout: post
title: "I put test messages in one place. Whose message was I looking at?"
author: KimKitae
date: 2024-09-12 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/sms-management-system/
translation_url: /posts/sms-management-system/
description: "A small internal tool made the newest message easy to find. Two concurrent tests exposed a question the display couldn’t answer."
categories: [Automation, TestPlatform]
tags: [Testing, TestPlatform]
---

Every time I needed a verification text, I had to find a test phone or ask the colleague holding it. An automated scenario could run on its own right up to the point where it had to wait for a person. I built a small internal tool to let us check test messages briefly in one place.

## The convenience of a single result

For each phone number my view kept the most recent arrival. That was easy to read when checking one request at a time. I saw the limitation when I sketched two tests running together.

Suppose they share a number. A requests first but its message is delayed. B requests second and its message arrives first. Just before B reads the screen, A’s message arrives. The newest item now belongs to A.

![Two tests share a number. First · Test A makes a request / Next · Test B makes a request / Later · A’s message arrives last](/assets/img/posts/renewal/field-sms-management-system.en.svg)

*An invented sequence with no real phone numbers or message contents.*

The screen has done exactly what I asked. It shows the latest value. It can’t tell me whether that value belongs to the request in front of me. Shortening the retention period changes nothing if both messages arrive inside it.

## Where I’d draw the line today

Helping someone check for an arrival without hunting down a phone is one job. Letting a parallel test identify its own result is another. I’d need evidence linking the result to that run before trusting the tool with the second job. Without it, I’d keep runs on the same number apart.

Even the retention period differed between the explanation and the implementation example in my old notes. I can’t establish the live setting from those notes alone. I’d check both what disappears over time and whether I can tell the requests apart while they’re still there.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
