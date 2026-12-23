---
layout: post
title: "The file I was least willing to delete in an AI coaching system"
author: KimKitae
date: 2026-12-21 10:07:18 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/ax-field-notes-02-ai-coaching/
translation_url: /posts/ax-field-notes-02-ai-coaching/
description: "A lesson recording can reach the server even when the reply never reaches the classroom. I needed a way to decide when it was safe to retire the local copy."
categories: [Automation, AX]
tags: [AX, AI, coaching]
contact_in_body: true
---

Suppose the computer that recorded a lesson says the upload succeeded. Can I delete the recording on that computer now?

In the AI coaching system I built, I can run the analysis again if a report turns out wrong. Lose the recording and I can’t recreate the teacher’s question or the answer a student paused to think through. I needed to know exactly which file that success message referred to.

## Two recordings of almost the same length

We used to compare the length of the server recording with the length of the local one to decide what needed recovery. A difference of one second could slip through. Duration alone couldn’t tell me whether that second was silence or the last word of a sentence the student had worked hard to finish.

I went back to the moment recording ends. The recorder could already look inactive while the last piece of audio was still on its way. I changed the assembly step to wait for the actual stop event.

When a microphone disconnects and comes back, we keep the same recorder and switch its input. We can’t capture sound while the microphone is unplugged. We can keep the audio on either side of that gap in a single recording.

## What if the server saved the file but couldn’t reply?

Consider one of the cases we designed recovery around. The server saves the original. The connection drops just before the classroom computer gets the reply. A plain retry could send an entire lesson over the network twice.

The server keeps the original and records enough information to check the size and contents of the file it received. If the reply is lost, it can rebuild that receipt from the stored original. Only an exact match with the local copy skips the second upload.

An old success flag without evidence of which file arrived leaves the local recording in place. I was willing to spend the extra disk space while we lacked grounds to delete it.

![Stages from a classroom recording to a student’s individual report](/assets/img/posts/renewal/ax-field-notes-02-ai-coaching/ax-field-notes-02-ai-coaching-flow.en.png)

*One stage can finish while the next is still waiting. This illustration follows a lesson through to the individual report.*

## The test I keep coming back to

Here’s a test I added. A little more audio lands at the end of the local file while the upload is in progress. The server receives every byte I sent. Its receipt is accurate.

I still keep the local file. The one I’m about to delete has changed since I sent it. To answer the question I started with, I need one more detail beside the success message. Which version of the recording did the server receive?

If you’ve faced a similar decision with recordings or field data, [I’d like to hear how you handled it](mailto:kimkitae@kflowlabs.com).
