---
layout: post
title: "Bringing AI coaching to Baguio: the connection I had to change before the features"
author: KimKitae
date: 2026-12-22 09:16:51 +0800
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/03-baguio/
translation_url: /posts/03-baguio/
description: Splitting AI coaching into the learning features you reuse and the connections each campus must change, and where a failed student-ownership check should stop.
categories: [Automation, AX]
tags: [AX, AI coaching, work-automation]
pin: false
contact_in_body: true
---

The existing AI coaching was built around an ERP and Discord integration. In Baguio, the campus ran its work differently, so the existing structure could not be used unchanged. We made the minimum changes so that campus could still use AI coaching.

While writing this up, the distinction that mattered was between the learning features to keep using and the connections that had to be fitted to that campus. The recording and analysis features could stay the same, but who logs in and which student's lesson it records could not.

![Mock roster-verification screen holding the report when the roster cannot be confirmed](/assets/img/posts/renewal/03-baguio/roster-en.png)

*Synthetic mock screen with fictional student data. It shows the design's roster-verification hold when the roster cannot be confirmed; it is not a real incident or real student data.*

## Separate the features you reuse from the connections you change

This boundary came out of the campus-specific design work. What follows describes implementation records at the time, not an audit of the current deployment configuration.

The parts that stay the same are lesson recording and analysis result processing, speaker review and report quality checks, result saving and display, and learning history from previous lessons. The parts that change per campus are how the user enters, which source verifies the student roster, verification of lesson and student ownership, and campus access scope and delivery method.

The implementation records describe keeping the existing operation flow while the campus-specific design adds a path where the teacher selects a registered student and loads previous feedback. The design reuses the result processing while changing how the student and lesson are verified.

Splitting it this way narrows what you review. Instead of asking "does the screen open at the new campus," you check which information you trust and whose result you save. Ownership verification here means checking which campus and which student record a lesson and report belong to.

## What breaks when you fall back to the old ERP after student verification fails

The campus-specific design has one boundary: if the student and lesson ownership can't be verified, stop, and don't fall back to the old ERP.

Here is a hypothetical example of why. Campus A's roster check fails briefly, and the old ERP (the academy's resource-planning system) has a person with the same name. If you connect to that person just to keep the service running, the screen may open, but you have not verified that the lesson connects to the right student.

The expected behavior is not to find a similar person in the old ERP and continue. It is to hold at the ownership-verification step. I am not describing a real data leak. This example shows which boundary disappears when a connection failure silently falls back.

A student name or the campus value on the screen is not enough. You have to verify a trusted student identifier, a lesson identifier, and ownership together. A new lesson for the same student should add to existing history, and resending the same lesson should not create a duplicate. Those are separate items to check.

![Example lesson history that keeps a resent lesson as one record and adds a new lesson](/assets/img/posts/renewal/03-baguio/history-en.png)

*Example lesson-history screen with fictional data: a resent lesson stays one record, and a new lesson is added to the same student's history. Not real student data.*

## Cases to check when you move to another site

These are hypothetical verification scenarios for checking this design. This is not a claim that they were run and passed at every campus.

**Roster check fails.** Stop at ownership verification; don't fall back to a different person in the old ERP.

**The same lesson is resent.** Don't create a duplicate result for the same student's same lesson.

**The same student takes the next lesson.** The new lesson is added and linked to previous feedback.

**A different campus account accesses the data.** That student's material can't be opened.

If any one of these is missing, "login works" is not enough to call the migration finished. In particular, resending the same lesson and starting a new lesson for the same student have to be handled differently. If you block both as duplicates, learning history never accumulates. If you accept both as new results, records inflate every time something is resent.

Deciding the scope of the Baguio changes also meant understanding the campus's workflow differences first. When I connect a system to another site, I will separate the features I reuse from the connections I change, and check what happens when that connection fails.

---

Building tools or AI coaching that fit multiple sites? Tell me at [kimkitae@kflowlabs.com](mailto:kimkitae@kflowlabs.com).

K-FLOW LABS
