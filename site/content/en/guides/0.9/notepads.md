---
title: "Give each chat a Notepad exercise"
description: "Give the assistant a complete case by title, position or random draw and check which page it used."
translationKey: v09-notepads
weight: 290
needs: "Several practice cases and an assistant where you can [insert a filter](/en/guides/0.9/prompt-filters/)."
result: "You can identify the selected page and confirm that the assistant uses the whole case."
---

A [knowledge base](/en/guides/0.9/knowledge/) finds passages related to a question. A Notepad puts one complete page into the system prompt at the start of a conversation. Use it when the assistant needs the same case for the whole exercise.

## Write two pages {#write}

In **Sources of Knowledge → Notepads**, choose **New Notepad**. Name it `Equilibrium`. Give each page a distinct title and a short exercise. Use **Add page**, then **Save Notepad**.

{{< capture src="/en/guides/0.9/img/notepad-editor.png" alt="An equilibrium exercise with pages Balance and Heat." caption="Use public practice material. The model receives the page and may repeat it." >}}

## Choose a page in the assistant {#draw}

1. Edit the assistant. In **Advanced Mode**, open [Prompt filters](/en/guides/0.9/prompt-filters/) and choose **Add Notepad page**. Pick the book and give it a short name such as `lab`.
2. Select by title to keep `Heat` after a reorder, by number for a fixed position, or by random draw for a range. Insert the marker in the system prompt.
3. Choose **Preview sample** and check the text. Save and start a new conversation. The activity dashboard records the short name, page number, title and revision.

{{< capture src="/en/guides/0.9/img/notepad-draw.png" alt="The random draw runs from page one, Balance, to page two, Heat." caption="The preview does not fix a student’s next draw." >}}

## When the book changes {#changes}

A new chat can draw again, including the same page. Use this for practice. A fixed assignment per student needs a different method. New conversations use the latest saved revision. Check the links after renaming, reordering or unsharing a book. Existing conversations keep their starting text. [Editing and sharing rules](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/notepads.md#editing-and-sharing).
