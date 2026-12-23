---
layout: post
title: "The two screens I’d show a colleague before filing a bug"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/testing1/
translation_url: /posts/testing1/
description: "In a made-up shopping app, the new delivery address is saved in the address book, yet the order still shows the old one. Before writing anything about those two screens, I tried putting one line I’d read on Ministry of Testing to work."
categories: [Testing]
tags: [Testing]
---

The [Ministry of Testing community thread](https://club.ministryoftesting.com/t/99-things-you-can-do-to-become-a-better-software-tester/17923) began in 2018 and was still growing when I read it in 2021. One contributor advised testers against treating developers as adversaries.

If I read that advice only as a reminder to be nice, it doesn’t help me when I’m actually writing a bug report. So I moved it to the moment just before I type the first line.

## The address saved. The order still shows the old one.

Say I change the default delivery address in a made-up shopping app. I reopen the address book and the new address is there. Then I open an order I’ve already paid for, and it still has the old one. If I title the bug “Address change didn’t take effect” and stop there, my colleague can’t tell which of those screens I mean.

![Which address should change?. Address book · The saved default / An existing order · The address on this purchase / The next order · The default offered at checkout](/assets/img/posts/renewal/field-testing1.en.svg)

*One fictional address change, considered across three screens.*

So I’d put the address book and the order detail side by side, then add when the order was paid for and when the address changed. It could be a problem if a confirmed order changed its address automatically.

## A question that locates the disagreement

I’d put one question to a teammate. “Which order should be the first to use a change in the address book?” A developer and a product planner can each write down their own rule and see quickly whether they match. When they differ, it’s clearer what to test next.

![When does the new address apply?. First · Pay for an order · The order keeps the old address. Then · Change the default address · The address book shows the edit. Next check · Start a new order · Which address appears first?](/assets/img/posts/renewal/field-polish-address-en.svg)

*Example  ·  Decide when the change should take effect.*

Suppose the answer is “starting with the next order.” Now I have a third screen to check. When I start a new order, which address comes up first? One question for a colleague could bring a screen I hadn’t even opened into the test.
