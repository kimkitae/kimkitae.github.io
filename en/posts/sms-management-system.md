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

When an automated test stopped at the verification text, I went looking for the phone first. If I had it, I could check right away. If a colleague had it, I asked whether the message had arrived and waited for an answer.

The page I eventually built still has a field for the person looking after each phone. I’d started this project to stop bothering that very person. Why keep their name on the page?

## The first version was an Android app

I made a small app that notified a designated Slack channel when a message arrived on a test phone. Whoever had the phone, I could check from the computer where I was working.

As we added phones, I wanted to see them together. I built a web server and went back to the Android app. Each device could now be registered with a note about its purpose, the person responsible for it and the Slack channel for its alerts.

![Two fictional test phones with the same last message time. One has lost its connection to the server.](/assets/img/posts/renewal/field-dec-sms-board-en.svg)

*I reconstructed a few fields from the dashboard with fictional devices. Phone numbers and message contents are omitted.*

I’d put the last arrival time and the connection status in separate fields. Both phones above last received a message at the same time. If nothing new appeared now, I’d check with the person responsible for the second phone first. With the app disconnected from the server, a text could reach that phone without ever appearing on my screen.

At first I needed a colleague to read me each message. With the dashboard I could ask them to check the one phone that had gone offline. Same colleague, very different reasons to pick up the phone.

## Adding one more phone

Every new device needed the app. For a small internal tool, I kept distribution simple. Jenkins checked for changes every five minutes and built the server and Android app when it found an update. I put the installer right on the management page.

A spare phone sitting in a drawer with a SIM in it could now join the pool. I kept the Slack alerts alongside the dashboard. One thing I like about having both is that I don’t have to keep the page open while waiting for a single message.

## What happens when a test reads just one field?

I added a lookup API so an automated test could check for a recent message. The screen showed several fields. The test wanted just one of them, the latest value to arrive.

![Two imaginary tests share a number. The second request gets a reply first. The first request gets the most recent reply.](/assets/img/posts/renewal/field-dec-sms-order-en.svg)

*An example with two requests and the replies arriving in reverse order.*

When I look myself, I know which phone I just used, and I can see the time and connection status together. But in the example above, if two requests for the same number overlap, the latest arrival alone does not tell me which request it answers. The lookup API kept one current value per number.

So if I were scheduling parallel tests with it today, **I would give each number to one test at a time.** Several people can share a pool of phones. Two tests using the same number at the same instant, however, break the assumption behind keeping one latest value.

I reused the web server setup when I built [a log viewer](/en/posts/log-view-system/). This time I wanted to pause the screen and still be able to read the lines that came in while I was away. On the message screen, a new value displaced the old one. For the log viewer I added a database so I could get those earlier lines back.
