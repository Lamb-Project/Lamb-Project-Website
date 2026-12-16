---
title: "Connect a learning tool to an assistant"
description: "Limit a Creator API key to the intended assistants, test the connection and check a separate LMS launch."
translationKey: v09-learning-tool
weight: 210
needs: "An application with a server, a test LAMB address and an assistant owner who can authorize one published assistant."
result: "Your server sees just the agreed assistant and receives a reply using its exact ID."
---

LAMB teachers use a workspace called **Creator** to prepare assistants. Here your application will call one of those assistants, complete with its instructions and sources. To manage resources in a terminal instead, go to the [Creator command line](/en/guides/0.9/cli/).

## 1. Choose what the application may open {#key}

Ask the organization administrator to enable API access. Arrange a published test assistant and confirm its numeric ID with the owner. Use an authorized Creator account to open the API keys page. Give the key a label and expiry, select **only that assistant** and check the selection. Leaving the list empty can include every published assistant available to this account at that time.

Copy the key once into the application server’s secret storage. Keep it out of the browser and course settings.

## 2. Verify a request {#verify}

Send `Authorization: Bearer <key>` from your server to the verified LAMB address on both requests. Start with `GET /v1/models`. In `data` check for exactly the agreed ID, for example `lamb_assistant.42`. If a different assistant appears, stop and check the key’s scope. If the list is empty, check publication and current permissions.

Replace the example ID with the returned value. Send this JSON to `POST /v1/chat/completions` and check the reply in `choices[0].message.content`.

```json
{
  "model": "lamb_assistant.42",
  "stream": false,
  "messages": [
    {
      "role": "user",
      "content": "I collected the sample at 10 am. When is it due?"
    }
  ]
}
```

## 3. Optional · Test integration with a course {#tool}

The [application template](https://github.com/Lamb-Project/lamb-tool-template/tree/4ad73dc9e278c9a1da2d7f2095c92d96915a2614) has its own LTI 1.1 settings. Register the application’s launch URL and credentials in a test course. Check the teacher’s assistant picker, student response, saved work and grade scale after a reload. Verify the grade in the LMS. Retire the test key when finished.

[Earlier illustrated example with 0.8](/en/guides/0.8/learning-tool/) · [Developer resources](/en/developers/)
