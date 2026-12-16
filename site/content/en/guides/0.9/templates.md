---
title: "Reuse prompts and writing instructions"
description: "Give several tutors the same teaching approach and check what each one receives."
translationKey: v09-templates
weight: 270
needs: "An instruction you want to reuse and an [assistant you can edit](/en/guides/0.9/first-assistant/)."
result: "You can load the template in another draft and see where LAMB will put the question and any sources."
---

## Write the two fields {#placeholders}

Open **Prompt Templates → New Template** and name it “Field tutor”. The **system prompt** describes the tutor’s job. Try this instruction.

> Ask the learner to explain their calculation. If the handout lacks a fact, say what is missing.

For a document tutor, put the following two lines in the **message template**. Keep the braces. LAMB inserts the retrieved passages and the question here. For a rubric, keep the format suggested by its processor.

```text
Course material {context}
Learner’s question {user_input}
```

## Add a paragraph {#instruction}

Open **Add a writing instruction**, preview **Paraphrase the sources** and press **Add to system prompt**. Edit the new paragraph and save. It keeps the language in which you added it.

{{< capture src="/en/guides/0.9/img/writing-instruction.png" alt="Preview of the paraphrasing instruction below the system prompt." caption="You can read the preview without changing your draft." >}}

## Apply and test {#reuse}

In the [assistant editor](/en/guides/0.9/first-assistant/#create), preserve any draft text first. **Load Template** copies both fields into the form. Select the knowledge base separately. Save and [test a question the handout cannot answer](/en/guides/0.9/testing/#questions). Repeat the check on each assistant that uses the text.
