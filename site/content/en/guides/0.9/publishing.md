---
title: "Publish an assistant and open the course"
description: "Publish in Creator, configure the LMS activity and check the same link as teacher and student."
translationKey: v09-publishing
weight: 50
---

## 1. Make the assistant available {#publish}

After [testing](/en/guides/0.9/testing/), open the assistant in Creator. In **Properties**, check that it is enabled and select **Publish**. Confirm that the action changes to **Unpublish**. For a [Team](/en/guides/0.9/teams/), the owner publishes. Sharing with another teacher gives that person access in Creator. The course still needs its own activity.

{{< capture src="/en/guides/0.9/img/field-properties.png" alt="The Field_tutor properties page with the Publish button beside Export." caption="Check the organization and the source before making the assistant available." >}}

## 2. Configure a new chat activity {#setup}

1. In a test course, add the institution’s [LAMB activity tool](/en/guides/0.9/lti/). Save the link and open it as an instructor. If asked, use your organization’s [Creator code](/en/guides/0.9/creator-codes/).
2. Choose the organization, **AI Chat Activity** and the published assistant. If it is missing, check the organization, publication and permissions. Review the filters for shared assistants and assistants with a rubric.
3. **Decide whether to show student names before saving.** Teachers can read conversations in this new activity. LEGATUS can analyse them on their behalf. Identification adds the LMS display name. Leaving it off hides the account identity, but names can appear in messages or files. The choice is fixed for this activity.
4. Choose **Save & Launch**. Reopen the link as a teacher to reach the dashboard.

## 3. Check both sides {#verify}

As a separate enrolled student, [open the chat](/en/guides/0.9/student-chat/), read the notice, ask one question and return from the LMS. As a teacher, check the conversation and the name setting in [the dashboard](/en/guides/0.9/activity-analysis/). If the setting is wrong, create and test a replacement activity before admitting the class.
