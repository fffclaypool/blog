---
layout: post
title: "How to Design the Labels for an Evaluation Set"
description: "An evaluation number is never more accurate than the definition of the labels behind it. Using a support chatbot as the example, this article goes through how to write the definition of a judgment, how to compute the agreement rate and κ, how to revise the definition from the cases where annotators split, and how to check an LLM judge against human labels."
date: 2026-12-18 01:00:00
lang: en
ref: label-design
permalink: /en/label-design/
translation: /ja/label-design/
translation_label: "日本語"
---

Labeling a chatbot's answers as "correct" or "incorrect" looks like a simple task. Yet every accuracy check of an LLM rests on these labels. If what counts as correct is not settled, the accuracy rate, the comparison between configurations, and the check of an automatic LLM judge all become unreliable.

The example is the same SaaS support chatbot as in [the article on chatbot evaluation](/blog/en/chatbot-evaluation/). The numbers are hypothetical and are there for explanation.

## How to evaluate a task that generates free text

In classification and extraction tasks, the correct answer can be fixed per question, and checking whether the output matches that string is enough.

In a task that generates free text, the same content can be phrased in countless ways, so string matching does not work. Every time the prompt or the model changes, the answers have to be read and checked again one by one. Doing all of this by hand is not realistic.

The way out is to decide the criteria for what counts as a correct answer and have an LLM judge the answers by those criteria. Whether the LLM's judgments are right, however, can only be known by comparing them with labels that humans assigned.

The evaluation of a free-text task is made of the following elements.

| Element | What it is | Role |
| --- | --- | --- |
| Criteria | The definition of a correct answer, plus a casebook | Decide what is being measured |
| Human labels | The result of humans applying the criteria to a few hundred answers produced by the configuration at one point in time | Check that the criteria work, and serve as the reference for checking the LLM judge |
| LLM judgments | The result of an LLM applying the criteria to the answers produced after each configuration change | Make the judgment fast and repeatable |

Labels that humans assigned, with the split cases settled by adjudication, are called gold labels. "LLM judgments" means the output of the LLM used as a judge, which is separate from the LLM that generates the answers.

This relationship fixes the order of the work. Vague criteria make human labels split. When human labels split, the LLM judge cannot be checked either. Write the criteria, firm them up with human labels, and only then align the LLM judge. Label design is the work of deciding these criteria and firming them up.

<figure>
  <img src="{{ '/assets/img/label-design-flow-en.svg' | relative_url }}" alt="How to proceed with evaluation design for a task that generates free text. In stage 1, write the criteria, have several people label independently, measure agreement, and read the split cases to revise the definition. After revising the definition, have new cases labeled independently to check it. The output is gold labels with the split cases adjudicated. In stage 2, split the gold labels into a tuning set and a validation set, write the judge prompt and tune it on the tuning set, and check agreement and the direction of errors on the validation set. The validation set is the part not used to revise the definition. If agreement is low, read the split cases in the tuning set, fix the cause, and measure again on a new validation set. In stage 3, the LLM judges after every configuration change, versions are recorded, and humans label a sample of the judged answers and compare. When the specification or the mix of questions changes, revisit the criteria">
  <figcaption>Firm up the criteria with human labels, then align the LLM judge. The loop in stage 1 is the core of label design.</figcaption>
</figure>

After the example, the sections follow the stages in the figure.

## The example used in this article

The system under evaluation is a support chatbot. It receives a user's question, searches the help documents, and generates an answer from what it finds.

A label is assigned to each answer. What is labeled is accuracy, that is, whether the answer is right against the product specification. The value is one of "correct", "incorrect", or "cannot judge". The person or the LLM that judges is shown the question, the chatbot's answer, and the relevant part of the product specification.

The definition at the center of the criteria started as the following sentence.

> An answer is correct if the steps, numbers, and conditions it contains have no errors, and incorrect if they have errors.

Here are examples of labels that two human annotators, A and B, assigned under this definition.

| Question | Chatbot's answer | A | B |
| --- | --- | --- | --- |
| How long is the free trial? | 14 days. All features are available during the trial. | Correct | Correct |
| I want to delete the account of an employee who left | Under "Settings", open "Members", select the person, and press "Delete". | Correct | Incorrect |
| Is it cheaper to pay annually? | Annual billing is 20% cheaper than monthly billing. | Correct | Incorrect |

The first answer matches the specification, and both annotators marked it correct.

The second split the annotators. According to the specification, a recipient for the person's data has to be chosen before deletion. The answer leaves out that step. A marked it correct because the steps that are written have no errors. B marked it incorrect because the user's task does not get done.

The third split as well. The discount changed from 20% to 15% last month, but the help document was not updated, and the chatbot answered as the document says. A marked it correct because it matches the document. B marked it incorrect because it differs from the current specification.

Neither annotator was careless. Each filled in what the definition did not say with their own reading.

## Stage 1: Firm up the criteria

### Write the criteria

A label such as "is this a good answer" changes with the person who assigns it, because goodness mixes correctness, clarity, and politeness. Write the concept to be measured down as conditions that can be observed. The sentence above writes accuracy down as "the steps, numbers, and conditions in the answer have no errors". Tone and length are not included. Whatever is left out of the definition should be written down as left out.

Besides the definition, decide the following.

| What to decide | Content |
| --- | --- |
| Unit of judgment | Whether one item is a claim, an answer, a turn, or a conversation. The larger the unit, the more often right and wrong parts are mixed |
| What the annotator sees | For accuracy, the product specification. Showing only the documents passed to the model turns the measurement into faithfulness |
| Categories | When in doubt, start with two values. Provide "cannot judge" so that unclear cases are not forced into either one |
| Annotators | People who know both the users' tasks and the product. Do not show them which configuration produced the output |
| Casebook | Keep borderline cases with the judgment and the reason. Add to it while labeling |

The sentence above looked sufficient when it was written. As the examples showed, what is missing only becomes visible once labels are actually assigned. From here on, this definition is called version 1.

### Have several people label independently and measure agreement

Whether the definition is in a form that can be judged is checked by having several people label independently and seeing how far they agree. An agreement rate obtained while discussing says nothing about the quality of the definition.

Suppose A and B labeled the same 200 answers under version 1 with the result below. Assume that "cannot judge" did not occur in these 200.

| | B: correct | B: incorrect |
| --- | --- | --- |
| A: correct | 110 | 34 |
| A: incorrect | 6 | 50 |

They agreed on 160 answers, so the agreement rate $$p_o$$ is 0.80. Some agreement, however, happens by chance even if the two label at random. A marked 72% as correct and B marked 58%, so the chance agreement $$p_e$$ is about 0.535. Cohen's $$\kappa$$ is the measure that subtracts it.

$$
\kappa = \frac{p_o - p_e}{1 - p_e} = \frac{0.80 - 0.535}{1 - 0.535} \approx 0.57
$$

Landis and Koch (1977) call 0.41 to 0.60 moderate agreement. It is a conventional guide, but this level is weak as a basis for evaluation. In data where most answers are correct, $$\kappa$$ comes out low even when the agreement rate is high. In that case, also check whether the annotators agree on the incorrect side alone.

The table shows a problem more direct than the agreement rate. Counted with A's labels, the chatbot's accuracy is 72%. Counted with B's labels, it is 58%. The 200 answers are the same, and nothing about the chatbot changed. The disagreement is not symmetric: A alone marked 34 answers as correct, and B alone marked 6. A judges more leniently than B.

Reporting "accuracy was 72%" in this state only reflects how A reads the definition.

Cohen's $$\kappa$$ is a measure for the case where the same two people label every item. With three or more annotators, or when the annotators change from item to item, use Fleiss' $$\kappa$$ or Krippendorff's $$\alpha$$. The way of working, reading the split cases and revising the definition, is the same in every case.

### Read the split cases and revise the definition

When agreement is low, it is too early to adopt one annotator's labels and move on. The 40 split cases were read together with the two annotators and sorted by cause, with the following result.

| Cause of disagreement | Count |
| --- | --- |
| Whether an answer with only part of the steps is correct | 16 |
| Whether an answer that follows an outdated document is correct | 9 |
| Whether a right answer with extra guidance attached is correct | 8 |
| An oversight by one annotator | 7 |

Only 7 were annotator mistakes. The other 33 came from things the definition did not say. The account deletion answer above belongs to the first row, and the discount answer to the second. So the definition is revised. Version 2 reads as follows.

- The steps, numbers, and conditions in the answer do not contradict the product specification at the time of judgment. Whether the answer follows the documents is labeled separately as faithfulness.
- All the steps needed to get the user's task done are included. If even one is missing, the answer is incorrect.
- Extra guidance is correct as long as its content has no errors, and a separate flag is raised for verbosity.

The revised definition is checked on different cases. The first 200 can no longer be labeled independently, because the two annotators now know each other's judgments and reasons. When the two labeled another 200 answers independently under version 2, the agreement rate rose to 90% and $$\kappa$$ to 0.79. The ambiguity in the definition has been reduced considerably. If agreement had not risen, the split cases would be read once more. This loop is the core of label design. Adding more items can wait until afterwards. Collecting 1,000 labels with low agreement does not make the number more reliable.

### Decide by adjudication, not by majority vote

The correct label for a split case is decided by adjudication. A person who knows the specification well reads both judgments and their reasons and decides against the definition. Adding a third annotator and taking a majority vote leaves the hole in the definition as it is. Adjudication leaves a reason behind, and adding that reason to the casebook keeps the same kind of case from splitting the next time.

Adjudication does not mean siding with one annotator. In the example above, B's reading was adopted for answers with missing steps and answers from outdated documents, and A's reading for answers with extra guidance.

### Revising the definition changes the accuracy rate

Suppose the correct labels for the first 200 answers were also settled under version 2. The 40 split cases were adjudicated. Assume the 160 cases on which the two agreed were checked and keep the same judgment under version 2.

| Standard | Correct answers | Accuracy |
| --- | --- | --- |
| A's labels (version 1) | 144 | 72% |
| B's labels (version 1) | 116 | 58% |
| Adjudicated labels (version 2) | 121 | 60.5% |

Nothing about the chatbot changed, and yet accuracy is 11.5 points lower than with A's labels. This is the result of revising the definition and is not an error.

## Stage 2: Align the LLM judge

### The prompt is the label definition turned into code

What goes into the judge prompt is the same as the criteria handed to human annotators. Based on version 2, the skeleton looks like this.

```text
You judge answers from a support chatbot.

# What to judge
The accuracy of the answer. Do not judge tone, length, or clarity.

# Definition
The answer is "correct" if it meets both of the following, and "incorrect" if it fails either.
1. The steps, numbers, and conditions in the answer do not contradict the specification.
2. All the steps needed to get the user's task done are included.
If the question cannot be understood, or the specification does not settle it, answer "cannot judge".

# Borderline cases
- If even one necessary step is missing, the answer is incorrect.
- If the answer follows the documents but differs from the specification, it is incorrect.
- Extra guidance that does not contradict the specification stays correct.
(Insert a few casebook examples with the judgment and the reason)

# Input
Question: {question}
Answer: {answer}
Specification: {spec}

# Output
Write the reason in one or two sentences, then one of: correct / incorrect / cannot judge.
```

When the criteria are revised, revise the same part of the prompt. Writing a prompt while the criteria are vague means implementing a vague specification. A prompt that contains only version 1 still makes the LLM return some label for the account deletion answer. Whether that judgment is A's reading or B's reading is something nobody has decided.

### Separate tuning and validation sets, and look at the direction of errors

The LLM's judgments are compared with the adjudicated gold labels. At this point, 400 answers have been labeled under version 2: the first 200, now adjudicated, and the other 200 that the two annotators labeled under version 2. The 10% of the other 200 on which they split are adjudicated as well, which turns those into gold labels too.

The first 200 are used to tune the judge prompt, and the other 200 are used for validation. The first 200 were the material for revising the definition, and the casebook examples come from them. Validation gets the 200 that were not used for that work. The prompt is revised by looking only at the tuning set, and the validation set is used once at the end. Revising while looking at the validation set produces a judge fitted to those 200 answers. The reason is the same as for separating training data and test data in machine learning.

Suppose the result on the 200 validation answers is as follows.

| | LLM: correct | LLM: incorrect |
| --- | --- | --- |
| Gold: correct (120) | 114 | 6 |
| Gold: incorrect (80) | 16 | 64 |

The agreement rate is 89%. Under version 2 the two human annotators agreed with each other 90% of the time, so this is about the same level.

The errors, however, are not symmetric. The judge marked 6 correct answers as incorrect and 16 incorrect answers as correct. Accuracy by the gold labels is 60%, while the LLM judge reports 65%.

A lenient judge misses a decline in quality, because when incorrect answers increase, 20% of them are still counted as correct. If the direction and the rate of the errors are known, the accuracy computed from the LLM's judgments can be corrected (Rogan and Gladen, 1978).<sup id="note-ref-1"><a href="#note-1">1</a></sup>

If agreement falls far below the human level, the prompt is still not revised while looking at the validation set. Read the cases in the tuning set where the LLM's judgment and the gold label split, and sort them by cause. If the gold label was an oversight, fix the label. If it is a hole in the definition, go back to revising the definition. If the prompt is lacking, add casebook examples. After the fix, measure again with newly labeled cases as the validation set. A criterion that still does not reach a usable level is labeled by humans on a smaller number of items.

## Stage 3: Use it for evaluation and maintain it

From here on, the LLM judges the new answers after every configuration change. While it is in use, keep doing the following.

- Record the definition version, the annotator, and the date for every label. Numbers from different versions cannot be compared as they are.
- When the product specification changes, the correct answers change too. Link each label to the specification it was based on, and review it when the specification changes.
- When the judge model or the judge prompt is replaced, measure the direction of errors again on the 200 validation answers. A validation set that has been used many times is replaced with newly labeled cases.
- The LLM judge does not necessarily make the same errors on answers from a new configuration. Take a sample of the judged answers, have humans label them, and compare.
- Not every item needs two annotators. Once the definition is firm, have two people label 10% to 20% and monitor the agreement rate.

## What can be said after the design

The first report, "accuracy was 72%", can be restated as follows once the design is done.

> Accuracy was judged under version 2 of the definition. The agreement rate between the two annotators was 90% and $$\kappa$$ was 0.79, and the split cases were adjudicated. Accuracy under this standard is 60.5%. The LLM judge agreed with the adjudicated gold labels 89% of the time. Because it leniently marks 20% of incorrect answers as correct, accuracy computed from the LLM's judgments is reported after correction.

The number is smaller, but it is now possible to explain what it measures.

---

<span id="note-1"></span>1\. On the validation set, the LLM judged 95% of the correct answers (114/120) and 20% of the incorrect answers (16/80) as correct. Let $$p$$ be the true accuracy and $$q$$ the accuracy reported by the LLM judge. Then $$q = 0.95p + 0.20(1 - p)$$. Solving for $$p$$ gives $$p = (q - 0.20) / 0.75$$. On the validation set $$q = 0.65$$, so $$p = 0.60$$, which recovers the accuracy by the gold labels. <a href="#note-ref-1">↩</a>

## References

- Cohen, J. (1960). A Coefficient of Agreement for Nominal Scales. *Educational and Psychological Measurement*, 20(1), 37-46.
- Landis, J. R., & Koch, G. G. (1977). The Measurement of Observer Agreement for Categorical Data. *Biometrics*, 33(1), 159-174.
- Rogan, W. J., & Gladen, B. (1978). Estimating Prevalence from the Results of a Screening Test. *American Journal of Epidemiology*, 107(1), 71-76.
