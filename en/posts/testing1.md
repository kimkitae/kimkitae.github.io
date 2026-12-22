---
layout: post
title: "The two screens I’d show a colleague before filing a bug"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/testing1/
translation_url: /posts/testing1/
description: "In a made-up shopping app, the new delivery address is saved in the address book, yet the order still shows the old one. Before writing anything about those two screens, I tried putting one line I’d read on Ministry of Testing to work."
categories: [Testing]
tags: [Testing]
---

The [Ministry of Testing community thread](https://club.ministryoftesting.com/t/99-things-you-can-do-to-become-a-better-software-tester/17923) began in 2018 and was still growing when I read it in 2021. One contributor advised testers against treating developers as adversaries.

Read only as a reminder to be nice, that advice does nothing for me once I’m staring at a report. So I moved the advice to the moment right before the first line of the bug gets written.

## The address saved. The order still shows the old one.

Take a made-up shopping app and change the default delivery address. Reopen the address book and the new address is there. Open an order you already paid for and the old address is still there. Write “Address change didn’t take effect” as the title and your colleague still has no way to know which of those screens you meant.

![Which address should change?. Address book · The saved default / An existing order · The address on this purchase / The next order · The default offered at checkout](/assets/img/posts/renewal/field-testing1.en.svg)

*One fictional address change, considered across three screens.*

So I’d put the address book and the order detail side by side, then add when the order was paid for and when the address changed. A confirmed order silently rerouting itself can be its own problem.

## A question that locates the disagreement

I’d put one question to a teammate. “Which order should be the first to use a change in the address book?” A developer and a product planner can each write down their own rule and see quickly whether they match. When they differ, it’s clearer what to test next.

Suppose the answer is “starting with the next order.” Now I have a third screen to check. When I start a new order, which address comes up first? One question for a colleague could add a screen I hadn’t even opened.
