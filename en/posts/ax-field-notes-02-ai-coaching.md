---
layout: post
title: "Why AI coaching needs more than one done state"
author: KimKitae
date: 2026-12-21 10:07:18 +0800
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/ax-field-notes-02-ai-coaching/
translation_url: /posts/ax-field-notes-02-ai-coaching/
description: Why an AI coaching pipeline needs separate done states for recording, receipt, analysis, report, and delivery, and where to recover a failed lesson.
categories: [Automation, AX]
tags: [AX, AI, coaching]
---

The reason for building AI coaching was simple: use AI to help with speaking practice. What building it forced me to define was the sequence of states a lesson passes through after it is recorded, on its way to becoming feedback for the student.

For the person who finished a lesson, it is one ending action. In the system it splits into recording end, file save, server receipt, analysis, report generation, and delivery. If all of those are bundled into one "complete," then when something breaks you can't tell where to start processing again.

## Look at the completion evidence for each stage separately

Based on the recording-preservation review records and the analysis-result sending code, here are the boundaries I would use to inspect operations. This does not mean the checks below are all verified in every environment today.

**Recording end**

- Evidence to judge completion: Recording-end event and a file that includes the last fragment
- What that evidence alone can't tell you: Whether it is preserved on the server

**Server receipt**

- Evidence to judge completion: A receipt you can check against the original
- What that evidence alone can't tell you: Whether analysis finished

**Analysis result saved**

- Evidence to judge completion: An analysis result linked to that lesson
- What that evidence alone can't tell you: Whether a report was generated

**Report saved**

- Evidence to judge completion: A saved report that can be opened
- What that evidence alone can't tell you: Whether it reached the student

**Delivery**

- Evidence to judge completion: Delivery state and send result
- What that evidence alone can't tell you: Whether the student opened it or used it for learning

I added the student-delivery stage to explain the review scope. This article did not check the code that delivers to students.

The recording-preservation work has a design that confirms receipt with the server's original hash and size. A hash is a value you compare to check that file contents match. The function that sends analysis results distinguishes missing configuration, HTTP failure, and a successful send. "The file exists," "the analysis was sent," and "the report was created" are different facts.

## When the screen stops, you don't have to restart from the recording

Here is a hypothetical situation to explain the recovery boundary.

The server saved the original recording, but the upload response dropped partway. The user may believe the upload failed. If you can check the original's receipt state, then instead of recording the same lesson again you first check whether the existing file is preserved.

Say an operator checked the following states for the same lesson. The field names are explanatory and not a real API response format.

```text
Lesson: DEMO-LESSON-01
Original preserved on server: confirmed
Analysis result: saved
Report: generated
Student delivery: pending
```

In this state, the first place to look is the delivery stage. Re-uploading the original or re-running analysis is not the first action. The screen should also show the currently confirmed state, something like "report generated · delivery pending."

**Recording file**

- First thing to check: Local file and server receipt check
- Boundary to recover: Upload · preservation

**Analysis result**

- First thing to check: Whether the original is preserved, analysis state
- Boundary to recover: Analysis request · processing

**Report**

- First thing to check: Analysis source, generation · save state
- Boundary to recover: Report generation

**Result the student sees**

- First thing to check: Saved report, delivery queue · send result · access
- Boundary to recover: Delivery · access

The point of this table is not to attach a retry to every failure. It is to confirm work that is already preserved, then start from the stage that failed or is unconfirmed. You also have to check that retrying does not duplicate the result for the same lesson.

## Leave the state the next action needs on the lesson screen

The screen review settled on a direction: the teacher asks the questions, and the app focuses on student confirmation, recording, state, and the individual result. Rather than keeping the questions and script on screen for the whole lesson, we clarified the recording state and the ending action.

![The states that separate lesson recording from the student's individual result](/assets/img/posts/renewal/ax-field-notes-02-ai-coaching/ax-field-notes-02-ai-coaching-flow.en.png)

*A schematic of the screen design and processing stages. Not real student data, and not an operations verification result for every campus.*

Users don't need to see the original hash or send codes. They need to know whether it was saved, whether it is waiting, and whether they can retry. The operations screen needs what supports those answers: a lesson identifier and a per-stage record.

The same questions apply to other AI tools. Where does the user see "done," where is the original preserved, where is the result generated, and where is it delivered to the other person. Those boundaries have to be clear before you can find a failed task and recover it.

## Proposed: where this review may apply

> The buyer role and company situation below are an assumption and a proposal, not a customer case. Outcomes proposed here are unmeasured.

**Assumed buyer role and situation**
- Role: an academy or education operations lead, or an operations/engineering owner introducing AI coaching or a learning tool
- Situation: lesson recordings move through analysis and a report to the student, but there is no agreed basis for which stage to reprocess when something fails
- Recognized problem: the user sees one "done," while the system has several stages; after a failure, the reprocessing point and owner are unclear

**Current workflow and what changes**
- Current: recording end → file save → server receipt → analysis → report generation → delivery
- Proposed: instead of one "done," record per-stage state and completion evidence keyed by lesson identifier, and recover from the stage that failed or is unconfirmed.

**Where simpler alternatives suffice, and where they don't**
- A manual checklist or spreadsheet: if lesson volume is low and one person can inspect each lesson's stages, it can be sufficient. The limit appears when volume or handoffs make per-lesson checks hard, or when the checklist is not linked to system evidence such as the original hash and size or the send result.
- Logs alone: they can be sufficient when an engineer is tracing one failure. When an operator needs to see how far each lesson got without reading logs, a separate state is needed.
- One "done" state: fast to implement in a short, simple flow. It is hard to locate the reprocessing point after a failure in a flow that needs stage-level recovery (the problem in this article).

**KFlowLabs's bounded contribution in this article**
- The evidence is the recording-preservation review's original receipt check (hash and size) and the result sender's distinction between missing configuration, HTTP failure, and a successful send.
- The proposed scope defines boundaries for recording end, server receipt, analysis saved, report saved, and delivery keyed by lesson identifier, and sets out the evidence used to judge completion plus operations-screen requirements for showing a recovery point when a stage failed or is unconfirmed.
- This is a design and review proposal. Deployed implementation, student delivery code, and learning outcomes were not verified in this article.

**Currently unmeasured**
- Learning outcomes, time saved, error reduction, or adoption effect
- Actual operations results for any campus or organization

**Three checks before applying this**
- Where does the user see "done"?
- Where is the original preserved, and what evidence shows it?
- Is there agreement on which stage to reprocess after a failure?

**Possible non-fit**
- An external service already exposes one completion state and the operator never needs to adjust a failed stage
- A tool that does not store lesson recordings or deliver results to students
- Short one-off recordings where comparing against an original is unnecessary
- Low lesson volume where manual checks already give a sufficient view of current state

---

Building AI coaching or an operational learning tool? Tell me your current workflow (how a lesson moves from recording to delivery), how you check completion today, and which stage stalls most often, at [kimkitae@kflowlabs.com](mailto:kimkitae@kflowlabs.com).
