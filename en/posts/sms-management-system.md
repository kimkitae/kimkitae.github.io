---
layout: post
title: "How looking for a test phone turned into building a dashboard"
author: KimKitae
date: 2024-09-12 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/sms-management-system/
translation_url: /posts/sms-management-system/
description: "What started as a small Android app grew into Slack alerts, a shared device dashboard and a way for automated tests to check for a message."
categories: [Automation, TestPlatform]
tags: [Testing, TestPlatform]
---

Whenever a test reached the point where a verification text was due, I’d go looking for the phone. Easy enough if I had it. If a colleague did, I had to ask whether the message had arrived and wait for a reply.

That got old. The test had made it this far on its own and now it was waiting for a person to read a text.

## The first version was an Android app

I made a small app that notified a designated Slack channel when a message arrived on a test phone. Whoever had the phone, I could check from the computer where I was working.

As we added phones, I wanted to see them together. I built a web server and went back to the Android app. Each device could now be registered with a note about its purpose, the person responsible for it and the Slack channel for its alerts.

![Two fictional test phones with the same last message time. One has lost its connection to the server.](/assets/img/posts/renewal/field-dec-sms-board-en.svg)

*I reconstructed a few fields from the dashboard with fictional devices. Phone numbers and message contents are omitted.*

I’d put the last arrival time and the connection status in separate fields. Both phones above last received a message at the same time. If nothing new appeared now, I’d check with the person responsible for the second phone first. With the app disconnected from the server, a text could reach that phone without ever appearing on my screen.

Looking back, the field for the person responsible still makes me smile. I built the app because I was tired of asking colleagues to read me a message. Then I made a screen that tells me whom to ask. Asking someone to check one disconnected phone feels quite different from asking them to read every text.

## Adding one more phone

Every new device needed the app. For a small internal tool, I kept distribution simple. Jenkins checked for changes every five minutes and built the server and Android app when it found an update. I put the installer right on the management page.

A spare phone sitting in a drawer with a SIM in it could now join the pool. I kept the Slack alerts alongside the dashboard. One thing I like about having both is that I don’t have to keep the page open while waiting for a single message.

## What happens when a test reads just one field?

I added a lookup API so an automated test could check for a recent message. The screen showed several fields. The test wanted just one of them, the latest value to arrive.

![Two imaginary tests share a number. The second request gets a reply first. The first request gets the most recent reply.](/assets/img/posts/renewal/field-dec-sms-order-en.svg)

*An example with two requests and the replies arriving in reverse order.*

I know which phone I just used, and I can see the time and the connection status together. Even with that context, if two requests overlap I can’t tell which one a reply belongs to just because it arrived last. The tool kept one current value per number.

If I were scheduling parallel tests with it today, **I’d give one test at a time the use of a number.** Sharing a pool of phones is useful. Sharing the same number at the same instant costs me the one assumption that made the lookup useful.

I reused the web server setup when I built [a log viewer](/en/posts/log-view-system/). This time I wanted to pause the screen and still be able to read the lines that came in while I was away. On the message screen, a new value displaced the old one. For the log viewer I added a database so I could get those earlier lines back.
