---
layout: post
title: "Two clicks on a Slack button should still mean one job"
author: KimKitae
date: 2024-09-25 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/setup-slackbot-initialization/
translation_url: /posts/setup-slackbot-initialization/
description: "A test-support bot, a connection constraint and the feedback I’d design around a second click."
categories: [Automation, SlackBot]
tags: [SlackBot]
---

I built Slack bot actions for test setup, including processing orders and adding points. A button in a familiar channel is convenient. It also invites a second click when nothing seems to happen.

## Getting the click into the building

At the time we couldn’t readily open an inbound route from Slack to a computer on the company network. I moved to Socket Mode. The bot could initiate the connection to Slack and receive button actions over that connection.

That let me receive the click. It left a separate question about what the person who clicked should see.

## If I had one line beside the button

Imagine processing a test order. If I show “Done” on receipt and the work fails later, the person will believe it succeeded. If the message stays unchanged until the job finishes, I’m asking for a second click.

![What the person clicking needs. Receipt · Did my request arrive? / Progress · Is that job already running? / Outcome · Which item actually changed?](/assets/img/posts/renewal/field-setup-slackbot-initialization.en.svg)

*The sequence I’d put in the space the button occupied if I were building it again.*

I’d acknowledge the request first. A repeated request would point back to the job in progress. The final message would name the test order and the change that actually took effect. I’d also check who may change that order separately from who can see the channel.

That’s the design I’d bring to the old project now. Before naming a new button, I’d write the reply that would give someone enough confidence to leave it alone after one click.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
