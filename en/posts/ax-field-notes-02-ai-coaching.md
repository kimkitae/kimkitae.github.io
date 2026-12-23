---
layout: post
title: "The file I was least willing to delete in an AI coaching system"
author: KimKitae
date: 2026-12-21 10:07:18 +0800
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/ax-field-notes-02-ai-coaching/
translation_url: /posts/ax-field-notes-02-ai-coaching/
description: "Suppose a recording grows a little during upload. Can I delete the local copy when the server confirms it received the file I sent?"
categories: [Automation, AX]
tags: [AX, AI, coaching]
contact_in_body: true
---

One of my tests for our AI coaching system requires the classroom computer to keep its copy of a recording even though the server received every byte I sent.

If a report comes out wrong, I can run the analysis again. Lose the recording and I can’t recover the teacher’s question or the answer a student thought about for so long. I had to decide exactly when I could delete the local copy.

## What’s in the last second?

We used to compare the length of the server recording with the length of the local one to decide what needed recovery. A difference of one second could slip through. Duration alone couldn’t tell me whether that second was silence or the last word of a sentence the student had worked hard to finish.

I went back to the moment recording ends. The recorder could already look inactive while the last piece of audio was still on its way. I changed the assembly step to wait for the actual stop event.

When a microphone disconnects and comes back, we keep the same recorder and switch its input. We can’t capture sound while the microphone is unplugged. We can keep the audio on either side of that gap in a single recording.

## What if the server saved the file but couldn’t reply?

Consider one of the cases we designed recovery around. The server saves the original. The connection drops just before the classroom computer gets the reply. A plain retry could send an entire lesson over the network twice.

The server keeps the original and records enough information to check the size and contents of the file it received. If the reply is lost, it can rebuild that receipt from the stored original. We skip the second upload only if the receipt matches the local file.

An old success flag without evidence of which file arrived leaves the local recording in place. I was willing to spend the extra disk space while we couldn’t tell which file the server had received.

![Stages from a classroom recording to a student’s individual report](/assets/img/posts/renewal/ax-field-notes-02-ai-coaching/ax-field-notes-02-ai-coaching-flow.en.png)

*One stage can finish while the next is still waiting. This illustration follows a lesson through to the individual report.*

## Why I kept the file after a successful upload

In the test I mentioned at the start, a little more audio arrives at the end of the local recording while the file is uploading. The server receives the entire file I sent. Its receipt is accurate.

![Which file did the server receive?. Start · Send the classroom recording · The upload begins. In transit · More audio arrives locally · The local file is longer now. Receipt · The server confirms the first file · Keep the longer copy on the device](/assets/img/posts/renewal/field-polish-recording-en.svg)

*Test case  ·  One lesson, two versions of the recording.*

Deleting the local recording would still lose that last bit of audio. By then the file on the computer is different from the one the server confirmed it received.

If you’ve faced a similar decision with recordings or field data, [I’d like to hear how you handled it](mailto:kimkitae@kflowlabs.com).

*Read next · [How Cebu and Baguio hand out lesson reports](/en/posts/03-baguio/)*
