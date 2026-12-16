---
title: "Build a rubric for a supervised assessment"
description: "Define two criteria, check a mark by hand and attach the rubric to the assistant that will review a PDF."
translationKey: v09-rubrics
weight: 350
needs: "An assignment and examples of work that should receive different marks."
result: "You can calculate a sample mark by hand and explain how each criterion contributes."
---

**LAMB 0.9 preview · teachers.** In this exercise students run a tokenizer and submit the command, its output and one explanation of the token count. A report that shows only the output deserves some credit. Decide how much before you configure the assistant.

## 1. Describe what you expect to see {#create}

1. In Creator open **Sources of Knowledge → Rubrics → Create Rubric**. Enter the title `Tokenizer_Lab`, a short description, the subject and the education level.
2. Choose **Points** and set **Maximum Score** to **2**. This gives each criterion three levels from 0 to 2. The activity will show the overall mark out of 10.
3. Enter the first criterion, Evidence, and its weight, **60**. Enter a description and the points, label and observable evidence for each level. Use **Add Level** or remove the extra row with its cross to get three levels.

{{< capture src="/en/guides/0.9/img/rubric-create.png" alt="Evidence criterion with weight 60 and three editable levels worth 2, 1 and 0 points." caption="The lowest level has a score of zero. Give it a description too." details="#screenshots" >}}

4. Choose **Add Criterion**, enter Explanation and set the weight to **40**. Use the same labels and scores for the levels. Check the total is **100%**, save and reopen the rubric under **My Rubrics**.

| Criterion | Complete (2) | Partial (1) | Missing (0) |
|---|---|---|---|
| Evidence · 60% | Command and output | Output only | No output |
| Explanation · 40% | Explains the count with an example | Describes the count | No explanation |

{{< capture src="/en/guides/0.9/img/rubric-example.png" alt="The saved table gives 60 percent to evidence and 40 percent to explanation." caption="Read across each row. Could two teachers tell the difference between adjacent levels?" details="#screenshots" >}}

## 2. Check the mark by hand {#score}

A student submits a PDF containing just `Output: 2`. That earns **1 of 2** for evidence and **0 of 2** for explanation. On a ten-point scale, `10 × (0.60 × 1/2 + 0.40 × 0/2) = 3`. A full answer could show `tokenize "fish!"`, the output `2` and an explanation that this tokenizer treats the exclamation mark as a separate token.

Use **3/10** to check the proposal. The model interprets the rubric and proposes a mark. You must still verify the evidence and arithmetic.

## 3. Edit or keep a separate version {#edit}

Open a rubric you own, choose **Edit** and click a cell. Press Enter for a short field or Ctrl+Enter (⌘+Enter on Mac) for a description. Escape cancels the cell edit. Use **Undo** and **Redo** before saving. Correct any highlighted fields, then choose **Update Rubric**. To keep the original for another course, choose **Save as New Rubric** and give the copy a distinct title.

## 4. Select it in a new assistant {#select}

1. Create an assistant, e.g. `tokenizer_lab`. Choose a model approved by your institution. In **Advanced Mode → RAG Processor**, select **Rubric Rag** (`rubric_rag`) when creating it. If the processor is locked on an existing assistant, create a new one.
2. Under **Select Rubric**, search for `Tokenizer_Lab` and select its row. Check the title in the selected area. Use **Markdown** for a table, or JSON if you prefer structured data. Leave the fixed `{user_input}` template as it is.

{{< capture src="/en/guides/0.9/img/rubric-selection.png" alt="Tokenizer_Lab selected in the assistant with the Markdown format." caption="The search box filters the choices. Select the radio button to use the rubric." details="#screenshots" >}}

3. In the system prompt give the task and the rule for missing evidence. For example, “Assess a tokenizer report. Expect the command, output and one explanation of the count. Award no evidence points without output. Give feedback for each criterion and a mark out of ten.”
4. Save, reopen and check the rubric. Test with the short answer above, a complete answer and an unrelated one. Confirm the explanation and the mark in each case.
5. [Publish the assistant](/en/guides/0.9/publishing/). If a colleague will set up the course, share the assistant with that teacher under your organization's rules. Check that they can select it from the activity.

Continue with [Supervised Assessment](/en/guides/0.9/supervised-assessment/) to submit the example PDF, review the proposal and send a mark to Moodle.

## About the screenshots {#screenshots}

Captured on 16 December 2026 in the LAMB 0.9 native chat preview ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). The example uses invented course material. The model in the demonstration is a local simulator.
