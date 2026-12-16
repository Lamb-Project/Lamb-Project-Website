---
title: "Choose the right LMS link"
description: "Register a course activity, a staff link to Creator or one published assistant with LTI 1.1 or 1.3."
translationKey: v09-lti
weight: 110
---

For a new class, start with the **course activity**. A teacher configures it once. Each student uses the same link with their own LMS identity. Use the other links only when you want the destination they open.

## Which page should open? {#routes}

| Destination | LTI 1.1 launch path | LTI 1.3 custom parameters |
|---|---|---|
| [Course activity](/en/guides/0.9/publishing/) | `/lamb/v1/lti/launch` | Omit `lamb_tool` |
| Creator | `/lamb/v1/lti_creator/launch` | `lamb_tool=creator` + `organization=<slug>` |
| One published assistant | `/lamb/v1/lti_users/lti` | `lamb_tool=assistant` + `assistant=<publication-key>` |

For **1.1**, use the matching key and secret for the selected row. The three pairs come from the global activity settings, the organization’s Creator setup and the individual publication respectively. Restrict the Creator link to teaching staff. A direct publication can open without the new course chat notice. Explain access to students before using that route.

For **1.3**, all three use the common login and launch URLs below. Enter each custom parameter separately in the LMS. Substitute the organization slug or publication key. Keep shared secrets and account credentials out of these fields.

## Register LTI 1.3 manually {#register}

1. In the system administrator’s LTI settings, copy the public HTTPS addresses for login (`/lamb/v1/lti/login`), launch and redirect (`/lamb/v1/lti/launch`) and public keys (`/lamb/v1/lti/jwks`).
2. Create the external tool in the LMS. Enter those addresses. For grade return, enable the grade service and provide a grade column for the activity.
3. In LAMB register the platform’s issuer, client and deployment IDs, authorization, token and keyset URLs. Select the permitted organizations and grade destinations. Test with two accounts in [Moodle](/en/guides/0.9/moodle/) or your LMS.

[Registration screens](/en/releases/0.9/#lti-13) · [Technical reference](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/architecture/lti_landscape.md)
