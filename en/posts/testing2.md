---
layout: post
title: "118 passes, two failures. Would you ship today?"
author: KimKitae
date: 2021-01-16 00:34:00 +0800
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/testing2/
translation_url: /posts/testing2/
description: "I wrote two fictional test reports with the same numbers after reading Michael Bolton on coverage."
categories: [Testing]
tags: [Testing]
---

We ran 120 tests today. We passed 118, failed two and filed two defects.

That’s my first fictional daily report. Thinking back to [Michael Bolton’s June 28, 2018 post on DevelopSense](https://developsense.com/blog/2018/06/test-cases-and-coverage), I wrote a second version without changing the numbers.

## Keep the count

We passed 118 of 120 tests. Both failures concern wording on the help screen. We couldn’t check whether an order survives a lost connection immediately after payment approval. Our test environment gave us no way to interrupt the connection at that moment.

![What the count leaves out. Run summary · 118 of 120 passed / Open risk · A disconnect after payment / Obstacle · No way to trigger it at approval](/assets/img/posts/renewal/field-testing2.en.svg)

*Both reports are invented examples. The untested risk is absent from the two failures.*

My eye goes straight to the last two sentences. Neither contributed to the run count. Running the same list again would leave exactly the same gap.

## The line I’d keep in the next report

Bolton distinguishes a document containing test cases from the activity of testing. I read his argument as an invitation to start with what could go wrong in the product and then map what we actually explored.

In this example, alongside fixing those two defects, I’d ask for a way to create that precise interruption after payment. If the reader understands why I need it, that line has done more for the decision than the pass rate could.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
