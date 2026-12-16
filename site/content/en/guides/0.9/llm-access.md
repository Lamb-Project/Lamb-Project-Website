---
title: "Give students model access in their own tools"
description: "Set a class budget, issue individual gateway keys and distinguish blocking a student from retiring a key."
translationKey: v09-llm-access
weight: 130
---

For a programming lab where students use their own editor, choose **LLM access**. Each learner gets a personal key to the institution’s gateway. This activity requires the optional gateway and a teacher allowance. You can set it up without publishing an assistant.

## Teacher · Limit the first session {#teacher}

1. Ask which models, tools and data are allowed. Add the [course tool](/en/guides/0.9/lti/) and keep the link hidden during setup. Choose the organization and LLM access activity.
2. Name the activity. Set limits and review the models, hours and time zone. A new activity can initially allow all the organization’s models all day. Wait for pending updates and test with a learner before opening the link.

**Example.** A class of 25 students with 8,000 tokens each needs a shared pool of 200,000 tokens to cover every student’s total. A 2,000-token interval limit controls bursts. A new interval does not refill an exhausted class pool or personal total.

## Student · Connect an approved tool {#learner}

Read the notice, acknowledge it and request your key. Save it immediately in the tool’s secret storage. Copy the gateway address and exact model name from the activity. Verify the destination before pasting the key. Test with a short question in an empty workspace. Check which files the tool includes automatically.

## Teacher · Check usage and access {#support}

Check the timetable and remaining balances first. **Revoke** retires a key. An eligible student can request another and past usage still counts. **Block** suspends use and prevents replacement until unblocked. Check pending updates again. Never ask a learner to send you a key.

[Client setup](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/llm-access/student.md) · [Instructor controls](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/llm-access/instructor.md) · [Administrator setup](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/token-dealer.md)
