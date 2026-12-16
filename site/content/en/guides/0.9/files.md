---
title: "Give a second assistant one file"
description: "Give the tutor a lab rule, compare two answers and check what text is being sent."
translationKey: v09-files
weight: 30
needs: "Your [first assistant](/en/guides/0.9/first-assistant/). Use the sample file below."
result: "You can tell which assistant has the rule and show how the file supports a 2 pm deadline."
---

## Read the sample file {#choose}

The entire file is one sentence. It gives the deadline and says nothing about the price of a replacement kit. We will ask about both.

{{< course-note label="Download field-course.txt" >}}
Water samples must arrive at the laboratory within four hours.
{{< /course-note >}}

This time, LAMB will send the **whole note** to the model with the question. Students may see anything it quotes. Only use material you may share with the class and the model service.

## Create Field_tutor {#attach}

The setting that decides which sources to use is locked after the first save. Keep `Field_coach` for comparison. Choose **Create Assistant**, name the new one `Field_tutor`, enter the description “Plan a sampling trip.” and leave **Default model** selected. Replace the system prompt.

> Ask when I collected the water sample. Use the attached rule to help me work out the deadline. If the file leaves something out, say so.

1. Under **RAG Processor**, choose **Single File Rag**. RAG means supplying reference material when answering a question. Here the reference is your one file.
2. Use **Upload New File** and select `field-course.txt`. Check that the circle beside the filename is selected.
3. In **Prompt Template** put the file first, then the student’s message. Copy the following lines and save.

```text
{context}

{user_input}
```

{{< capture src="/en/guides/0.9/img/teacher-file.png" alt="Single File Rag with field-course.txt selected in Field_tutor." caption="The reference is part of the assistant. Each new chat with this tutor can use it." >}}

## Ask both assistants the same question {#compare}

In a fresh chat with each assistant, ask this.

> I collected the sample at 10 am. When is it due?

`Field_coach` should ask for the lab rule. `Field_tutor` can add four hours to 10 am and explain why the deadline is **2 pm**. If it gets the right time by guessing, ask it to quote the rule. Compare the quote with your file.

{{< capture src="/en/guides/0.9/img/teacher-answer.png" alt="Chat with Field_tutor and the answer about the deadline." caption="This is a practice reply from a local simulator. Use New in Chat History to start again." >}}

## Check a file or replace it {#manage}

If the answer is wrong, open the saved assistant and check the selected filename and both placeholders. If you have a longer document, you can later [search for relevant passages](/en/guides/0.9/knowledge/).

{{% details title="Using a PDF or a different file" closed="true" %}}

Upload a PDF with selectable text or choose an existing reference. TXT, Markdown, JSON and DOCX also work. A scan needs text recognition first. For a diagram, supply a description or use a picture with a vision model.

Open **Sources of Knowledge → My files**. Search by name and select **View**. For a PDF, check the extracted text. **Download** retrieves the original. The preview can be shorter than the full file.

{{< capture src="/en/guides/0.9/img/reference-preview.png" alt="Extracted text of a short PDF in My files." caption="The example contains just “Study trees.” Check equations, numbers and units in your own file." >}}

For a new PDF or image, upload a different filename, select it in the assistant and test again. Keep the old copy until every reference has been changed. Deletion is permanent and can break links.

The [reference limits](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/single-file-sources.md#limits) are 100,000 extracted characters or 25 megapixels. Your organization and the model may impose lower limits.

{{% /details %}}
