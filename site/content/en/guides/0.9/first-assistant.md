---
title: "Create your first assistant"
description: "Give a tutor a single job. Check how it responds when a student leaves out an important detail."
translationKey: v09-first-assistant
weight: 20
needs: "[Open Creator](/en/guides/0.9/start-here/) in the organization you teach in. A course file can wait."
result: "You can reopen `Field_coach` and get it to ask for the time. You know which instruction to change if it guesses."
---

## Ask for a missing detail {#create}

An **assistant** is a chat you prepare for a purpose. Imagine a student has collected water for the lab. Before calculating a delivery time, what should the assistant ask?

1. In **Learning Assistants**, select **Create Assistant**. Enter `Field_coach` as the name and “Plan a sampling trip.” as the description.
2. **System Prompt** contains the instructions the assistant will follow. Replace the example text with these instructions.

> Help me plan a water sample delivery. Ask when I collected the sample. If I give no deadline, ask me for the lab rule. Never guess it.

## Keep the organization’s model {#model}

The **model** generates the replies. Leave **Default model** selected. Under **RAG Processor** choose **No Rag**. This tells LAMB to leave out course files for now.

In **Prompt Template** replace the whole example with `{user_input}`, including the braces. LAMB puts the student’s message there. This keeps any sample instructions in the template out of the conversation.

{{< capture src="/en/guides/0.9/img/teacher-coach.png" alt="Field_coach with No Rag, the default model and a template containing only the message." caption="Check both text boxes before saving." >}}

{{% details title="Later, if you need a different model" closed="true" %}}

- **Default model** follows the organization’s choice. A change by the administrator can affect the next answer.
- **Fast model** uses the organization’s fast option. If none is configured, LAMB uses the default and keeps your preference.
- For a particular provider and model, enable **Advanced Mode → Specific model**. If the organization later disables that model, requests can fall back to the default. Check the warning when you edit. Saving the replacement makes the default your new choice.

{{% /details %}}

## Try it yourself {#try}

Select **Save**. Open the saved assistant from **Learning Assistants** and select **Chat**. Enter this message as a student would.

> I have a water sample.

Did it ask for the time? Try adding “10 am”. The assistant still has no laboratory rule. If it invents a deadline, make the instruction more explicit, save and start a **new chat** (**Chat History → New**). The old conversation keeps its original instructions. Leave this assistant unpublished.
