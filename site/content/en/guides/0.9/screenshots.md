---
title: "About these screenshots"
description: "Check the build, dates and test conditions behind the examples."
translationKey: v09-screenshots
weight: 400
---

## Which build is shown? {#build}

The new screenshots were taken on 16 December 2026 on [LAMB 0.9, revision `d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5). They show running software with fictional people, courses and documents. The screen language follows the guide where a translated capture is available. Other examples show English controls.

## What was checked? {#examples}

- For the [one-file exercise](/en/guides/0.9/files/) we checked that the rule reached the model only for the assistant with the file. A local simulator returned repeatable answers. The test verifies what the assistant receives and how a teacher records a verdict. Try the questions with your own approved model.
- The [collection exercise](/en/guides/0.9/knowledge/) used the LAMB knowledge-base server and a local test service for embeddings. The query retrieved the sentence shown. The similarity score belongs to this example.
- The student chat used signed test launches. A separate Moodle 4.5 course checked first entry, opening a new tab and returning to the same conversation.
- For the PDF exercise a local simulator returned a repeatable score. The example shows a teacher reviewing it. A different model can propose a different mark.
- The [Creator code](/en/guides/0.9/creator-codes/#screenshots) and [random number](/en/guides/0.9/prompt-filters/#screenshots) guides identify the older examples they retain. Check your revision and organization settings if controls differ.

[Return to the 0.9 guides](/en/guides/0.9/)
