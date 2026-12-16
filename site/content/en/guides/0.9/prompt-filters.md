---
title: "Give each conversation its own values with prompt filters"
description: "Write markers such as {{RANDOM:25-70}} in an assistant's instructions so that every conversation gets its own numbers: a different client, budget or exercise for each student, fixed for the whole conversation."
translationKey: v09-prompt-filters
weight: 280
needs: "An unpublished [practice assistant](/en/guides/0.9/first-assistant/) and an exercise where one value can vary."
result: "The value stays fixed in one conversation. A fresh chat makes a new draw within the allowed range."
---

**For teachers.** A prompt filter fills in values in an assistant's instructions when a conversation starts. With the filter that ships with LAMB 0.9, you write `{{RANDOM:25-70}}` in the system prompt and each new conversation gets its own whole number between 25 and 70. The number stays the same for the whole of that conversation.

The screenshots are real captures of the 0.9 release candidate with an invented organization and teacher. [About the screenshots](#screenshots).

## What it is for {#uses}

- **A role-play with a different case each time.** Students interview a client: one gets a bakery with 4 employees and 46,000 euros, the next one 11 employees and 30,000 euros.
- **An exercise with different numbers for each student.** The same problem, other data, so that students cannot copy one answer.
- **A case study with a different starting point.** A budget, a deadline, a population size, drawn within limits you choose.

## Before you start {#before-you-start}

- Your institution runs **LAMB 0.9**.
- You can edit the assistant in LAMB Creator. The filter is in **Advanced Mode** of the assistant form.

## Add a prompt filter {#add}

1. Open the assistant and its **Edit** tab, or **Create Assistant** for a new one. Switch on **Advanced Mode**. The **Prompt filters** panel appears on the right.
2. In **System Prompt**, write a marker where each value goes: `{{RANDOM:minimum-maximum}}`. For example:

   ```text
   You play the owner of a small bakery who wants a web shop. Students interview you
   to find out what you need. Stay in role and answer only what you are asked.

   Your facts for this conversation: you have {{RANDOM:3-12}} employees, a budget of
   {{RANDOM:25-70}} thousand euros, and you need the shop running in {{RANDOM:2-9}} months.
   Do not say that these values were assigned to you.
   ```

3. In **Prompt filters**, choose **Add random integers**. The filter appears in the list as **1. Random integers**, ticked.
4. Choose **Preview sample**. The panel shows the instructions with one possible draw. The preview changes nothing: the instructions you wrote and real conversations stay as they are.
5. Save the assistant and open a new chat.

{{< capture src="/images/guides/0.9/prompt-filters-editor.png" alt="Assistant editor in Advanced Mode: the system prompt of a bakery-owner role-play with three RANDOM markers, and on the right the Prompt filters panel with one Random integers filter and a sample where the markers became 4, 46 and 8" caption="The bakery owner to interview. The sample on the right is one possible draw. LAMB 0.9, invented data." >}}

{{< capture src="/images/guides/0.9/prompt-filters-panel.png" alt="The Prompt filters panel alone: the explanation, the marker syntax, the ticked Random integers filter with Move up, Move down and Remove, the Add random integers and Preview sample buttons, and the sample text" caption="The Prompt filters panel. The sample is not saved anywhere." >}}

## The rules {#rules}

- **The marker goes in the system prompt.** A marker in the prompt template, or in the system prompt of an assistant without the filter, reaches the model as written.
- **Whole numbers only.** Both limits are included, may be negative, and may be written in either order: `{{RANDOM:70-25}}` works like `{{RANDOM:25-70}}`.
- **Each marker draws its own number.** Two markers with the same limits can give two different numbers. There is no way to repeat one drawn value in two places.
- **The values are drawn when the conversation starts and do not change during it.** LAMB stores the instructions with their values for that conversation and uses them on every message.
- **A new conversation draws again,** also for the same student.
- **The assistant can say the values if asked.** They come from a secure random source, so nobody can predict them, but they are not secret. Tell the assistant in the instructions how to treat them, as the example does with its last sentence.
- **An edit applies to conversations that start afterwards.** A conversation already in progress keeps the instructions it started with.
- **Limits.** At most 100 markers, instructions up to 100,000 characters, and limits between minus and plus one million million. A marker LAMB cannot read stops the save, with the message "Invalid random marker. Use {{RANDOM:minimum-maximum}} with integer bounds."

## Check it before students use it {#check}

1. **Preview sample** a few times: every draw should give a case you would accept.
2. In the **Chat with** tab of the assistant, start two new conversations and ask for the values: they should differ between the two conversations and stay the same within each.
3. In **Tests**, each test run draws its own values. Write expected answers that hold for any value in the range, for example "uses the budget it was given and does not change it during the interview" rather than a number.

## With LAMB LEGATUS or the command line {#legatus-cli}

- **LAMB LEGATUS:** ask it, for example, "Turn on random values for client_interview". It proposes the change and waits for your approval. "Turn off random values" works the same way.
- **Command line:** `lamb assistant create` and `lamb assistant update` take `--random-filter` to switch the filter on and `--no-random-filter` to switch it off, and `lamb assistant preview-filters` shows one possible draw, as **Preview sample** does:

  ```text
  lamb assistant update 42 --system-prompt 'Client age: {{RANDOM:25-70}}' --random-filter
  lamb assistant update 42 --no-random-filter
  lamb assistant preview-filters 42
  ```

## Other filters and limits {#limits}

- For a whole exercise, [choose a Notepad page](/en/guides/0.9/notepads/) by title, position or random draw. The activity dashboard records the page and revision.
- A draw is fixed for one conversation. Two students can draw the same value. Avoid using it to allocate unique graded questions.
- **Programs that call LAMB directly** must keep the conversation, or the settled instructions, from one message to the next ([release notes](/en/releases/0.9/#prompt-lifecycle)).

**Expected result:** your assistant gives each new conversation its own values, the values stay the same within a conversation, and you have checked that every draw gives an acceptable case.

## About the screenshots {#screenshots}

The images are real captures of LAMB 0.9 (version label `v0.9-dev.1`), taken on 29 November 2026 from a test deployment running the development branch. The organization, the teacher and the assistant are invented. The capture sent nothing to a model.
