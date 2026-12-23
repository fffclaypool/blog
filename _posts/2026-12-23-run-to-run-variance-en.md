---
layout: post
title: "What to Do When Labels Change Between Runs in LLM Classification"
description: "When an LLM classifies, the label for the same input can change from one run to the next. Using the routing of support inquiries as the example, this article goes through how to measure how often labels change, how to check the effect on downstream handling, how to separate the causes, how to fix each cause, and how to send what remains to a person."
date: 2026-12-23 01:00:00
lang: en
ref: run-to-run-variance
permalink: /en/run-to-run-variance/
translation: /ja/run-to-run-variance/
translation_label: "日本語"
---

An LLM is asked to classify the inquiry "If I cancel, will I get this month's fee back?" The first run returns "Cancellation". The second run returns "Billing". Neither the prompt nor the model has changed.

An LLM's output changes from run to run even for the same input. Classification labels can change between runs too. When this happens, I do not recommend starting with methods that make the results agree, such as lowering the temperature or taking a majority vote. If the cause lies in the label definitions or in the input itself, making the results agree does not fix it, and it hides the cause. First measure how often the labels change, then read the cases that change and separate the causes.

The example is a classifier that routes inquiries arriving at the support desk of a SaaS product into How-to, Account, Cancellation, or Billing. How-to and Account go to the support team, Cancellation goes to the contracts team, and Billing goes to the accounting team. The numbers are hypothetical and are there for illustration.

## What goes wrong when labels change

| Problem | Example |
| --- | --- |
| Downstream handling changes | The same inquiry reaches the contracts team in one run and the accounting team in another |
| Aggregate figures change | The count of Cancellation inquiries this month differs each time the data is reclassified |
| Evaluation numbers change | Accuracy differs between runs with nothing changed. It cannot be told apart from the effect of a prompt fix |

Labels change because an LLM selects its output tokens probabilistically. Setting the temperature to 0 makes labels change less often, but it does not guarantee that they stop changing. Depending on the provider's computing environment, the output can differ for the same input. When the provider updates the model, labels change under the same settings. Do not assume a setting has removed the variation. Measure it.

The figure shows the procedure.

<figure>
  <img src="{{ '/assets/img/label-variance-flow-en.svg' | relative_url }}" alt="The procedure when labels change between runs. Classify the same inquiries several times and measure how often the labels change. Count by the pair of labels that swap and check whether downstream handling changes. Read the cases that change and separate the causes. Fix each cause through the definitions, the label set, the prompt, and the settings. Send what remains to a person as inquiries with split votes. After fixing, go back to the start and measure again">
  <figcaption>Measure, check the downstream effect, separate the causes, fix, and send the rest to a person. The right-hand side shows the numbers in this article's example.</figcaption>
</figure>

The sections below follow the numbers in the figure.

## 1. Measure how often labels change

### Classify the same inquiries several times

Sample 400 inquiries from production and classify each one five times with nothing changed. Keep the temperature, the prompt, and the model version the same as in production.

| Result of five runs | Count | Share |
| --- | --- | --- |
| Same label in all five runs | 320 | 80% |
| Label changes | 80 | 20% |

The share of inquiries whose label changes can be measured without correct labels. All it takes is classifying the same input repeatedly and comparing the outputs with each other. Inquiries sampled from the production logs can be used as they are.

Five runs have a limit. Of the inquiries that get a different label only once in 20 runs, nearly 80% look consistent over five runs. What this step finds is the inquiries whose label changes often.

### Compare with the correct labels

With correct labels, it also becomes clear whether the consistent labels are right. Suppose people assign correct labels to the 400 inquiries, and the comparison gives the following result.

| Result of five runs | Count |
| --- | --- |
| Same label in all five runs, correct | 280 |
| Same label in all five runs, incorrect | 40 |
| Label changes. The correct label appears in some runs | 72 |
| Label changes. Incorrect in every run | 8 |

Being consistent and being correct are different things. Forty inquiries get the same wrong label every time. These 40 need to be fixed in a different place from the 80 whose label changes. Either the definition has not reached the model, or the correct label itself is wrong. This article deals with the 80 whose label changes.

Looking only at accuracy makes it hard to notice that labels are changing. Accuracy over the five runs was between 79.5% and 81.75%, with a mean of 80.6%. The range is only 2.25 points. Behind it, the labels of 80 of the 400 inquiries change from run to run.

### Break it down by correct label

The share of inquiries whose label changes is not necessarily the same for every label. Count it for each correct label. These 400 inquiries were sampled in proportion to production, so there are only 20 Billing inquiries.

| Correct label | Count | Same in all five, correct | Same in all five, incorrect | Label changes |
| --- | --- | --- | --- | --- |
| How-to | 200 | 156 | 16 | 28 (14%) |
| Account | 140 | 96 | 16 | 28 (20%) |
| Cancellation | 40 | 20 | 6 | 14 (35%) |
| Billing | 20 | 8 | 2 | 10 (50%) |
| Total | 400 | 280 | 40 | 80 (20%) |

The label changes for 14% of How-to inquiries and for 50% of Billing inquiries. For one in two Billing inquiries, the label changes from run to run. The overall 20% alone does not show this imbalance.

For labels with few inquiries, report counts instead of shares. There are only 20 Billing inquiries, so a change in one inquiry moves the share by 5 points. Writing "the label changed for 10 of 20 inquiries" is less likely to be misread than writing "50%".

## 2. Check the downstream effect

Even when a label changes, little harm is done if the handling that follows is the same. Count the 80 inquiries whose label changes by the pair of labels that swap, and check whether the owning team changes.

| Pair of labels that swap | Count | Owning team |
| --- | --- | --- |
| How-to and Account | 38 | Does not change. The support team takes both |
| Cancellation and Billing | 20 | Changes |
| Account and Billing | 12 | Changes |
| Other | 10 | Changes |
| Total | 80 | |

The owning team changes for 42 inquiries, 10.5% of the total. The 38 inquiries that swap between How-to and Account reach the same team under either label. Decide the scope that needs action by the share whose handling changes, not by the share whose label changes. In this example, the 42 come first.

If the labels are also used for aggregate figures, check how much those figures change from run to run. If the counts of How-to and Account inquiries are reported every month, see how much the 38 swaps change those counts.

## 3. Read and separate the causes

Read the 42 inquiries for which the owning team changes. Alongside this, have two people label the same 42 independently and check whether people also disagree. The causes separated as follows.

| Cause | Count | How to recognize it | Action |
| --- | --- | --- | --- |
| The boundary between labels is unclear | 18 | People also disagree. The opening inquiry about a refund on cancellation is one | Fix the label definitions |
| The input contains more than one request | 10 | One inquiry asks about both the cancellation procedure and reissuing an invoice | Allow multiple labels |
| The input lacks information | 6 | It says only "I want to change it" and does not say what | Make "cannot determine" available |
| The prompt gives nothing to decide on | 6 | People do not hesitate, but the rule needed is in neither the definitions nor the examples | Add boundary cases to the examples |
| The label changes even for clear inquiries | 2 | People do not hesitate, and the definitions and examples cover it | Fix the output settings |

For 34 of the 42, the cause lies in the label definitions or in the input itself. The prompt and the settings can fix the remaining 8.

Lowering the temperature or taking a majority vote does not fix the 34. The label settles on one value, but there is no basis for which value it settles on. These are inquiries for which neither label can be called wrong.

## 4. Fix each cause

### Fix the label definitions

For the 18 inquiries on which people also disagree, the cause is in the definitions. Fix the definitions, not the model settings.

- Write the boundary rules. Decide which label a case goes under, as in "a refund on cancellation goes under Billing".
- Decide the order of priority when more than one label applies.
- Consider merging labels when the distinction does not change downstream handling.

After fixing the definitions, measure the agreement between people again. With definitions under which human agreement does not improve, the model's labels do not become stable either. Changing the definitions also means assigning the correct labels again. How to write definitions and how to measure agreement is covered in [the article on label design](/blog/en/label-design/).

### Provide multiple labels and "cannot determine"

For an inquiry that contains more than one request, no single label is wrong. Forcing one label means a different one is chosen from run to run. Allow multiple labels, and route the inquiry to both teams downstream.

The same goes for inquiries that lack information. If one label must be chosen when none can be decided, the result changes. Provide a "cannot determine" label, and ask the customer for more detail when that label is assigned.

### Fix the prompt and the output settings

For the 8 inquiries with no problem in the definitions or the input, fix the prompt and the settings.

- Add boundary cases to the examples.
- Send the same prompt text every time. If the order of the labels or the examples changes between runs, the output changes too.
- Constrain the output to a choice from the list of labels.
- Lower the temperature. Classification does not need variety in wording, so a low value does no harm.

Lower the temperature after dealing with the definitions and the input. If it is lowered first, the labels become consistent even for inquiries whose cause is in the definitions or the input, and the clues for finding the cause disappear.

Setting the temperature to 0 does not remove the inquiries that sit on a boundary. The same text gets the same label, but if a customer writes it in slightly different words, it gets a different label. The same is true of fixing the seed or storing and reusing results. To see how many boundary inquiries remain, classify inputs with the wording changed.

## 5. Send the rest to a person

After the fixes, classify each inquiry five times again. The number of inquiries for which the owning team changes fell from 42 to 12. It does not reach zero. Inquiries on a boundary remain.

For the remaining 12, use the votes from the five runs. How the votes are used changes the number routed automatically and how often that routing is right. The correct labels have been assigned again under the revised definitions.

| Condition for automatic routing | Routed automatically | Of those, correct team | Routed by a person |
| --- | --- | --- | --- |
| Same team in all five runs | 388 | 380 (97.9%) | 12 |
| Same team in four or more runs | 395 | 384 (97.2%) | 5 |
| Decide by majority vote, all automatic | 400 | 386 (96.5%) | 0 |

Deciding everything by majority vote removes the human effort. But of the 12 inquiries with split votes, the team chosen by majority vote was right for 6. For split inquiries, the majority vote is right only half the time. An inquiry split three to two can give the opposite result the next time it is classified.

Use the split in the votes to select the inquiries to send to a person, not to decide the label. Route the 388 inquiries that got the same team in all five runs automatically, and have a person route the 12 that split. A person sees 3% of the total.

Classifying several times costs as many times more. The following keep the cost down.

- Classify again only when a label with a high cost of error comes out. In this example, that is Cancellation or Billing.
- Some models return the probability of the output label through the API. Where available, that probability can stand in for the votes with a single classification.

Decide the number of runs, and the number of matching votes required for automatic routing, from the cost of misrouting and the effort of routing by a person.

## Keep measuring after the fixes

Measure the share of inquiries whose label changes again at the following times.

- When the model version changes
- When the prompt or the label definitions change
- Periodically, even when nothing has changed. The provider may update the model

The metrics to track, with their values in this example, are as follows.

| Metric | Before the fixes | After the fixes |
| --- | --- | --- |
| Share with the same label in all five runs | 80% (320) | 87.5% (350) |
| Share for which the owning team changes | 10.5% (42) | 3% (12) |
| Billing inquiries whose label changes | 10 of 20 | 3 of 20 |

The share with the same label in all five runs rose only to 87.5%. That is because nothing was done about the 38 inquiries that swap between How-to and Account.

Classifying five times costs five times as much. There is no need to measure this in every evaluation. Measure it at the times listed above.

When judging the effect of a fix by a difference in accuracy, compare it with the range seen when rerunning with nothing changed. In this example, accuracy over the five runs had a range of 2.25 points. A difference smaller than that cannot be called the effect of the fix. Miller (2024) lays out how to put error bars on evaluation numbers.

## What can be reported after the fixes

> We classified 400 production inquiries five times each, and the label changed for 80 of them. The owning team changed for 42 of those, 10.5% of the total. Reading the 42 showed that for 34 the cause was in the label definitions or in the input itself. After adding boundary rules to the definitions and making multiple labels and "cannot determine" available, the number of inquiries for which the owning team changes fell to 12. These 12 are routed by a person, as inquiries whose votes split across five classifications.

## References

- Miller, E. (2024). Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations. *arXiv:2411.00640*.
