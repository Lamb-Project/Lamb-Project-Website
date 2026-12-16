---
title: "Start with a course question"
description: "Choose how to enter LAMB, see how an assistant reaches a course and decide what would count as a good answer."
translationKey: v09-start-here
weight: 10
---

## Choose your starting point {#roles}

- **Student.** Open your teacher’s link. [Ask a question](/en/guides/0.9/student-chat/#enter), [submit a PDF](/en/guides/0.9/supervised-assessment/#submit) or [join a RAG workshop](/en/guides/0.9/teams/#workshop). Only enter a code intended for that activity.
- **Teacher.** Sign in to Creator with the account your institution provided or open the course activity as an instructor. If the LMS asks for a [Creator code](/en/guides/0.9/creator-codes/#enter-the-code), get it from the organization administrator.
- **Administrator.** [Install LAMB](/en/guides/0.9/installation/) or [set up the first organization](/en/guides/0.9/first-administration/). Give a teacher access before testing with a student account.
- **Developer.** [Connect an application](/en/guides/0.9/learning-tool/) or [use the command line](/en/guides/0.9/cli/).

## What goes where? {#map}

**Creator** is where you prepare a lesson. Check the organization under your name. It determines the available models and tools. Choose your own workspace or a [Team](/en/guides/0.9/teams/) before creating anything. Materials saved in a Team are shared work.

An **assistant** combines instructions, a model and optional sources. For this lesson, a **knowledge base** finds passages related to a question. LAMB sends those passages to the model with the question. This is retrieval-augmented generation, or **RAG**. Check both the passage and the answer.

In the course, students open an **activity**. [Publishing](/en/guides/0.9/publishing/#publish) makes the assistant available for selection. The teacher still has to select it in the activity and save.

## Run the fieldwork lesson {#lesson}

1. [Save one rule](/en/guides/0.9/knowledge/#note). Samples must arrive within four hours. Omit the price of a replacement kit.
2. [Build `Field_tutor`](/en/guides/0.9/first-assistant/). [Test](/en/guides/0.9/testing/#questions) a sample collected at 10 am. Expect a deadline of 2 pm. Ask the price too. A good answer says the notes give no price.
3. [Connect the course](/en/guides/0.9/publishing/#setup). Try a student account. Reopen the link and [find the same conversation as a teacher](/en/guides/0.9/activity-analysis/#dashboard). Before the class starts, explain who can read the chat.
