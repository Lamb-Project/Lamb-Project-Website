---
title: "Set up your first organization"
description: "Sign in as the site administrator, assign the school to an administrator and agree how the campus will open LAMB from a course."
translationKey: v09-first-administration
weight: 170
needs: "A [running site](/en/guides/0.9/installation/) and the administrator credentials set at first startup."
result: "The school has a named administrator and the campus team knows which course tool to register."
---

Your first task as **site administrator** is to decide who will manage each school. This example creates Campus Nord and assigns it to Marta. If the organization is already assigned, send its administrator [the organization guide](/en/guides/0.9/org-settings/).

## 1. Sign in once as the site administrator {#sign-in}

Open the public address of your LAMB installation. Sign in to Creator with the email and password set at first startup in `LAMB_ADMIN_EMAIL` and `LAMB_ADMIN_PASSWORD`. Look for **Admin**. If it is missing, check which account you used before creating any users.

The system organization already exists. An organization groups people who share model settings and administrative responsibility. For a small pilot with a single policy you can use the system organization with ordinary teacher accounts. Give Campus Nord its own organization if it needs its own administrator, access rules or provider budget. Several courses can use the same organization.

## 2. Give the school an administrator {#school}

1. In **Admin → Users → Create User**, create an ordinary Creator in the system organization for the person who will manage the school. In this example that is Marta. Skip this step if she already has such an account.
2. Open **Admin → Organizations → Create Organization**. Enter the name Campus Nord and a unique slug, e.g. `science-en`. Use lowercase letters, digits and hyphens.
3. Select Marta. Saving **moves** her account from the system organization to Campus Nord and makes her its administrator. Site administrators must stay in the system organization. If you leave this field empty, promote a member later from the school's member list.
4. Leave signup off for the first test. Copy the system configuration only if the school is authorized to use those providers **and their credentials**. This is a one-time copy. Save the organization.

{{< capture src="/en/guides/0.9/img/first-school.png" alt="Campus Nord form with Marta selected, signup off and the copy option on." caption="Use a separate account to manage the school." details="#screenshots" >}}

## 3. Hand over model configuration {#model}

Give Marta the Creator address, the name of the organization and the approved provider details through a secure channel. Ask her to [choose and verify the default model](/en/guides/0.9/org-settings/#models) in her own account. Record who is responsible for usage and which data may be sent.

## 4. Connect the activity tool {#activity}

**LTI** is the standard the campus uses to open LAMB from a course and pass the course role. Agree on the version with the campus administrator. Use the instructions for that version only.

For **LTI 1.1**, go back to the site administrator account. In **Admin → LTI Settings**, set and save the consumer key and shared secret. Give the LMS administrator the launch URL, key and original secret through a secure channel. Enter matching values in the LMS external tool. The mask on screen cannot be used as the secret.

{{< capture src="/en/guides/0.9/img/first-activity-tool.png" alt="Activity launch URL, example consumer key and masked secret." caption="Your URL must use your site's public HTTPS address and end in /lamb/v1/lti/launch. The address and key pictured belong to a local test." details="#screenshots" >}}

See [the Moodle fields](/en/guides/0.9/moodle/). Keep the course tool separate from the organization's Creator link and from any link for a single published assistant.

For **LTI 1.3**, use [the LMS registration procedure](/en/releases/0.9/#lti-13). The key and secret above apply only to 1.1.

## 5. Let a teacher in {#teachers}

Agree with the school administrator which of these routes to offer. They manage staff access within their organization. The campus team registers external tools.

- **Password.** Create the teacher's account in Campus Nord or enable signup for that organization and give the teacher its signup key privately. Use 8 to 64 characters using unaccented Latin letters, digits, hyphens or underscores. Start and end with a letter or digit.
- **From a course.** Give the teacher a [creator code](/en/guides/0.9/creator-codes/) for Campus Nord. The teacher enters it when the course activity asks for it. It is separate from the signup key.
- **Dedicated Creator link.** In the organization's settings, configure LTI Creator with its own key and secret. Register a separate external tool for teaching staff with the school's Creator launch details (`/lamb/v1/lti_creator/launch`). Keep this link out of student activities.

## 6. Before the first class {#check}

Confirm that the external tool is available in a practice course and that it opens LAMB. Arrange an [access check with the organization administrator](/en/guides/0.9/organization-check/#verify) using separate teacher and student accounts. If both get the same controls, verify the roles sent by the campus and the [registered address](/en/guides/0.9/lti/#routes).

## About the screenshots {#screenshots}

Captured on 16 December 2026 using the LAMB 0.9 preview with native chat ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). All accounts and credentials are fictional. Earlier builds may show different controls.
