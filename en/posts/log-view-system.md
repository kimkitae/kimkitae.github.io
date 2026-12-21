---
layout: post
title: "I paused my log viewer. The server kept writing."
author: KimKitae
date: 2024-09-15 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/log-view-system/
translation_url: /posts/log-view-system/
description: "A small viewer for automation logs taught me to ask where a missing line should reappear."
categories: [Automation, TestPlatform]
tags: [TestPlatform]
---

With several automation tools running, I often wanted a single line. Where had that last run stopped? A full monitoring stack felt like a lot to bring in for that question, so I built a small log viewer.

The best way to explain it is the pause button. Freeze a fast-moving screen for a moment. Where do the lines that arrive in the meantime go?

## What survives a pause

My viewer stored each entry before sending it out live. Pausing stopped the screen from adding lines. The server kept saving them. Resuming queried the stored history.

![While the viewer is paused. Display · Stop adding new lines / Server · Keep recording incoming events / Resume · Read the saved history again](/assets/img/posts/renewal/field-log-view-system.en.svg)

*The source of the lines after a pause was the history store. The frozen screen didn’t have to hold every entry.*

That order helps me investigate a missing line. If it appears in a later query, I know it reached storage. I’d look at live delivery and display filters first. If it’s missing from history too, I’d work back through ingestion and storage. [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/), which I used for live delivery, can’t replay a gap in a subscription.

## Why a small viewer had Kafka in it

I’d considered writing directly to storage in the server handling requests. I was worried that a burst of logs would leave incoming requests waiting on writes. I put Kafka in between and moved storage and delivery to a separate worker. I’d also been curious about Kafka and wanted to try it on a real project.

Today I’d ask how much delay we could tolerate at the busiest moment. For a small stream with a single consumer, an extra system to operate might cost more than it earns. What I’d keep is a clear answer to where the missing lines will come from when I press resume.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
