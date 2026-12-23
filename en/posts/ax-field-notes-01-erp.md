---
layout: post
title: "I budgeted two weeks for an ERP. Three months in, I was still working on teacher assignments."
author: KimKitae
date: 2026-11-09 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/ax-field-notes-01-erp/
translation_url: /posts/ax-field-notes-01-erp/
description: "At a language school in the Philippines, two questions about assigning a teacher looked identical to me until I watched where the written rules ended."
categories: [Automation, AX]
tags: [AX, ERP, work-automation]
contact_in_body: true
---

Suppose two teachers meet every requirement for a class. Either can teach it. Whose name goes on the timetable?

I’d budgeted about two weeks to build the features that would replace paper requests at a language school in the Philippines. More than three months in, I was still working on class assignments. Each time someone told me an assignment had failed, I went back to the top of the same rules.

## The decision missing from the rules

My system could answer one question. Who can teach this class? The coordinator also had to answer a second one. Of those teachers, who should teach this particular student?

Several teachers might meet the subject and level requirements. The coordinator still made a choice based on the student. I had given that choice no place in the assignment process.

We worked out which criteria everyone would use. I then built a separate path that let coordinators choose a teacher directly under agreed conditions. Deciding how far the system should go gave us a way to specify when a person should take over.

## The view I liked best

I made a similar assumption with cleaning requests. I drew a grid of floors grouped by building. I liked being able to see the whole property at once. Staff found a plain list easier to read. Some people who were less familiar with computers had trouble even finding the menu.

![Five fictional cleaning requests shown in a building grid and in a list](/assets/img/posts/renewal/ax-field-notes-01-erp-grid-vs-list.en.png)

*Both reconstructions use the same five fictional requests. Try finding one request to handle next in each view.*

Try finding the busiest floor in the diagram. The grid makes that easy. Now work through the requests, marking where you left off. With the list, you can simply move down one row at a time. I’d have missed that distinction again if I’d only asked which screen looked better.

## What I would bring to the first meeting

I’d bring the assignment sheet and ask the coordinator to walk me through the last assignment they changed by hand. Was a qualified teacher missing from the list? Did nobody qualify? Or were all the right names there, yet the coordinator still needed to make a different choice?

In the first case I’d fix the search. In the second, no amount of rewriting the rules can produce a qualified teacher. In the third, I need to leave room for the coordinator to choose. All three could reach me as the same message: an assignment had failed.

If you’re designing a similar workflow, [I’d like to hear about the last assignment someone changed by hand](mailto:kimkitae@kflowlabs.com).
