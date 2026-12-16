---
title: "Investigate failures, usage and upgrades"
description: "Trace a failed answer, interpret a course allowance and rehearse a change of version."
translationKey: v09-operations
weight: 200
needs: "A running service, the affected organization and the local time of a failed or successful test request."
result: "You can trace the request to a service and repeat it after a change without exposing course data in the report."
---

## Find the failed service {#log}

In the organization dashboard, expand **Service log**. Match the teacher’s local time to the entry, accounting for time zones. The log groups similar failures within an hour and counts occurrences over 30 days. Refresh reads this history. To check recovery, repeat a harmless test.

{{< capture src="/en/guides/0.9/img/service-log.png" alt="Service log showing two model failures grouped in one entry." caption="Read the occurrence count as well as the number of rows." >}}

- **Retrieval**. Query the collection directly. If it returns the passage, check the assistant’s selected base and retrieval processor.
- **Model**. Check availability, credentials and rate limits. Site administrators can compare organizations in **Admin**. [Service log reference](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/organization-service-log.md).

## Read the LLM access report {#usage}

Under **Settings → LLM access**, choose **Refresh usage**. Compare committed allowances with tokens used. Expand the course and activity, then download the CSV by model. Pending tokens can lack detail. A missing cost is unknown, even when the total token count is available. Estimates use current rates and omit discounts and other provider charges.

## Check an upgrade on a copy {#upgrade}

[Restore a snapshot in isolation](/en/guides/0.9/installation/#upgrade). Disable delivery to live services. Compare one teacher, one learner, an older activity, a transcript, an attachment and an assessment on both sides. Resolve missing records or permissions and prove you can restore the old version before scheduling the change.
