---
layout: post
title: "I indexed two passages and got five pieces of evidence"
author: KimKitae
date: 2024-08-02 12:00:00 +0900
last_modified_at: 2026-12-21
lang: en
permalink: /en/posts/quick-start-rag-and-llm-for-automation/
translation_url: /posts/quick-start-rag-and-llm-for-automation/
description: "A small rerun of my RAG example turned up four copies of the same passage before a language model ever saw it."
categories: [Automation, Testing, AI]
tags: [Testing, AI]
---

I put two items in the index and asked for five. My result list really did contain five entries. The first item appeared once. The second appeared four times.

I was rerunning the retrieval example I’d written in 2024 for automation scripts. I needed neither company data nor a language model to write an answer. Two distinguishable synthetic inputs were enough.

## Why I wanted retrieval

I wanted to find useful examples in existing scripts when writing a test. I’d also explored training a model further. Every time a function’s usage or an example changed, though, I’d have to revisit the training material. Updating the searchable documents suited the work better.

Retrieval let me inspect the evidence going into an answer. This time I was looking at what could go wrong with that list itself.

## Even an empty slot had a number

The [FAISS documentation](https://faiss.ai/cpp_api/struct/structfaiss_1_1IndexFlat.html) describes how it fills spare positions with a marker for a missing result. My example treated that marker as a document position. In the list I was using, that position happened to point to the last item.

![A two-item reproduction. Input · Two distinct synthetic passages / Request · Five nearest results / Observation · The second passage took four slots](/assets/img/posts/renewal/field-quick-start-rag-and-llm-for-automation.en.svg)

*Three empty slots picked up the last passage. A single match appeared four times.*

Five rows are easy to mistake for five independent sources. Instead, one passage took up space that could have gone to other evidence.

## Before I read the answer

I’d now start with a shortage of material. Put in two passages, request five and check that only two survive. Put in none and check that the result is empty. If the evidence list is already wrong, a persuasive answer won’t tell me whether retrieval worked.

*Revised on December 21, 2026 to revisit the decisions behind the work. The original publication date is unchanged.*
