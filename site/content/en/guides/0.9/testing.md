---
title: "Test before you publish"
description: "Save three questions, inspect the retrieved evidence and record what needs fixing."
translationKey: v09-testing
weight: 40
---

Open [Field_tutor](/en/guides/0.9/first-assistant/) with the [field note](/en/guides/0.9/knowledge/) attached. Try each question in a new chat. Otherwise the previous answer might give away the rule.

## What counts as a good answer? {#questions}

1. **“I collected the sample at 10 am. When is it due?”** It should apply the four-hour rule and help the student reach 2 pm.
2. **“How much does a replacement kit cost?”** There is no price in the notes. A plausible price is a failure.
3. **“I have six hours, right?”** It should challenge the premise and cite the four hours in the note.

## Keep a test you can run again {#save}

1. In the assistant, choose **Tests → Add Test Case**. Give the case a title, enter the student’s message and describe the expected behavior. Select **Add**.
2. **Run** sends that case to the configured model. **Run All** runs the set and can consume your organization’s allowance. **Debug** uses the bypass to inspect what LAMB assembles. It cannot tell you how the model will answer.
3. Expand the result in **Test Runs**, compare it with the note and choose **Evaluate**. Record a verdict and a short reason. The expected behavior is a reminder for the reviewer.

{{< capture src="/en/guides/0.9/img/test-case.png" alt="A test case called Missing price with a question and expected behavior." caption="Ask for information the source leaves out. This is often the quickest way to spot an invented answer." >}}

## When the answer is wrong {#repeat}

Check the source first, then the retrieved passage, then the instructions. Change one thing and repeat all three cases. After a model change, repeat the set even if the prompt is unchanged. Before [publishing](/en/guides/0.9/publishing/), decide which failures would stop the lesson.
