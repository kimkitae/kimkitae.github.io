---
layout: post
title: "I reused my test-phone server to build a log viewer"
author: KimKitae
date: 2024-09-15 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/log-view-system/
translation_url: /posts/log-view-system/
description: "I pause the log viewer to read one line. Two more arrive at the server while I’m reading. Where should they come from when I press play?"
categories: [Automation, TestPlatform]
tags: [TestPlatform]
---

I reused the web server setup from [my test-phone dashboard](/en/posts/sms-management-system/) for a second tool. This time I wanted to see the logs from the automation tools I was running.

I already had an API server. Setting up a full monitoring system felt expensive for the few lines I wanted to read, so I added a way to receive logs to the server I had.

## My first plan was a direct write

It would have been simple to write to the database as each request arrived. I wondered what would happen to incoming requests if several tools sent a burst of logs and each had to wait on storage.

So I put Kafka in front and had a separate process consume the entries in order. I’ll admit I had also wanted a reason to try Kafka. No benchmark showed the direct write was slow enough to replace.

![The path of one log entry · API server / Storage worker / Live view](/assets/img/posts/renewal/field-dec-log-view-system-1-en.svg)

*In my viewer, an entry went into storage before I sent it to a live screen.*

I kept a list of service names in Redis so I could choose a service on screen. I saved entries in MariaDB and used Redis Pub/Sub for live delivery. That order gave me somewhere to look when a line went missing.

## Hold on, I was reading that

In a busy live view the line you want quickly scrolls away. I added a pause button. The server kept collecting logs while I read.

If resume showed only lines arriving from that moment, I would lose everything that happened while I read. So whenever I resumed or changed the tag filter, the viewer queried the database again for the selected service.

![While the viewer is paused. Display · Stop adding new lines / Server · Keep recording incoming events / Resume · Read the saved history again](/assets/img/posts/renewal/field-log-view-system.en.svg)

*When I resumed, stored history filled in what had passed while the screen was paused.*

Here’s a fictional order test. I pause on the line that says “Started.” Two more entries arrive and go into storage, “Payment complete” and “Receipt failed.” On resume, both come back from history. Selecting the receipt tag queries that history again and leaves me with just the last line.

If the line reappeared, at least I knew it had reached storage. I could look at delivery and filters first. [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) alone couldn’t replay a gap in the connection.

On the phone dashboard I looked at the latest message first. Imagine placing the order again because the only line you saw in this example was “Receipt failed.” The line just before it said the payment went through. Those two lines explain why I paired the pause button with a history lookup.
