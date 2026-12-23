---
layout: post
title: "The tasks I kept forgetting were good candidates for a Slack bot"
author: KimKitae
date: 2024-09-25 12:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/setup-slackbot-initialization/
translation_url: /posts/setup-slackbot-initialization/
description: "When someone asked me for a test order, I first had to settle whether it should stop right after checkout or go on to merchant acceptance."
categories: [Automation, SlackBot]
tags: [SlackBot]
---

I remembered the jobs I did every day. It was the occasional ones that sent me back to the guide. When someone in another department asked how to do one, I’d have the same guide open while I explained it. That is why the path from a customer order to merchant acceptance went into Slack.

When I wrote up my Slack setup in 2024, I’d spent about five years building and running bots. I put this problem ahead of the setup screens in that post.

## How far should I take a test order?

Suppose you need an order. You might want to see what the customer sees just after placing it. Or you might need the screen that appears once the merchant accepts it. “Make me an order” leaves the stopping point open.

One of the jobs I gave the bot covered the path from a completed customer order to merchant acceptance. People who needed data could choose a task in Slack and fill in a form. They could prepare test points there too. For an order, we also had to settle how far it should go.

![Preparing a test order · example. Customer, Merchant, Afterwards](/assets/img/posts/renewal/field-dec-setup-slackbot-initialization-1-en.svg)

*A reconstruction using sample tasks. One order can serve several different checks.*

## The button changed how we connected

A click in Slack had to reach a computer inside the company. Opening a route into that network was difficult at the time. I moved to Socket Mode so the bot could initiate the connection to Slack and receive actions over it. Once the connection direction changed, the click could arrive. The next question was how to handle the request and show what happened.

Orders weren’t the only job I gave the bot. A Slack command or message could start regression tests, and the bot posted a summary to the channel when they finished. I extended its use to the whole division.

![What the person clicking needs. Receipt · Did my request arrive? / Progress · Is that job already running? / Outcome · Which item actually changed?](/assets/img/posts/renewal/field-setup-slackbot-initialization.en.svg)

*What I’d want someone to see today if they pressed the same button twice.*

I’d also fix the line left behind when the form closes. If all it says is “Done,” I’m back to explaining how far the order got. Did the customer place the order, or did the merchant accept it too? When someone clicks twice, I’d first show that the same request is already running. Once the work finishes, I’d leave a note of which item changed and how.

I wrote separately about [using Slack to answer questions about existing tests](/en/posts/quick-start-rag-and-llm-for-automation/).
