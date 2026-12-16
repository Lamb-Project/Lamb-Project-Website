---
title: "Connect LAMB and Moodle"
description: "Set up a course link and decide separately whether teachers can use Moodle data with LEGATUS."
translationKey: v09-moodle
weight: 120
---

Use Moodle’s standard external tool for courses. The optional connector gives LEGATUS access to a teacher’s Moodle account. An ordinary LTI activity works without that connector. Neither route requires a custom Moodle plugin.

## 1. Register the external tool {#activity}

In Moodle site administration, find **External tool → Manage tools** and configure a tool manually. Name it clearly, such as “LAMB course activity”. Make it available to the pilot course.

- **LTI 1.3.** Follow the [two-way registration](/en/guides/0.9/lti/#register). In Moodle use the public keyset URL. Copy Moodle’s platform details back into LAMB, including the deployment ID.
- **LTI 1.1.** Enter the public URL ending in `/lamb/v1/lti/launch` and the matching [global consumer key and original secret](/en/guides/0.9/first-administration/#activity). The masked value cannot be copied back as the secret.

## 2. Try the same link twice {#check}

1. As a teacher, turn editing on. Add an external tool, choose the configured LAMB tool and save. Open it and [configure a chat](/en/guides/0.9/publishing/).
2. As a second, enrolled student, open the link, read the notice and enter. If Moodle embeds the tool, open the chat in the offered tab. Send a question, exit and reopen the same Moodle activity. Look for your conversation.

{{< capture src="/en/guides/0.9/img/moodle-entry.png" alt="Moodle opens the LAMB notice for the Classroom activity." caption="Tested with a separate learner in Moodle 4.5." >}}

## Check grade return {#grade-return}

For [Supervised Assessment](/en/guides/0.9/supervised-assessment/), enable grades on the Moodle activity and allow the tool to return them. LTI 1.3 needs the grade service and line item. LTI 1.1 uses Outcomes. Check the actual gradebook with a test submission after the teacher releases the grade.

## Optional · Connect a teacher to Moodle {#connector}

**Administrator.** First approve the models and services that may receive course content, including names. Configure the [dedicated encryption key and Moodle mobile service](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/moodle-connector.md). Enable the connector for the organization with the exact HTTPS address of Moodle. Start in read-only mode. Forum posts and grade changes require separate permissions and approval.

**Teacher.** In Creator, open **Moodle**. Use your own mobile-service token or follow the automatic-login QR instructions there. Keep the token, QR and local command private. Confirm the account and list of courses. Ask [LEGATUS](/en/guides/0.9/legatus/) to list a folder in a test course before importing anything. Disconnecting in LAMB removes the stored credential. Revoke a token in Moodle if it has been exposed.
