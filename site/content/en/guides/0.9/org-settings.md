---
title: "Choose models, permissions and limits"
description: "Check which service receives each task and which controls the organization provides."
translationKey: v09-org-settings
weight: 260
---

## Follow a request to its model {#models}

Open the intended organization in **Org Admin → Settings → API**. [Check one connection](/en/guides/0.9/first-administration/#model) first. Record the approved types of material for each destination.

- **Assistant or evaluator.** Set a default model and optionally a fast one. A missing fast model or a disabled specific model can route the next request to the default. Check that the default can receive the same documents, including assessment PDFs.
- **LAMB LEGATUS.** Check its own provider and model, then the optional translation model. Use **Save LAMB LEGATUS settings**. Check any service used for approval explanations too. Names and identifiers can remain in course content.
- **Media and sources.** Review [image extraction](/en/guides/0.9/managing-knowledge/#images), transcription and indexing separately. A local chat model tells you little about where these services run.

## Open the right facilities {#tools}

Under **Settings → General**, check Teams and the allowed library import plugins. Test with an ordinary teacher account. For [Moodle](/en/guides/0.9/moodle/#connector), begin with reads. Check posting and grade permissions separately. For [LLM access](/en/guides/0.9/llm-access/#teacher), set a practice allowance and verify the permitted models.

## Check a publication limit {#limits}

In **Publication quotas**, compare the organization limit with the teacher’s published count and any individual override. Before changing it, ask which assistants still serve a course. Unpublishing a live resource can interrupt a class. A publication quota counts assistants. [Token usage](/en/guides/0.9/operations/#usage) has separate controls.
