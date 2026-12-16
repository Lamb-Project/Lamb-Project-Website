---
title: "Build assistants together in a Team"
description: "Invite a colleague, check permissions and run a practical RAG workshop for students."
translationKey: v09-teams
weight: 190
---

A Team belongs to one organization. The organization provides the models and pays for usage. Each person enters with their own identity. Choose a separate Team for a student workshop so that experiments cannot change your teaching assistants.

## 1. Invite colleagues {#create}

1. Ask the administrator to enable Teams in the organization settings. Open **Teams → Create a Team**, enter a name and confirm. You are the owner.
2. Under **Invite colleagues**, choose **Generate code**. Copy it now. It appears once. Send it privately to the colleagues you want to invite.
3. The other Creator opens **Teams → Join a Team**, enters the code and chooses **Open Team**. A colleague can belong to another organization. Check the Team name and role in the banner before creating anything. **My work** returns you to your own resources.

{{< capture src="/en/guides/0.9/img/team-owner.png" alt="The owner of Calculus can open the Team, invite colleagues and see members." caption="A Team invitation grants access to shared work. A Creator code is for joining an organization from the LMS." >}}

## 2. Agree on who changes what {#roles}

- **Members** can create, edit and test assistants, save tests, upload material, and create, edit and delete knowledge bases and rubrics. They can delete assistant drafts. **Edits to a published assistant take effect immediately.** Check prompt changes in a new conversation.
- **Only the owner** publishes, shares outside the Team under the organization’s rules and manages access. Unpublish an assistant before deleting it. Revoke a code to prevent new joins. Remove a member separately to end that person’s access. The work stays in the Team.

## 3. Try a class workshop {#workshop}

As the owner, create a separate Team such as `RAG Lab`. Open a new [course activity](/en/guides/0.9/lti/) as an instructor, choose **Team RAG workshop**, select that Team and save. Choose **Create class code** and give it to the students in that activity.

{{< capture src="/en/guides/0.9/img/workshop-setup.png" alt="The teacher selects RAG Lab in a Team RAG workshop." caption="Workshop members can change or delete shared work. Use a practice Team." >}}

**Students** open that exact course link, enter the class code and join in a new tab. They need no personal Creator account. A code for another activity fails even if both use the same Team. To return, use the original course link. The owner can see members’ names and actions.

{{< capture src="/en/guides/0.9/img/workshop-entry.png" alt="A student is asked for the class code on entering the workshop." caption="This workshop has no deadline, submissions or grades." >}}

**Exercise.** Put the same short handbook into [two knowledge bases](/en/guides/0.9/knowledge/) with different chunk sizes. Ask the same question in each. Which passage contains the full rule and its exception?
