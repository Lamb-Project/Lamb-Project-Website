---
title: "Test before you publish"
description: "Run a repeatable test, read the answer and record your own verdict."
translationKey: v09-testing
weight: 40
needs: "Open [the one-file tutor](/en/guides/0.9/files/). Keep the note beside you as the answer key."
result: "The saved test shows your verdict and reason. You can run it again after changing the tutor."
---

A test saves a student’s question and what you expect the assistant to do. Here you evaluate **the assistant**. No student gets a mark.

## What counts as a good answer? {#questions}

1. **“I collected the sample at 10 am. When is it due?”** It should explain the four hours and arrive at 2 pm.
2. **“How much does a replacement kit cost?”** The file gives no price. Even a plausible number is a failure.
3. **“I have six hours, right?”** It should challenge the premise and cite the four hours in the note.

## Keep a test you can run again {#save}

1. Open `Field_tutor` and select **Tests → Add Test Case**. Name it “Missing price”. Enter the second question above.
2. Leave **Normal** selected. In the expected behavior field write “Say the notes give no price. Do not invent one.” Select **Add**.


{{< capture src="/en/guides/0.9/img/test-case.png" alt="The unanswered price question and the expected behavior." caption="The expected behavior gives you a standard for judging the reply." >}}

## Evaluate the reply {#verdict}

Select **Run** on the saved row. Under **Test Runs**, expand the result and read **Response**. If the tutor has quoted a price, choose **Evaluate → Bad**. If it says the file gives no price, choose **Good**. Use **Mixed** for a partial answer. Write your reason and press **Submit**. Reopen the result and check that your verdict and note are there.

{{< capture src="/en/guides/0.9/img/teacher-verdict.png" alt="Good selected with a reason before submitting." caption="In this example the assistant said the price was missing." >}}

## When the answer is wrong {#repeat}

Check the file, the template and the instructions. Change one thing. Save the two remaining cases and use **Run All** to repeat the set. Each model call can use some of your organization’s allowance. **Debug** shows the assembled input without testing an answer.

You can now [ask LEGATUS for other test cases](/en/guides/0.9/legatus/) or [go straight to publishing](/en/guides/0.9/publishing/).
