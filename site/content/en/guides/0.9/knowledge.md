---
title: "Add and check your course materials"
description: "Upload one note, retrieve a sentence and connect the knowledge base to a new assistant."
translationKey: v09-knowledge
weight: 20
---

With retrieval-augmented generation (RAG), LAMB looks up passages from your sources and includes them in the request to the model. Start with one sentence you can check. Use only material your institution permits you to send to its indexing and model services.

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

[Create the tutor](/en/guides/0.9/first-assistant/). Before saving, choose **Simple Rag** and tick `field_course`. Check that the template contains `{context}` for the passages and `{user_input}` for the question. If the assistant is already saved with **No Rag**, create another one. The processor is locked on edit.
