---
layout: post
title: "Why our AI coaching tool needed a print button in Baguio"
author: KimKitae
date: 2026-12-22 09:16:51 +0800
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/03-baguio/
translation_url: /posts/03-baguio/
description: "Once we had analysed the lesson, the teacher’s next step depended on the campus."
categories: [Automation, AX]
tags: [AX, AI coaching, work-automation]
pin: false
contact_in_body: true
---

One item on my checklist for bringing our AI coaching tool from Cebu to Baguio stood out. In Cebu, the print button had to be absent. In Baguio, it had to be there.

Both campuses recorded lessons and analysed the English spoken in class. Why would only one of them need a print button?

## Where the report goes after class

In Cebu, we ran lessons with the school’s ERP system and delivered results through Discord. I’d built the original coaching tool around that whole routine.

The way we [kept the recording](/en/posts/ax-field-notes-02-ai-coaching/) and distinguished the teacher’s voice from the student’s still worked for Baguio. The difference came after the analysis.

In Baguio, teachers opened the transcript, corrected anything the system had misheard and printed the edited report on A4 paper.

![After lesson analysis, Cebu delivers feedback through Discord. In Baguio the teacher edits the transcript and prints the report on A4 paper.](/assets/img/posts/renewal/field-polish-baguio-flow-en.svg)

*How the two campuses handled the end of a lesson at the time.*

Checking the Baguio version meant going further than clicking Print. I needed to change a sentence on the screen and see which version came out on paper.

Suppose a teacher replays the recording and fixes one misheard word. If the print view pulls the original analysis, the teacher sees the correction on screen while the old word still appears on paper. That’s the case I wanted the print check to catch.

## What the teacher needs next time

Even with a paper handout, the teacher still needs the previous feedback to prepare for the next lesson. I couldn’t assume the Cebu ERP would be there. In the Baguio design I added a separate way for teachers to pick a student from their campus roster and open that student’s feedback.

![Sending lesson A twice leaves one entry. A new lesson B brings the total to two.](/assets/img/posts/renewal/03-baguio/history-en.png)

*An example of sending the same result twice and then finishing another lesson.*

Send yesterday’s result twice and it should appear once in the history. Finish a new lesson with the same student today and there should be a second entry. The student’s name alone can’t tell those cases apart, so the design also checks which lesson produced the result.

I can check the printout with a single sheet of paper. To check whether the coaching carries over, I’d open the student’s second lesson and look for the feedback from the first.

[Write to me](mailto:kimkitae@kflowlabs.com) if you’re working on something similar.

*Read next · [How one sentence became a practice exercise](/en/posts/04-student-reports/)*
