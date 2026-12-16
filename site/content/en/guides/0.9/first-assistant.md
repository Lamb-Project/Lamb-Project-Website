---
title: "Create your first learning assistant"
description: "Build a fieldwork tutor, choose who manages its model and check what it does before a student uses it."
translationKey: v09-first-assistant
weight: 10
---

A student collects water at 10 am. When must the sample reach the lab? Build an assistant that helps the student work it out using the course notes.

**Before opening the form**, [prepare the note and its knowledge base](/en/guides/0.9/knowledge/). You will choose the retrieval method on the first save.

## 1. Give the tutor a job {#create}

1. Open Creator from your institution or [your course](/en/guides/0.9/creator-codes/). Check the organization and whether you are working in [a Team](/en/guides/0.9/teams/).
2. In **Learning Assistants → Create Assistant**, name it `Field_tutor`. Describe it for students, for example “Plan a sampling trip and check the laboratory deadline.”
3. In **System Prompt**, write the instructions the assistant should follow. Try this.

> Help students plan a sampling trip. Ask when they collected the sample. Use the course notes. If a rule is missing, say so.

4. Under **RAG Processor**, choose **Simple Rag**. Tick `field_course`. Keep `{context}` and `{user_input}` in the template.

{{< capture src="/en/guides/0.9/img/assistant-field.png" alt="Field_tutor with a description, system prompt and Default model selected." caption="Simple Rag is selected and the field_course box is ticked." >}}

## 2. Choose a model {#model}

- **Default model** follows the organization’s choice. A change by the administrator can affect the next answer.
- **Fast model** uses the organization’s fast option. If none is configured, LAMB uses the default and keeps your preference.
- For a particular provider and model, enable **Advanced Mode → Specific model**. If the organization later disables that model, requests can fall back to the default. Check the warning when you edit. Saving the replacement makes the default your new choice.

## 3. Ask the first question {#try}

Save the assistant. Open its chat and say “I have a sample.” It should ask when you took it. This tests the tutor. The **LAMB LEGATUS** panel is for help with authoring.

[Test three questions](/en/guides/0.9/testing/). After changing the instructions, start a new conversation. An existing conversation keeps its original system prompt.
