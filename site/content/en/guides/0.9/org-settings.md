---
title: "Check your organization and choose its model"
description: "Sign in with the account your site administrator provided. Check one model before inviting teachers."
translationKey: v09-org-settings
weight: 130
needs: "The address of an existing LAMB installation and an organization administrator account. Ask the person running LAMB for both."
result: "Reopen the settings. The approved model is still selected and you know which teaching materials it may receive."
---

## Sign in to the right school {#open}

Open the LAMB address your institution gave you. Sign in to **Creator**, the workspace where teachers prepare assistants. Check the name under your own. This is the **organization** whose teachers, tools and usage you manage. In this example it is Campus Nord. If the name is wrong or you cannot see **Org Admin**, check your account with the site administrator before changing anything.

## Set one default model {#models}

The model is the service that generates replies. Ask which service your institution approves for the material teachers and students will send.

Open **Org Admin → Settings → API**. Check the allowed provider, its server address and credentials. If the school has no authorized connection, configure one with the site administrator. Check the connection and enable at least one model with **Manage Models**. If the list is empty, check that LAMB can reach the provider and read its model list.

Under **Global Default Model**, choose the provider, then one of its enabled models. Choose **Commit Changes**, reopen the page and check the selection. This is the organization's default when no specific model is requested.

{{< capture src="/en/guides/0.9/img/first-model.png" alt="The provider and model fields show openai and gpt-4o." caption="These are example values from a local simulator. Use a provider approved for the material you plan to submit." >}}

## Before enabling other services {#services}

- **Assistant or evaluator.** Set a default model and optionally a fast one. A missing fast model or a disabled specific model can route the next request to the default. Check that the default can receive the same documents, including assessment PDFs.
- **LAMB LEGATUS.** Check its own provider and model, then the optional translation model. Use **Save LAMB LEGATUS settings**. Check any service used for approval explanations too. Names and identifiers can remain in course content.
- **Media and sources.** Review image extraction, transcription and indexing separately. A local chat model tells you little about where these services run.

## Open the right facilities {#tools}

Start with the tools your pilot needs. Under **Settings → General**, check whether teachers can create Teams and which library imports are available. Confirm that course staff understand what may be shared. Leave optional Moodle data access and student model keys for separate trials. The standard course link works independently of these features.

## Check a publication limit {#limits}

In **Publication quotas**, compare the organization limit with the teacher’s published count and any individual override. Before changing it, ask which assistants still serve a course. Unpublishing a live resource can interrupt a class. A publication quota counts assistants. Token usage has separate controls.
