---
layout: post
title: "When an A1 report is rejected, separate the learner's level from the report's validity"
author: KimKitae
date: 2026-12-23 09:00:01 +0800
last_modified_at: 2026-12-23
lang: en
permalink: /en/posts/04-student-reports/
translation_url: /posts/04-student-reports/
description: When conservative evaluation rules reject an A1 learner's report, separate the learner's level from what the report can claim from verified material, and review items one at a time without dropping needed holds.
categories: [Automation, AX]
tags: [AX, AI coaching, student-reports]
pin: false
contact_in_body: true
---

Student reports are being delivered now, and we keep improving them. One recurring problem was conservative evaluation conditions rejecting report generation.

Applying the existing AI rules to A1 students, beginners in English, sometimes produced a judgment that there was not enough evidence to make a report. So I adjusted several report sections, one at a time, so that low-level utterances could still produce useful learning material.

The distinction I kept was between how well the student spoke and what the report can claim from verified material. A beginner's imperfect utterance does not have to take away the exercises that can be built from it. The criteria below come from the implementation and quality records I worked with at the time; they are not an audit of current refusal rates or the current deployment.

Here is a synthetic correction example for explanation. "Yesterday I go to school." is not real student speech. The meaning is clear, so it can be corrected to "Yesterday I went to school." and used as a practice sentence. What that supports is a practice target for saying the sentence accurately. To say the student has mastered the past tense or improved, we need comparison evidence.

![Synthetic diagram of a correction example and the limit of what it supports](/assets/img/posts/renewal/04-student-reports/practice-en.png)

*Synthetic example showing "Yesterday I go to school." corrected to "Yesterday I went to school." for practice, with past-tense mastery left as an open question. Not real student records or a learning-outcome measurement.*

## Different sections need different evidence

The review criteria I worked with examine the report's claims and learning content rather than the student's fluency. When the report shows a sentence the student actually said, it has to match that student's utterance. A correction has to preserve the original meaning. A proposed next exercise has to connect to a verified utterance and learning goal. An achievement or growth claim needs observation or comparison that supports the conclusion.

Demanding proof that a student can already say a sentence fluently blocks an exercise proposal. Writing that the student has an ability just because we generated a practice sentence gives an evaluation with no evidence.

## At A1, one short sentence is already a practice target

The A1 target in the implementation I worked with is one short practice sentence and one everyday new word. A short sentence the student already said correctly can be practiced as it is, and when the meaning is clear a minimal grammar correction can be the practice target. That number is the goal of that implementation, not a universal standard for all A1 learners.

The scope of the relaxation also had to be set. Past quality criteria applied the A1 simplification only to that level and did not lower a stored A2 or B1 level to A1 because an answer was short or fragmented. One short utterance and the student's stored level are separate things.

The "Yesterday I go to school." correction example above is one such target. A short sentence the student already got right, such as "I like music." (also synthetic), is a practice target for saying that sentence accurately. It does not support a claim that the student can describe music taste fluently.

A correction and practice that keep a clear meaning are possible even when the sentence is not perfect. Filling in missing facts or guessing intent is a different problem. A student's experience or reason should not be manufactured from an ambiguous fragment.

Vocabulary proposals are separated too. If you mix the words a student actually used with words proposed for practice, a system-recommended expression can end up in the student's proficiency statistics. The working rule links the new word to the original utterance when proposing it, and does not assert that the student did not know it or originally meant that meaning.

## A separate path when only a word was spoken

Beginner word-only material, a verified word or letters, has its own path that produces reading, recording, and self-check exercises. It also marks the limitation that there is not enough evidence to evaluate sentence construction or grammar.

For example, if the verified word is "apple", the material can ask the student to read and record that word and listen back. It does not add sentences the student did not say, and it does not create evidence to judge grammar skill or growth. This example is also synthetic.

![Synthetic diagram of a single-word practice and what it cannot assess](/assets/img/posts/renewal/04-student-reports/word-en.png)

*Synthetic example where only the word "apple" is verified: read, record, and listen back, with sentence structure and grammar marked as lacking evidence. Not real student records or a learning outcome.*

The word path keeps the existing validation conditions: the student's utterance, speaker and ownership, and stored pronunciation evidence. Finding one word does not make the whole report pass automatically.

## What to keep and what to hold

If I only tried to reduce the number of rejections, I could remove holds that are still needed. These are the inputs and expected results I would use to re-check. This list is a verification scenario, not executed test results.

**A1 short correct sentence.** Allow a practice target grounded in that sentence.

**A1 imperfect sentence with clear meaning.** Review a minimal correction that keeps the meaning; don't manufacture missing facts.

**Word only, with speaker, ownership, and needed measurement verified.** Word practice, with the limit on sentence and grammar evidence marked.

**Same word material with an unclear speaker.** Hold as needing verification.

**Only filler hesitation, or no student evidence.** Don't manufacture learning content or achievement.

I also split the review per item. Keeping the items that passed and repairing the items that were rejected reduces the chance that one weak section takes away help the other sections could give.

Reports are still being delivered and improved. Next time a report is held, I will separate three things: is it the student's level, is that item's evidence actually insufficient, or was the proposal judged as if it were an achievement claim. Checking what was provided and on what evidence, alongside how many documents were generated, is what lets a report stay useful to the student.

---

Building learning reports or AI tools that fit your operational setting? Tell me at [kimkitae@kflowlabs.com](mailto:kimkitae@kflowlabs.com).
