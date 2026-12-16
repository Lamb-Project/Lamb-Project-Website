---
title: "Design and check an evaluator"
description: "Try three invented submissions before a model proposes a mark for a student."
translationKey: v09-evaluator
weight: 360
needs: "A [saved rubric](/en/guides/0.9/rubrics/) and examples you already graded by hand."
result: "You can compare the assistant’s proposal with your marks and decide whether it is ready for supervised use."
---

## Decide what counts {#policy}

Take the [tokenizer rubric](/en/guides/0.9/rubrics/#create) and give LEGATUS the exact task students will see. Ask for a draft first.

> Help me design an evaluator. The task is “Run the tokenizer. Include the command, output and one explanation of the count.” Use my Tokenizer_Lab rubric. Show me proposed feedback for a partial answer before saving anything.

Agree on partial credit, rounding and exceptions. For an answer containing only the output, useful feedback asks for the missing command and an explanation. Check the [saved rubric selection](/en/guides/0.9/rubrics/#select) after approval. Keep the rubric in one place so edits cannot leave an older copy in the prompt.

## Compare three results {#calibrate}

[Save three tests](/en/guides/0.9/testing/#save) with your expected judgements. These marks follow the example’s [60/40 calculation](/en/guides/0.9/rubrics/#score).

- **10/10**. The command, output and correct explanation are present.
- **3/10**. The only text is `Output: 2`. The feedback should identify both omissions.
- **0/10**. “I ran it” gives no command, output or explanation.

## Before a graded activity {#review}

Compare each criterion and the wording, even if the total matches. If a level is ambiguous, revise its description and rerun all three cases. In [Supervised Assessment](/en/guides/0.9/supervised-assessment/#setup) send the task once, check a practice PDF and review the proposal yourself before releasing a mark.
