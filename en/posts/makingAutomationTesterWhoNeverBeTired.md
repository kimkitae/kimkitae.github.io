---
layout: post
title: "I assembled a machine to tap a phone. I never finished the test."
author: KimKitae
date: 2024-07-31 15:52:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/makingAutomationTesterWhoNeverBeTired/
translation_url: /posts/makingAutomationTesterWhoNeverBeTired/
description: "An unfinished XY plotter experiment left me with a smaller first trial in mind."
categories: [Automation, Testing]
tags: [Testing, Appium]
---

I pictured a machine beside each phone, running tests day and night. A mechanical finger would tap the screen. I got as far as assembling the hardware. I never finished connecting the software to run an entire test.

## Why I wanted a machine on the desk

I wanted to cut down on repetitive checks across payment methods. Some parts were difficult to observe through the screen information available to the test. The computer running our automation was also under heavy load. I bought and assembled an off-the-shelf XY plotter to explore moving some work to a separate device.

There was a considerable distance between a mechanism that could move and one that could reliably touch what I intended.

![A physical tap experiment. Assembled · A plotter and its moving parts / Still to test · Can it hit the same spot again? / Still to connect · The motion and the app’s response](/assets/img/posts/renewal/field-makingAutomationTesterWhoNeverBeTired.en.svg)

*I finished only the first stage. The other two are questions for a future trial.*

## I’d start again with one dot

I’d put a dot on a practice screen of my own. After one successful tap, I’d take the phone out of its holder and put it back. Could I hit the dot again? If reseating the phone changes the result, I have little reason to string together a long scenario.

Next I’d check two events separately. Did the mechanism finish moving? Did the app register the tap? Waiting longer will never turn a missed tap into a hit.

## What the assembly left me thinking about

I wanted a tireless tester. If someone has to stand beside it after every failure, checking the mount and then the app, I’ve simply moved the work. Before buying another machine, I’d want one that could leave enough evidence for me to explain a single failure without being there.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
