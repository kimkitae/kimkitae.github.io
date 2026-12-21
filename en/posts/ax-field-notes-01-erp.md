---
layout: post
title: "I budgeted two weeks for an ERP. Three months in, I was still working on teacher assignments."
author: KimKitae
date: 2026-11-09 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/ax-field-notes-01-erp/
translation_url: /posts/ax-field-notes-01-erp/
description: "At a language school in the Philippines, two questions about assigning a teacher looked identical to me until I watched where the written rules ended."
categories: [Automation, AX]
tags: [AX, ERP, work-automation]
---

Every time I heard that teacher assignments weren’t working, I went back to the beginning of the rules. Take the student’s subject and level. Find teachers who match. What was I missing?

When we started moving paper requests into an ERP at a language school in the Philippines, I’d put the development work at about two weeks. More than three months later, I still hadn’t finished the assignment feature.

## The decision missing from the rules

My system could answer one question. Who can teach this class? The coordinator also had to answer a second one. Of those teachers, who should teach this particular student?

Several teachers might meet the subject and level requirements. The coordinator still made a choice based on the student. I had given that choice no place in the assignment process.

We worked out which criteria everyone would use. I then built a separate path that let coordinators choose a teacher directly under agreed conditions. Deciding how far the system should go gave us a way to specify when a person should take over.

## The view I liked best

I made a similar assumption with cleaning requests. I drew a grid of floors grouped by building. I liked being able to see the whole property at once. Staff found a plain list easier to read. Some people who were less familiar with computers had trouble even finding the menu.

![Five fictional cleaning requests shown in a building grid and in a list](/assets/img/posts/renewal/ax-field-notes-01-erp-grid-vs-list.en.png)

*Both reconstructions use the same five fictional requests. Try finding one request to handle next in each view.*

A grid makes it easy to see which floor has the most work. For someone choosing the next request to handle, a row in a list is already a unit of work. Today I’d start by checking how much the overview I wanted had in common with the decision the person at the desk needed to make.

## What I would bring to the first meeting

I’d bring the assignment sheet and ask the coordinator to walk me through the last assignment they changed by hand. Was a qualified teacher missing from the list? Did nobody qualify? Or were all the right names there, yet the coordinator still needed to make a different choice?

Any of the three could reach me as a report that assignments weren’t working. In the third case, another pass through the rules would tell me very little. What did the coordinator know at the moment of choosing? I wish I’d asked that three months earlier.

If you’re designing a similar workflow, [I’d like to hear about the last assignment someone changed by hand](mailto:kimkitae@kflowlabs.com).

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
