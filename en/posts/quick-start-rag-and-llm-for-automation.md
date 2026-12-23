---
layout: post
title: "I gave my search tool two passages and got five results"
author: KimKitae
date: 2024-08-02 12:00:00 +0900
last_modified_at: 2026-12-24
lang: en
permalink: /en/posts/quick-start-rag-and-llm-for-automation/
translation_url: /posts/quick-start-rag-and-llm-for-automation/
description: "I reran the search example I’d used with my Slack bot. The clue to four copies of one passage was in the empty slots."
categories: [Automation, Testing, AI]
tags: [Testing, AI]
---

We’d accumulated a fair number of tests. When a similar scenario came up, I wanted to draw on the work we’d already done to write the next one. In 2024 I started by trying to train a model further.

I wanted to keep the material local, so I ran Llama 3 through Ollama and tried fine-tuning it too. It used a lot of memory, but what bothered me more was what would come after training. Our automation functions changed often. Would I have to retrain on new examples every time they did?

## The team could stay in Slack

I built a way to look up passages in existing scripts and give the relevant ones to the model along with the question. New examples could go into the searchable collection. Using retrieved material to inform an answer is the idea behind retrieval-augmented generation, or RAG.

I put it in the team’s existing Slack bot. People could describe a scenario and ask for a new script or ask about a test we already had. The bot displayed the retrieved material alongside its answer.

![A Slack answer · reconstruction. Question, Answer, Sources](/assets/img/posts/renewal/field-dec-quick-start-rag-and-llm-for-automation-1-en.svg)

*A reconstructed exchange. The internal scripts are omitted.*

## Ask for five when there are only two

Later I isolated the search part of my old example and reran it on a small input. Neither the model nor any internal script was needed. I gave it two easy-to-tell-apart synthetic passages and asked for five matches. The first came back once, the second four times.

The search tool filled the three spare slots with [a missing-result marker](https://faiss.ai/cpp_api/struct/structfaiss_1_1IndexFlat.html). My example read that marker as a position in the list. That position happened to point to the last item, so the empty slots looked like three more hits on the same passage.

![A two-item reproduction. Input · Two distinct synthetic passages / Request · Five nearest results / Observation · The second passage took four slots](/assets/img/posts/renewal/field-quick-start-rag-and-llm-for-automation.en.svg)

*Three of the four apparent matches for the second passage were empty slots.*

That result comes from the search part alone, reproduced with synthetic data. I can’t tell whether the same problem ever showed up in Slack at the time.

If I see five references under an answer now, I want to open the second and third ones myself. Two different paragraphs from the same document may each be worth reading. If the same paragraph shows up four times, that is one piece of evidence, not four.
