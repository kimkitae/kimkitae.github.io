---
layout: post
title: "The two screens I’d show a colleague before filing a bug"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/testing1/
translation_url: /posts/testing1/
description: "A Ministry of Testing reading note about changing an address and disagreeing over what should happen next."
categories: [Testing]
tags: [Testing]
---

The [Ministry of Testing community thread](https://club.ministryoftesting.com/t/99-things-you-can-do-to-become-a-better-software-tester/17923) began in 2018 and was still growing when I read it in 2021. One contributor advised testers against treating developers as adversaries.

As a general reminder to get along, it leaves me with little to do when I sit down to file a bug. So I tried putting the advice to work just before writing a report.

## The address saved. The order still shows the old one.

Imagine changing your default delivery address in a shopping app. Reopen the address book and the new address is there. Open an order you’ve already paid for and the old address remains. If I write “Address change didn’t take effect,” which screen will my colleague open first?

![Which address should change?. Address book · The saved default / An existing order · The address on this purchase / The next order · The default offered at checkout](/assets/img/posts/renewal/field-testing1.en.svg)

*One fictional address change, considered across three screens.*

I’d show the address book and the order details together. Then I’d give the order of events, payment first and the address change second. Automatically rerouting a confirmed order could itself be a serious problem.

## A question that locates the disagreement

“Which order should be the first to use a change in the address book?” A developer and a product planner can compare their answers. If the answers differ, I have a much clearer idea of what to test next.

That’s what I took from the thread. Before putting my verdict in the bug title, I want to find the point where two people could look at the same screens and reasonably disagree.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
