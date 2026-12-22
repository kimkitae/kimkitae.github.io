---
layout: post
title: "118 passes, two failures. Would you ship today?"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/testing2/
translation_url: /posts/testing2/
description: "I wrote two fictional daily reports from the same results. In the second one, the sentence that mattered most for shipping never entered the pass count."
categories: [Testing]
tags: [Testing]
---

We ran 120 tests today. We passed 118, failed two and filed two defects.

The first report stayed close to the run summary. After reading [Michael Bolton’s June 28, 2018 post on DevelopSense](https://developsense.com/blog/2018/06/test-cases-and-coverage), I wrote a second version with the same numbers and added the line the count leaves out. I made up both reports to show the difference.

## Keep the count

We passed 118 of 120 tests. Both failures are wording problems on the help screen. What I couldn’t check is whether an order survives a lost connection right after payment approval. Our test environment gave us no way to interrupt the connection at that moment.

![What the count leaves out. Run summary · 118 of 120 passed / Open risk · A disconnect after payment / Obstacle · No way to trigger it at approval](/assets/img/posts/renewal/field-testing2.en.svg)

*Both reports are invented examples. The untested risk is absent from the two failures.*

In the second report, the line I keep coming back to sits at the end and never shows up in the run count. Without a way to reproduce that moment after approval, running the same list again leaves the same gap.

## The line I’d keep in the next report

Bolton separates a document full of test cases from the work of examining the product. I read him as saying to start with what could be risky in the product, then lay out how far we actually looked.

In this example, my next request is separate from fixing the two defects. I would ask for a way to create that exact interruption after payment approval. If a reader can see why I’m asking, that line does more for the decision than the pass rate.
