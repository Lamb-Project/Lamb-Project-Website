---
title: "Connect a learning tool to an assistant"
description: "Limit a Creator API key to the intended assistants, test the connection and check a separate LMS launch."
translationKey: v09-learning-tool
weight: 310
---

For an ordinary course chat, [publish an assistant](/en/guides/0.9/publishing/) and configure the course activity. Follow this guide when building a separate application with its own interface, such as a tutor followed by a reflection form.

## 1. Choose what the application may open {#key}

Ask the organization administrator to enable Creator API access. Publish the test assistant and open the API keys page. Create a key with a recognizable label and an expiry date. Select just the assistant the tool needs. An empty selection can include **all published assistants you can use at that moment**. Check the list before confirming.

Copy the key once into the application server’s secret storage. Keep it out of the browser and the LMS configuration. A student’s [LLM access key](/en/guides/0.9/llm-access/) has a different purpose.

## 2. Verify a request {#verify}

From the server, use the key as a bearer token. Request `GET /v1/models` and check the returned list. Pass the exact assistant `id` as `model` in `POST /v1/chat/completions`. Send a harmless question. If the list is empty, check publication, the key’s selection and the teacher’s current permissions.

## 3. Test the separate tool {#tool}

The [application template](https://github.com/Lamb-Project/lamb-tool-template/tree/4ad73dc9e278c9a1da2d7f2095c92d96915a2614) has its own LTI 1.1 settings. Register the application’s launch URL and credentials in a test course. Check the teacher’s assistant picker, student response, saved work and grade scale after a reload. Verify the grade in the LMS. Retire the test key when finished.

[Earlier illustrated example with 0.8](/en/guides/0.8/learning-tool/) · [Developer resources](/en/developers/)
