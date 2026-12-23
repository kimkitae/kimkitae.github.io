---
layout: post
title: "I budgeted two weeks for an ERP. Three months in, I was still working on teacher assignments."
author: KimKitae
date: 2026-11-09 12:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/ax-field-notes-01-erp/
translation_url: /posts/ax-field-notes-01-erp/
description: "Two teachers qualify for the same class. Whose name goes on the timetable?"
categories: [Automation, AX]
tags: [AX, ERP, work-automation]
contact_in_body: true
---

At a language school in the Philippines, I estimated two weeks to build the features that would replace paper requests. More than three months later I still hadn’t finished class assignments.

Each time someone told me an assignment had failed, I read the rules from the beginning. I could follow them from the subject and level a student requested all the way to a list of qualified teachers.

## Who picks between two teachers?

Suppose two teachers meet every requirement. My program can tell me that either could teach the class. The timetable has room for one name.

The coordinator sometimes picked a particular teacher depending on the student. My screen had nowhere to record that choice. Rereading the rules wasn’t going to tell me which teacher to pick.

I worked with the staff to agree on the conditions that applied to everyone. Under certain conditions, I made it possible for the coordinator to choose the teacher manually.

![One name on the timetable. Teacher A · Subject and level match · Can teach the class. Teacher B · Subject and level match · Also qualifies. Coordinator · Choose for this student · Assign by hand where allowed](/assets/img/posts/renewal/field-polish-teacher-en.svg)

*Example  ·  A list of candidates still leaves a decision.*

## The cleaning request screen I liked

I laid out the cleaning requests in a grid by building and floor. I liked being able to spot the busiest floor at a glance. The staff found a plain list easier to follow. Some people who rarely used a computer even had trouble finding the request menu.

![Five fictional cleaning requests shown in a building grid and in a list](/assets/img/posts/renewal/ax-field-notes-01-erp-grid-vs-list.en.png)

*The same five fictional requests in a grid and a list.*

Try finding the busiest floor. Now find the next request to handle after the one you just finished. Your eyes go to different places. On the assignment screen, someone still had to choose a teacher. On the cleaning screen, someone still had to pick the next request. I’d stopped designing both screens one decision too soon.

## What I’d bring to that first meeting

I’d bring the timetable and ask the coordinator to show me the last assignment they changed by hand. Was a qualified teacher missing from the list? Did nobody qualify? Or were both teachers on the screen and the coordinator wanted the other one?

In the first case I’d fix the search. In the second, no amount of rewriting the rules can produce a qualified teacher. In the third, I need to leave room for the coordinator to choose. All three could reach me as the same message: an assignment had failed.

If you’re designing a similar workflow, [I’d like to hear about the last assignment someone changed by hand](mailto:kimkitae@kflowlabs.com).

*Read next · [When can I delete the classroom recording?](/en/posts/ax-field-notes-02-ai-coaching/)*
