---
title: "Give an assistant one reference file"
description: "Choose between a single reference and a searchable collection. Preview, replace and remove your own files."
translationKey: v09-files
weight: 80
---

## Decide how much the model should read {#choose}

For a short lab protocol that applies to every answer, send one reference with each question. For a handbook with many unrelated sections, [look up selected passages](/en/guides/0.9/knowledge/#query). For a [student attachment](/en/guides/0.9/student-chat/#files), open the conversation. These files have different audiences.

## Check a PDF before saving {#attach}

1. Create a new assistant. Under **Advanced Mode** choose **Single file RAG** (`single_file_rag`) in the retrieval options. Keep `{context}` for the reference and `{user_input}` for the question in the [prompt template](/en/guides/0.9/templates/#placeholders).
2. Upload a PDF with selectable text or choose an existing reference. TXT, Markdown, JSON and DOCX also work. A scan needs text recognition first. For a diagram, supply a description or use a picture with a vision model.
3. Save and ask for the exact deadline. Check that the answer matches the PDF. Anyone using the assistant may see the words it quotes. Only use sources that this audience and model may receive.

## Check a file or replace it {#manage}

Open **Sources of Knowledge → My files**. Search by name and select **View**. For a PDF, check the extracted text. **Download** retrieves the original. The preview can be shorter than the full file.

{{< capture src="/en/guides/0.9/img/reference-preview.png" alt="Extracted text of a short PDF in My files." caption="The example contains just “Study trees.” Check equations, numbers and units in your own file." >}}

For a new PDF or image, upload a different filename, select it in the assistant and test again. Keep the old copy until every reference has been changed. Deletion is permanent and can break links.

The [reference limits](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/single-file-sources.md#limits) are 100,000 extracted characters or 25 megapixels. Your organization and the model may impose lower limits.
