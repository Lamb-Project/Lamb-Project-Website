---
title: "Keep originals and inspect conversions"
description: "Use a library to compare a document with its Markdown before making it searchable."
translationKey: v09-libraries
weight: 250
needs: "A course document you may upload. A library keeps a copy and the text extracted from it."
result: "You compared the extract with the original and know which version you want an assistant to use."
---

## Store a document {#import}

1. Open **Sources of Knowledge → Libraries → + New Library**. Give the library a course name and create it. Open **View** on its row.
2. Choose the [field note](/en/guides/0.9/knowledge/#note), select **Upload** and wait for `ready`. If asked to wait before another import, let the indicated time pass. Check the list before trying again.

## Compare the two versions {#inspect}

Open the filename. Look for the processor and page count. Use **Download Markdown** and **Download original** when available. Sign in to retrieve the documents. A permanent path in the details does not grant learners access.

{{< capture src="/en/guides/0.9/img/library-item.png" alt="A text document with its import details and both downloads." caption="Find the same sentence in both files. Check symbols, units and accents." >}}

## Use the checked text {#use}

A library item is not automatically part of the assistant’s search. Save the verified extract as a text file with its source and date. [Ingest it in a knowledge base](/en/guides/0.9/knowledge/#ingest), query it and select that base when creating the assistant.
