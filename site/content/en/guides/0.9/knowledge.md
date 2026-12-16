---
title: "Search passages in a knowledge base"
description: "Upload one note, retrieve a sentence and connect the knowledge base to a new assistant."
translationKey: v09-knowledge
weight: 230
needs: "A short note you can check, permission to index it and familiarity with [one-file assistants](/en/guides/0.9/files/)."
result: "The query returns the rule with its filename and the new tutor can use it in a fresh conversation."
---

Your [single-file tutor](/en/guides/0.9/files/) reads a whole note. For longer texts, a **knowledge base** is a collection LAMB can search. It divides documents into passages and sends a selection with the question. This is a form of retrieval-augmented generation (RAG).

## 1. Prepare one source {#note}

Save this sentence in a plain text file called `field-course.txt`. Leave out the price of a replacement kit. That gives you a useful [second test](/en/guides/0.9/testing/).

> Water samples must arrive at the laboratory within four hours.

## 2. Create and fill the knowledge base {#ingest}

1. Open **Sources of Knowledge → Knowledge Bases → Create Knowledge Base**. Name it `Field course`, add a description and confirm. In this example the saved name is `field_course`.
2. Open it and choose **Ingest content**. Select the file and a text processor such as `simple_ingest`. Choose **Upload file** once.
3. In **Files**, wait for processing to finish. If it fails, inspect the job details and check that the processor accepts the format before retrying.

{{< capture src="/en/guides/0.9/img/knowledge-ingest.png" alt="File field-course.txt selected with the simple_ingest processor." caption="The available processors depend on the installation." >}}

## 3. Find the sentence {#query}

Open **Query**, enter “water samples” and choose **Submit query**. Check both the filename and the four-hour rule. A high similarity score alone cannot tell you whether the result answers your question.

{{< capture src="/en/guides/0.9/img/knowledge-query.png" alt="Query result from field-course.txt containing the four-hour rule." caption="This check reads the retrieved text before any model answers." >}}

## 4. Use it in an assistant {#attach}

Create another assistant, for example `Field_library`. Reuse [the tutor’s instructions](/en/guides/0.9/files/#attach). Before saving, choose **Simple Rag** and tick `field_course`. Keep `{context}` for the passages and `{user_input}` for the question. [Repeat the tests](/en/guides/0.9/testing/#questions) and compare the answers.

{{< capture src="/en/guides/0.9/img/assistant-field.png" alt="Field_tutor with a description, system prompt and Default model selected." caption="Simple Rag is selected and the field_course box is ticked." >}}
