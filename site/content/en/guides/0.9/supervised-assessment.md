---
title: "Run a supervised assessment"
description: "Collect a PDF from the course, review the assistant's mark and feedback, then send the teacher's grade to Moodle."
translationKey: v09-supervised-assessment
weight: 220
---

**LAMB 0.9 preview · teachers and students.** The student submits one PDF through an LMS activity. The teacher decides when to run the evaluation, what feedback to give and when to send the grade. A model's proposal is private to the teaching team.

## Before you open the course {#before}

- Ask your administrator to [connect the activity tool](/en/guides/0.9/first-administration/#activity). For grade return, enable grading and let the external tool send scores. Use the same activity link for teachers and students.
- Prepare a [published assistant with a rubric](/en/guides/0.9/rubrics/). Check its model and permissions. The evaluation sends text extracted from the PDF to the configured model. Names in the file may travel with it. Use an approved service and remove unnecessary personal data.
- Try the entire exercise in a test course with a separate student account.

## Teacher · Set up the activity {#setup}

1. Add the LAMB external tool to the course, save it and open it as a teacher. Choose the organization, **Supervised Assessment** and one evaluator. If the list is empty, check the selected organization, the assistant's publication, your access and the attached rubric.
2. Enter a title and the task students will read. For this exercise, ask for the tokenizer command, its output and an explanation of the count.
3. Choose where the evaluator receives the task. The recommended option adds it to the evaluator's instructions. You can put it before each submission instead. Here the assistant already has the full task, so choose **Do not send it**. Check this setting on older activities.
4. Choose **Individual** or **Group**. For groups, set a maximum of 2 to 20 students. Set the deadline in the displayed time zone, choose the language and save. For a strict cutoff also set the availability window in the LMS. The activity shows when the deadline has passed.

{{< capture src="/en/guides/0.9/img/assessment-setup.png" alt="Individual tokenizer exercise with an assignment already in the assistant and a deadline of 17:00 in Madrid." caption="The teacher sees Madrid time. The same instant appears as 11:00 in Bogotá on 21 January 2029." details="#screenshots" >}}

## Student · Submit the PDF {#submit}

Read the cover, headers and signature before sending. The model can receive names, surnames, phone numbers and ID numbers in the extracted text. Omit any that the task does not require. [What the institution checks](/en/privacy/).

1. Open the activity from the course. Read the task and check the local deadline. Export a PDF with selectable text. For this test use a document containing just `Output: 2`.
2. Select `tokens.pdf` and check the filename. Add an optional note to the teacher, choose **Submit** and wait for confirmation. Reopen the activity to verify the submitted file.

{{< capture src="/en/guides/0.9/img/assessment-submit.png" alt="The student has selected tokens.pdf and can add a note before submitting." caption="Selecting the file stages it. Submit it and check the confirmation." details="#screenshots" >}}

- **Groups.** One person uploads the PDF and shares the group code privately. The others choose **Join group** and enter the code. Check the names. Only the person who uploaded the file can replace it.
- **Replacement.** Use **Replace submission** only when a new review is needed. The previous mark can remain in the LMS gradebook until the teacher sends a new one.
- **Files.** Only a real PDF with a `.pdf` name is accepted. Renaming a Word file will fail. There is no OCR here. A scan needs a text layer. Upload and model limits depend on the installation and provider. If a large report fails, check those limits with the administrator.

## Teacher · Check and save the review {#review}

1. Reopen the course activity, select the submission and choose **AI Evaluation**. Wait for the result. Use **Show** to read the model's feedback and compare it with the original PDF.
2. The [worked rubric](/en/guides/0.9/rubrics/#score) gives **3/10** for output alone. Check each criterion, including any evidence in figures the text extractor missed.
3. Choose **Edit Grade**, enter the final mark from 0 to 10 and write the feedback you want the student to receive. Choose **Save**. Saving keeps the review in LAMB.

{{< capture src="/en/guides/0.9/img/assessment-review.png" alt="Sam Costa's submission with the teacher's score of 3 and a request to explain the second token." caption="The final comment is the teacher's. Review it before sending the grade." details="#screenshots" >}}

## Teacher · Return the grade {#return}

Choose **Sync Grades to Moodle**. Check the result for each student, then verify the course gradebook. With LTI 1.1 the activity needs an outcomes destination. With LTI 1.3 the LMS must permit the grade service (AGS). The LMS scales the score to its grade item. In a separate Moodle test, **8.9/10** appeared as **89/100**.

**Student.** Reopen the activity after the teacher publishes the grade. It shows the confirmed mark and teacher feedback. While publication is pending, check with the teacher. The gradebook and the activity may display different scales.

## If something goes wrong {#help}

| Symptom | Next step |
|---|---|
| The PDF has no readable text | Export a text PDF, check that you can copy a sentence and replace the file. |
| The status check stopped | Choose **Check evaluation status** before starting another run. A lost connection can leave the first run active. |
| No usable mark or a failed evaluation | Inspect the PDF and the model response if available. Check the evaluator, rubric and provider. Correct the problem before retrying or enter a reviewed mark by hand. |
| The LMS did not accept a grade | Check grade permissions, reopen from the course and make sure each affected student launches that activity after grading is enabled. Retry synchronization and check the gradebook. |

## About the screenshots {#screenshots}

Captured on 16 December 2026 in the LAMB 0.9 native chat preview ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). The exercise used fictional accounts, a real PDF and a local model simulator. Grade return was checked separately with Moodle 4.5.
