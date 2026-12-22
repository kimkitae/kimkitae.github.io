---
layout: post
title: "I went back to the sources under my Slack bot’s answers"
author: KimKitae
date: 2024-08-02 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/quick-start-rag-and-llm-for-automation/
translation_url: /posts/quick-start-rag-and-llm-for-automation/
description: "I put two synthetic passages into a search and asked for five nearest matches. The list came back full. The five lines did not point to five different passages. I was rerunning an example I had built in 2024."
categories: [Automation, Testing, AI]
tags: [Testing, AI]
---

We’d accumulated a fair number of tests. When a similar scenario came up, I wanted to draw on the work we’d already done to write the next one. In 2024 I started by trying to train a model further.

I wanted to keep the material local, so I ran Llama 3 through Ollama and tried fine-tuning too. Memory use was high, but what bothered me more came after training. Our automation functions changed often, and I wondered whether every change would mean retraining on updated examples.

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

That was a synthetic reproduction. I can’t tell whether anyone saw it in Slack at the time.

When I see five references under an answer now, I want to open the second and third. Two passages from the same document might each tell me something useful. Four copies of the same passage still give me just one piece of evidence.
