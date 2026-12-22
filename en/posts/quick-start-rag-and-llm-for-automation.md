---
layout: post
title: "I went back to the sources under my Slack bot’s answers"
author: KimKitae
date: 2024-08-02 12:00:00 +0900
last_modified_at: 2026-12-22
lang: en
permalink: /en/posts/quick-start-rag-and-llm-for-automation/
translation_url: /posts/quick-start-rag-and-llm-for-automation/
description: "I built a bot that looked up our automation scripts. Rerunning the search alone later produced five lines of evidence from two passages."
categories: [Automation, Testing, AI]
tags: [Testing, AI]
---

We’d accumulated a fair number of tests. When a similar scenario came up, I wanted to draw on the work we’d already done to write the next one. In 2024 I started by trying to train a model further.

I wanted to keep the material local. I ran Llama 3 through Ollama and also tried fine-tuning. Memory use was high, but I kept thinking about what would happen after training. Our functions changed often. Would I have to train on the updated examples every time?

## The team could stay in Slack

I built a way to look up passages in existing scripts and give the relevant ones to the model along with the question. New examples could go into the searchable collection. Using retrieved material to inform an answer is the idea behind retrieval-augmented generation, or RAG.

I put it in the team’s existing Slack bot. People could describe a scenario and ask for a new script or ask about a test we already had. The bot displayed the retrieved material alongside its answer.

![A Slack answer · reconstruction. Question, Answer, Sources](/assets/img/posts/renewal/field-dec-quick-start-rag-and-llm-for-automation-1-en.svg)

*A reconstructed exchange. The internal scripts are omitted.*

## Ask for five when there are only two

Later I isolated the search part of my old example and reran it with two distinct synthetic passages. I asked for five matches. I got the first passage once and the second four times.

The search library used [a missing-result marker](https://faiss.ai/cpp_api/struct/structfaiss_1_1IndexFlat.html) for the three spare slots. My example read that marker as a position in a list. It happened to point to the final item.

![A two-item reproduction. Input · Two distinct synthetic passages / Request · Five nearest results / Observation · The second passage took four slots](/assets/img/posts/renewal/field-quick-start-rag-and-llm-for-automation.en.svg)

*Three of the four apparent matches for the second passage were empty slots.*

That was a synthetic reproduction. I can’t tell whether anyone saw it in Slack at the time.

It made me reconsider the source list under each reply. Five lines can look like quite a body of evidence. Next time I’d let readers jump straight to the passage behind each line. Then they could tell whether they’d found different parts of a document or the very same text several times.
