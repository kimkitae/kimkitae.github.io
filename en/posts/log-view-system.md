---
layout: post
title: "I reused my test-phone server to build a log viewer"
author: KimKitae
date: 2024-09-15 12:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/log-view-system/
translation_url: /posts/log-view-system/
description: "Say I pause a log viewer to read one line, and two more reach the server in the meantime. Where should they come from when I press play?"
categories: [Automation, TestPlatform]
tags: [TestPlatform]
---

I reused the web server setup from [my test-phone dashboard](/en/posts/sms-management-system/) for a second tool. This time I wanted to see the logs from the automation tools I was running.

I already had an API server. A full monitoring system felt like too much for the few lines I wanted to read, so I taught that server to accept logs.

## My first plan was a direct write

It would have been simple to write to the database as each request arrived. I wondered what would happen to incoming requests if several tools sent a burst of logs and each had to wait on storage.

So I put Kafka in front and had a separate process consume the entries in order. I’ll admit I had also wanted a reason to try Kafka. No benchmark showed the direct write was slow enough to replace.

![The path of one log entry · API server / Storage worker / Live view](/assets/img/posts/renewal/field-dec-log-view-system-1-en.svg)

*In my viewer, an entry went into storage before I sent it to a live screen.*

I kept the service names in Redis so I could pick one on screen. Each entry went into MariaDB first, then out to the live view through Redis Pub/Sub. If a line went missing on screen, I could go and check the database for it.

## Hold on, I was reading that

In a busy live view the line you want quickly scrolls away. I added a pause button. The server kept collecting logs while I read.

If resume showed only lines arriving from that moment, I would lose everything that happened while I read. So whenever I resumed or changed the tag filter, the viewer queried the database again for the selected service.

![While the viewer is paused. Display · Stop adding new lines / Server · Keep recording incoming events / Resume · Read the saved history again](/assets/img/posts/renewal/field-log-view-system.en.svg)

*When I resumed, stored history filled in what had passed while the screen was paused.*

Here’s a fictional order test. I pause on the line that says “Started.” Two more entries arrive and go into storage, “Payment complete” and “Receipt failed.” On resume, both come back from history. Selecting the receipt tag queries that history again and leaves me with just the last line.

If a missing line comes back from history, I know it at least reached storage. Then I can check live delivery and the screen filters first. [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) alone can't replay what was sent while the connection was down.

On the phone dashboard I started with the latest message. Now imagine placing the order again in the example above because the only line you saw was "Receipt failed." You'd miss that the payment had already gone through one line earlier. Those two lines explain why I paired the pause button with a history lookup.
