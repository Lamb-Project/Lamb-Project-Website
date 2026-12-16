---
title: "Set up your first organization"
description: "Sign in as the site administrator, appoint the person who will run the school, connect a model and test a course with two different accounts."
translationKey: v09-first-administration
weight: 240
---

**LAMB 0.9 preview · system and organization administrators.** Start here after installation. The example uses Campus Nord and a test course. If you run [0.8, use its instructions](/en/guides/0.8/first-administration/).

## 1. Sign in once as the site administrator {#sign-in}

Open the public address of your LAMB installation. Sign in to Creator with the email and password set at first startup in `LAMB_ADMIN_EMAIL` and `LAMB_ADMIN_PASSWORD`. Look for **Admin**. If it is missing, check which account you used before creating any users.

The system organization already exists. An organization groups people who share model settings and administrative responsibility. For a small pilot with a single policy you can use the system organization with ordinary teacher accounts. Give Campus Nord its own organization if it needs its own administrator, access rules or provider budget. Several courses can use the same organization.

## 2. Give the school an administrator {#school}

1. In **Admin → Users → Create User**, create an ordinary Creator in the system organization for the person who will manage the school. In this example that is Marta. Skip this step if she already has such an account.
2. Open **Admin → Organizations → Create Organization**. Enter the name Campus Nord and a unique slug, e.g. `science-en`. Use lowercase letters, digits and hyphens.
3. Select Marta. Saving **moves** her account from the system organization to Campus Nord and makes her its administrator. Site administrators must stay in the system organization. If you leave this field empty, promote a member later from the school's member list.
4. Leave signup off for the first test. Copy the system configuration only if the school is authorized to use those providers **and their credentials**. This is a one-time copy. Save and sign back in as Marta.

{{< capture src="/en/guides/0.9/img/first-school.png" alt="Campus Nord form with Marta selected, signup off and the copy option on." caption="Use a separate account to manage the school." details="#screenshots" >}}

## 3. Check one model {#model}

Open **Org Admin → Settings → API**. Check the allowed provider, its server address and credentials. If the school has no authorized connection, configure one with the site administrator. Check the connection and enable at least one model with **Manage Models**. If the list is empty, check that LAMB can reach the provider and read its model list.

Under **Global Default Model**, choose the provider, then one of its enabled models. Choose **Commit Changes**, reopen the page and check the selection. This is the organization's default when no specific model is requested.

{{< capture src="/en/guides/0.9/img/first-model.png" alt="The provider and model fields show openai and gpt-4o." caption="These are example values from a local simulator. Use a provider approved for the material you plan to submit." details="#screenshots" >}}

Test the [default and fast choices](/en/guides/0.9/first-assistant/#model). If a specific model is disabled, an assistant can fall back to the organization default. Check that the fallback may process the same material, including submitted PDFs. Review the [LEGATUS and translation models](/en/guides/0.9/legatus/#data) separately before enabling Moodle access.

## 4. Connect the activity tool {#activity}

For **LTI 1.1**, go back to the site administrator account. In **Admin → LTI Settings**, set and save the consumer key and shared secret. Give the LMS administrator the launch URL, key and original secret through a secure channel. Enter matching values in the LMS external tool. The mask on screen cannot be used as the secret.

{{< capture src="/en/guides/0.9/img/first-activity-tool.png" alt="Activity launch URL, example consumer key and masked secret." caption="Your URL must use your site's public HTTPS address and end in /lamb/v1/lti/launch. The address and key pictured belong to a local test." details="#screenshots" >}}

See [the Moodle fields](/en/guides/0.9/moodle/). Keep the course tool separate from the organization's Creator link and from any link for a single published assistant.

For **LTI 1.3**, use [the LMS registration procedure](/en/releases/0.9/#lti-13). The key and secret above apply only to 1.1.

## 5. Let a teacher in {#teachers}

- **Password.** Create the teacher's account in Campus Nord or enable signup for that organization and give the teacher its signup key privately. Use 8 to 64 characters using unaccented Latin letters, digits, hyphens or underscores. Start and end with a letter or digit.
- **From a course.** Give the teacher a [creator code](/en/guides/0.9/creator-codes/) for Campus Nord. The teacher enters it when the course activity asks for it. It is separate from the signup key.
- **Dedicated Creator link.** In the organization's settings, configure LTI Creator with its own key and secret. Register a separate external tool for teaching staff with the school's Creator launch details (`/lamb/v1/lti_creator/launch`). Keep this link out of student activities.

## 6. Before the first class {#check}

1. As an ordinary teacher, confirm the organization, [create one assistant](/en/guides/0.9/first-assistant/), test a harmless question and publish it.
2. In a test course, add the external activity tool. Open it as the teacher, configure a chat with that assistant and save it.
3. Open it from the LMS with a separate student account. Check the activity name, read any notice and send a question. Confirm the reply and the absence of teacher controls. If Creator opens instead, check [which tool you registered](/en/guides/0.9/lti/).

## About the screenshots {#screenshots}

Captured on 16 December 2026 using the LAMB 0.9 preview with native chat ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). All accounts and credentials are fictional. Earlier builds may show different controls.
