---
title: "Prepare PDFs and improve retrieval"
description: "Choose how to split a source, verify an illustration and repair a passage that lost its context."
translationKey: v09-managing-knowledge
weight: 240
needs: "A [knowledge base](/en/guides/0.9/knowledge/) you can edit and the original source for comparison."
result: "You can trace an answer to a passage that still includes the conditions or exceptions in the original."
---

## Choose a processor {#sources}

In [Ingest content](/en/guides/0.9/knowledge/#ingest), use `simple_ingest` for plain text. If a video import fails, obtain an authorised transcript, check the speaker names and upload the text.

For a PDF, try `markitdown_plus_ingest` if available. In this preview choose `standard` and adjust length and overlap. Check questions from the beginning, middle and end of the document.

**Known limits.** [Page mode](https://github.com/Lamb-Project/lamb/issues/654) can shift page references by one. [Section mode](https://github.com/Lamb-Project/lamb/issues/655) can omit text and figures. For an existing import, compare a sample with the PDF before relying on its citations.

## Check figures and tables {#images}

1. Set `image_descriptions` to `basic` for local extraction with filename labels. In this build, `llm` sends images to OpenAI. Check permission first.
2. [Query a caption](/en/guides/0.9/knowledge/#query). Check that the figure link opens from a learner account. Compare a table value with its column heading and unit in the PDF. If they came apart, upload a corrected text extract.

## Fix a source {#update}

In **Files**, the owner can use **Edit citation** to credit the source across its passages. If **Rebuild passages** is available and the four-hour rule has lost its subject, increase the chunk size or overlap. Keep overlap smaller than size. Rebuild, repeat the same query and check that the rule and “water samples” now appear together.
