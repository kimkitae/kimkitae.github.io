---
layout: post
title: "118 passes, two failures. Would you ship today?"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/testing2/
translation_url: /posts/testing2/
description: "I wrote two fictional daily reports from the same results. The pass and fail counts stay put, and the second report adds a risk that the run count never shows."
categories: [Testing]
tags: [Testing]
---

Here is the first made-up report. We ran 120 tests today. We passed 118, failed two and filed two defects.

That first report stops at the run summary. After reading [Michael Bolton’s June 28, 2018 post on DevelopSense](https://developsense.com/blog/2018/06/test-cases-and-coverage), I wrote a second version with the same numbers and used two sentences for what the count leaves out. I made up both reports to show the difference.

## Keep the count

We passed 118 of 120 tests. Both failures are wording problems on the help screen. What I couldn’t check is whether an order survives a lost connection right after payment approval. Our test environment gave us no way to interrupt the connection at that moment.

![What the count leaves out. Run summary · 118 of 120 passed / Open risk · A disconnect after payment / Obstacle · No way to trigger it at approval](/assets/img/posts/renewal/field-testing2.en.svg)

*Both reports are invented examples. The untested risk is absent from the two failures.*

In the second report, I keep coming back to the last two sentences. Nothing in them shows up in the run count. If we can't reproduce that moment after approval, running the same list again leaves the same gap.

## What I'd keep in the next report

![A question outside the pass rate. Before · Review the order at checkout · An illustrative payment flow. Approval · Cut the connection here · Unavailable in the test environment. Reopen · Is the paid order still there? · The report cannot tell us](/assets/img/posts/renewal/field-polish-release-en.svg)

*Example  ·  Untested cases are missing from the count.*

Bolton separates a document full of test cases from the activity of testing. I read him as saying to start with what could be risky in the product, then write down how far we actually checked.

With this report alone, I’d hold off on the release decision. Fixing the two help messages would still leave me wondering whether a paid order could disappear. I’d ask for a way to cut the connection just after approval, reopen the app and look for the order.
