---
layout: post
title: "Moving AI coaching to Baguio made me think about the second lesson"
author: KimKitae
date: 2026-12-22 09:16:51 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/03-baguio/
translation_url: /posts/03-baguio/
description: "We could reuse recording and analysis. I had to revisit how a teacher picks a student and opens their previous feedback."
categories: [Automation, AX]
tags: [AX, AI coaching, work-automation]
pin: false
contact_in_body: true
---

A lesson ends. We analyse the recording and prepare a report for the student. Described that way, the same application ought to work at another campus with very little fuss.

Then the student comes back. When a teacher selects that student, the feedback from the previous lesson needs to be there. We knew whose lesson it was when we analysed it. We have to establish that connection again when the next lesson opens.

## What changed in Baguio

The first version of our coaching tool assumed an integration with the school’s ERP and Discord. Baguio worked differently. I made a limited set of changes so the campus could use coaching while the existing campus workflow stayed in place.

I didn’t need to rebuild the work we’d done on [recording and preserving a lesson](/en/posts/ax-field-notes-02-ai-coaching/). We could reuse audio analysis, speaker review, report checks and the way we displayed results.

In the design we worked on at the time, the part we separated was the teacher’s way into a lesson. The teacher would select a registered student from that campus’s roster and load the feedback belonging to that student. Which records we could open depended on where that selection came from.

![An illustrative screen holding the match when Campus B cannot confirm its roster](/assets/img/posts/renewal/03-baguio/roster-en.png)

*I used fictional names and campus labels to illustrate the design.*

Imagine that Campus B’s roster is unavailable and Campus A lists someone with the same name. Should we let the teacher open that person’s last report? The page might load perfectly and the teacher might start the lesson with another student’s feedback.

Our design puts the match on hold here. Neither another campus’s roster nor the old ERP supplies a substitute student. This example and the lesson history below are hypothetical checks on that design.

## Another result for the same student

Two requests can look almost identical. Someone sent the result of a lesson again, or the same student just finished a new lesson.

![Sending lesson A twice leaves one entry. A new lesson B brings the total to two.](/assets/img/posts/renewal/03-baguio/history-en.png)

*An example of the behaviour we designed for. Two submissions of A and one of B should leave two lessons in the history.*

Deduplicating by student alone could erase the next lesson. Saving every submission as new could show the same feedback twice. That’s why the design checks which lesson we have after establishing whose lesson it is.

If I could check just one moment after moving the tool to another campus, I’d open the second lesson. I’d look for the first lesson’s feedback for the student the teacher just selected, exactly once.

[Write to me](mailto:kimkitae@kflowlabs.com) if you’re working on something similar.
