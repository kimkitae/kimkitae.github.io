---
layout: post
title: "The file I was least willing to delete in an AI coaching system"
author: KimKitae
date: 2026-12-21 10:07:18 +0800
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/ax-field-notes-02-ai-coaching/
translation_url: /posts/ax-field-notes-02-ai-coaching/
description: "A lesson recording can reach the server even when the reply never reaches the classroom. I needed a way to decide when it was safe to retire the local copy."
categories: [Automation, AX]
tags: [AX, AI, coaching]
---

If something goes wrong with an AI report, I can run the analysis again from the recording. If the recording disappears, I can’t recreate the teacher’s question or the answer a student hesitated over that day.

Building an AI tool for speaking practice left me with a very specific question. When can I delete the recording on the classroom computer?

## Two recordings of almost the same length

We used to compare the length of the server recording with the length of the local one to decide what needed recovery. A difference of one second could slip through. Duration alone couldn’t tell me whether that second was silence or the last word of a sentence the student had worked hard to finish.

I went back to the moment recording ends. The recorder could already look inactive while the last piece of audio was still on its way. I changed the assembly step to wait for the actual stop event.

When a microphone disconnects and comes back, we keep the same recorder and switch its input. We can’t capture sound while the microphone is unplugged. We can keep the audio on either side of that gap in a single recording.

## What if the server saved the file but couldn’t reply?

Consider one of the cases we designed recovery around. The server saves the original. The connection drops just before the classroom computer gets the reply. A plain retry could send an entire lesson over the network twice.

We made the server keep the original and record enough information to check both the size and the contents of the file it received. If the reply gets lost, the server can rebuild that receipt from the original it already holds. An exact match with the local copy lets us skip the second upload.

An old success flag without evidence of which file arrived leaves the local recording in place. I was willing to spend the extra disk space while we lacked grounds to delete it.

![Stages from a classroom recording to a student’s individual report](/assets/img/posts/renewal/ax-field-notes-02-ai-coaching/ax-field-notes-02-ai-coaching-flow.en.png)

*One stage can finish while the next is still waiting. This illustration follows a lesson through to the individual report.*

## The test I keep coming back to

One regression case lets the local recording grow while the upload is in progress. The server sends a perfectly valid receipt for the file we sent. Can we apply that receipt to the slightly longer file now on the computer?

We leave that file unconfirmed. The file I have a receipt for and the file I’m about to delete are different. The distinction between marking a lesson complete and marking a particular file complete could be a student’s last word.

If you’ve faced a similar decision with recordings or field data, [I’d like to hear how you handled it](mailto:kimkitae@kflowlabs.com).

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
