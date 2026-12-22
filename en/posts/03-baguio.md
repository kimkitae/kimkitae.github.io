---
layout: post
title: "Moving AI coaching to Baguio made me think about the second lesson"
author: KimKitae
date: 2026-12-22 09:16:51 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/03-baguio/
translation_url: /posts/03-baguio/
description: "Suppose the first lesson’s report arrives twice and the next lesson’s report arrives once. How many entries should a teacher see?"
categories: [Automation, AX]
tags: [AX, AI coaching, work-automation]
pin: false
contact_in_body: true
---

Suppose a student gets yesterday’s report without a hitch. Today the teacher opens the previous feedback to start the next lesson. If two names on the roster look alike, which record should come up?

That opening screen was the part I revisited when adapting AI coaching for Baguio. We knew whose lesson it was when we made the report. We had to establish that all over again when the next lesson began.

## What changed in Baguio

The first version of our coaching tool assumed an integration with the school’s ERP and Discord. Baguio worked differently. I made a limited set of changes so the campus could use coaching while the existing campus workflow stayed in place.

I didn’t need to rebuild the work we’d done on [recording and preserving a lesson](/en/posts/ax-field-notes-02-ai-coaching/). We could reuse audio analysis, speaker review, report checks and the way we displayed results.

In the design we worked on at the time, the teacher’s way into a lesson was the piece we separated. The teacher selects a registered student from that campus’s roster and loads the feedback belonging to that student. The same results screen opens different records depending on which roster the selection came from.

![An illustrative screen holding the match when Campus B cannot confirm its roster](/assets/img/posts/renewal/03-baguio/roster-en.png)

*I used fictional names and campus labels to illustrate the design.*

Imagine Campus B’s roster is unavailable and Campus A has someone with the same name. Opening that person’s last report might work on screen, and the teacher would start the lesson looking at another student’s feedback.

Our design puts the match on hold here. Neither another campus’s roster nor the old ERP supplies a substitute student. This example and the lesson history below are hypothetical checks on that design.

## Another result for the same student

Two requests can look almost identical. Someone sent the result of a lesson again, or the same student just finished a new lesson.

![Sending lesson A twice leaves one entry. A new lesson B brings the total to two.](/assets/img/posts/renewal/03-baguio/history-en.png)

*An example of the behaviour we designed for. Two submissions of A and one of B should leave two lessons in the history.*

Deduplicating by student alone could erase the next lesson. Saving every submission as new could show the same feedback twice. That’s why the design distinguishes which lesson it is after confirming the student.

That’s why I’d start my check by opening the second lesson. Even if I send the first report twice, the teacher should see it just once. When today’s lesson ends, a second entry should appear alongside yesterday’s.

[Write to me](mailto:kimkitae@kflowlabs.com) if you’re working on something similar.
