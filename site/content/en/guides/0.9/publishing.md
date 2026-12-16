---
title: "Publish an assistant and open the course"
description: "Publish in Creator, configure the LMS activity and check the same link as teacher and student."
translationKey: v09-publishing
weight: 60
needs: "A [tested assistant](/en/guides/0.9/testing/), permission to publish it and a [practice course activity](/en/guides/0.9/start-here/)."
result: "The same link shows you a dashboard and lets an enrolled test student talk to the intended assistant."
---

## 1. Make the assistant available {#publish}

Open `Field_tutor`. Keep `Field_coach` private. The saved assistant name may have a number in front of it.

After [testing](/en/guides/0.9/testing/), open the assistant in Creator. In **Properties**, check that it is enabled and select **Publish**. Confirm that the action changes to **Unpublish**. For a [Team](/en/guides/0.9/teams/), the owner publishes. Sharing with another teacher gives that person access in Creator. The course still needs its own activity.

{{< capture src="/en/guides/0.9/img/field-properties.png" alt="The Field_tutor properties page with the Publish button beside Export." caption="Check the organization and the source before making the assistant available." >}}

## 2. Configure a new chat activity {#setup}

1. Choose **Back to the activity** to return to the link you opened at the start. If you see no bar, reopen the same course activity as a teacher. If it already has a dashboard, [add a new test activity](/en/guides/0.9/start-here/#roles).
2. Choose the organization, **AI Chat Activity** and the published assistant. If it is missing, check the organization, publication and permissions. Review the filters for shared assistants and assistants with a rubric. The organization you select here is fixed for this activity.
3. **Decide whether to show student names before saving.** Teachers can read conversations in this new activity. LEGATUS can analyse them on their behalf. Identification adds the LMS display name. Leaving it off hides the account identity, but names can appear in messages or files. The choice is fixed for this activity.
4. Choose **Save & Launch**. Reopen the link as a teacher to reach the dashboard.

{{< capture src="/en/guides/0.9/img/teacher-setup.png" alt="The chat activity has one published tutor selected." caption="The teacher left identification off. Students can still identify themselves in messages." >}}

## 3. Check both sides {#verify}

Ask someone enrolled as a test student to open that same link, read the notice and try the 10 am question. They should get the tutor, with no Creator code or setup controls. Ask them to reopen the link. Then check their test conversation in [your dashboard](/en/guides/0.9/activity-analysis/#dashboard). If the name setting is wrong, prepare a replacement activity before admitting the class.
