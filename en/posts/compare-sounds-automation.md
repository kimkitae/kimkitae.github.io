---
layout: post
title: "I found the notification sound over the TV. What had passed?"
author: KimKitae
date: 2024-08-01 14:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/compare-sounds-automation/
translation_url: /posts/compare-sounds-automation/
description: "An audio match made me reconsider how much a mobile test could claim about a listener’s experience."
categories: [Automation, Testing]
tags: [Testing, Automation]
---

The notification sound matched even with a television playing and my family talking in the background. That was one observation from my experiment with audio fingerprints. Reading it again, the part that matters most to me is where I made it.

## An action that leaves no trace on screen

If a label changes after a tap, I can compare two screens. A chime comes and goes. I compared a reference sound with the audio in a recording instead.

Suppose the test reports no match. The app may have stayed silent. A video with no audio at all could give me the same result. A beautifully captured screen tells me very little about whether I captured any sound.

![Three questions about a sound. Recording · Could this file capture audio? / Recognition · Can I rule out a different chime? / Scope · What does the result establish?](/assets/img/posts/renewal/field-compare-sounds-automation.en.svg)

*I’d check the recording itself before comparing chimes.*

## What I’d record next

I’d go back to the same room and record the TV and conversation with the target chime turned off. Then I’d play a different notification of similar length. If either file produced a match, I’d have to reconsider what that first success meant.

Those are controls I’d add today. The original observation can’t tell me how accurate the check would be on other devices or in other rooms.

I’d keep the wording of the report narrow. “The target sound was detected in the recording.” Whether somebody saw the notification or the underlying task finished would need evidence of its own.

*One correction to my earlier notes. I linked a different project with the same name. The audio fingerprinting project is [this version of Dejavu](https://github.com/worldveil/dejavu).*

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
