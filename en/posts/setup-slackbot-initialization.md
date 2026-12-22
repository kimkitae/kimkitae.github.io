---
layout: post
title: "The tasks I kept forgetting were good candidates for a Slack bot"
author: KimKitae
date: 2024-09-25 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/setup-slackbot-initialization/
translation_url: /posts/setup-slackbot-initialization/
description: "A button that gives no visible change invites a second click. For a test-data button, that second click could create a second order. If I rebuilt this today, I would start with what the person clicking sees while the job is still running."
categories: [Automation, SlackBot]
tags: [SlackBot]
---

I remembered the jobs I did every day. It was the occasional ones that sent me back to the guide. When someone in another department asked how to do one, I’d have the same guide open while I explained it. That is why the path from a customer order to merchant acceptance went into Slack.

By the time I wrote up my Slack setup in 2024, I’d spent about five years building and running bots. This was the problem I wrote about before I got to the setup screens.

## How far should I take a test order?

Suppose you need an order. You might want to see what the customer sees just after placing it. Or you might need the screen that appears once the merchant accepts it. “Make me an order” leaves the stopping point open.

One of the jobs I gave the bot covered the path from a completed customer order to merchant acceptance. I built forms so people could choose a task and enter the details in Slack, and they could prepare test points there, too. Choosing where the order should stop mattered as much as creating it.

![Preparing a test order · example. Customer, Merchant, Afterwards](/assets/img/posts/renewal/field-dec-setup-slackbot-initialization-1-en.svg)

*A reconstruction using sample tasks. One order can serve several different checks.*

## The button changed how we connected

A click in Slack had to reach a computer inside the company. Opening a route into that network was difficult at the time. I moved to Socket Mode so the bot could initiate the connection to Slack and receive actions over it. Once the connection direction changed, the click could arrive. The next question was how to handle the request and show what happened.

I also let people start tests from Slack and set up runs triggered by messages. When they finished, a summary went back to the channel. I made the service available across the division.

![What the person clicking needs. Receipt · Did my request arrive? / Progress · Is that job already running? / Outcome · Which item actually changed?](/assets/img/posts/renewal/field-setup-slackbot-initialization.en.svg)

*What I’d want someone to see today if they pressed the same button twice.*

The line left behind when the form closes also needs work. If all it says is “Done,” I’m back to explaining the steps. Did the customer place the order, or did the merchant accept it too? A better version would show that the same request is already running when someone clicks twice, then leave the changed item and its outcome when work finishes.

I wrote separately about [using Slack to answer questions about existing tests](/en/posts/quick-start-rag-and-llm-for-automation/).
