---
title: Release notes
description: What changed in each LAMB version, why it changed and what an installation needs to do about it.
translationKey: releases
weight: 9
---

These pages record what each LAMB version adds and changes, the reason for each change and what an administrator has to do when upgrading. They are written against the code: every entry names the public issue or the place in the source where it can be checked.

| Version | Status on 16 December 2026 | Notes |
|---|---|---|
| **0.9** | Preview on `dev`, revision `d6c85bdf`. | [Native chat, Teams, Notepads, LTI 1.3 and assessment](/en/releases/0.9/) |
| **0.8** | Tagged `v0.8` on 11 November 2026. | [What's new in LAMB 0.8](/en/releases/0.8/): course activities as modules, file evaluation, LLM access. [Source at the tag](https://github.com/Lamb-Project/lamb/tree/v0.8) |
| **0.7** | Tagged `v0.7` on 20 October 2026. | [What's new in LAMB 0.7](/en/releases/0.7/): LAMB LEGATUS, the Moodle connection, support access, creator API keys. [Source at the tag](https://github.com/Lamb-Project/lamb/tree/v0.7) |

## Coming from 0.7 {#coming-from-07}

An installation that moves from 0.7 to 0.9 receives the 0.8 and the 0.9 changes together, because 0.9 is built on 0.8. Read both pages. The short version:

- **Chat runs in LAMB in 0.9.** Review [the conversion procedure](/en/guides/0.9/installation/#upgrade) before replacing the old service.
- [Course activities](/en/guides/0.9/publishing/) can include chat, Supervised Assessment, LLM access and a Team RAG workshop, depending on the institution.
- **Restore a backup in isolation first.** Check access, conversation history, files and grades on the copy.
- **One behaviour changes for conversations in progress.** From 0.9 a conversation keeps the system prompt it started with. See [Upgrade notes](/en/releases/0.9/#upgrade-notes) before you choose the day.
- **Administrator setup.** Check [LTI registration](/en/guides/0.9/lti/), [Creator codes](/en/guides/0.9/creator-codes/) and any optional services such as [LLM access](/en/guides/0.9/llm-access/).

## How to read the status {#status}

A **release candidate** is a version under test. It runs on the project's development instance and may still change before it is tagged. A **tagged** version is the one installations are expected to run. The label in the top left corner of LAMB Creator shows the version an installation runs, and what a teacher sees also depends on what the organization has enabled. See [Versions and feature availability](/en/availability/).

Choose the illustrated guides for [0.8](/en/guides/0.8/) or the [0.9 preview](/en/guides/0.9/).
