---
layout: post
title: "How to Improve Accuracy: What Changed Between Before and After LLMs"
description: "Read the failed cases, form categories of causes and count them, and fix the largest ones first. This procedure has not changed since before LLMs. What changes is tied to conditions: the model is not trained in-house, correctness is not decided by matching, and the output changes between runs. Using a support chatbot as the example, this article goes through it step by step."
date: 2026-12-23 02:00:00
lang: en
ref: error-analysis
permalink: /en/error-analysis/
translation: /ja/error-analysis/
translation_label: "日本語"
---

The support chatbot's accuracy was 79.5%. The goal is to raise it from there.

Machine learning before LLMs had a diagnosis that could be done without reading a single case. Compare the error rate on the training data with the error rate on the validation data. If errors are frequent on the training data too, make the model larger. If they are frequent only on the validation data, add training data (Ng, 2018). A chatbot that calls an LLM provided through an API has no training data. This diagnosis is not available.

Even so, most of the procedure has not changed. Read about 100 failed cases, form categories of causes and count them, and fix the largest ones first. This method, which Ng (2018) called error analysis, applies as it is to systems that use an LLM. What changes does so when the following conditions hold.

- The model is not trained in-house
- Correctness is not decided by matching against a correct answer
- The output changes between runs
- The steps of the process are not fixed, and the model decides them

Using an LLM does not make all of these conditions hold. If an LLM only classifies inquiries, correctness is decided by matching against the correct label. If you fine-tune an LLM yourself, you are training the model. This article separates, for each step, what stays the same from what changes under each condition.

The example is the same SaaS support chatbot as in [the article on chatbot evaluation](/blog/en/chatbot-evaluation/). It retrieves the help documents that fit the question, and an LLM writes the answer from those documents. The evaluation set is the 400 cases from [the article on sampling design](/blog/en/sampling-design/), with 100 cases sampled from each of four strata: How-to, Account, Cancellation, and Billing. The numbers are hypothetical and are there for illustration.

## What stays the same and what changes

The figure shows the steps and the differences at each step.

<figure>
  <img src="{{ '/assets/img/error-analysis-flow-en.svg' | relative_url }}" alt="What stays the same and what changes with LLMs at each step of improving accuracy. In collecting errors, gathering about 100 failed cases is unchanged, and when correctness is not decided by matching it is judged. In splitting by cause, reading cases to form categories and attributing errors to parts are unchanged. When the model is not trained there is no direction before reading, when correctness is not decided by matching judge errors become a category, and when the steps are not fixed you find the first wrong step. Deciding the order does not change. In fixing, holding out the cases you do not read is unchanged, and when the model is not trained you fix prompts, retrieval, and documents, and one trial takes minutes. In verifying, measuring again and checking each category is unchanged, and running several times, measuring periodically, and reading the answers judged correct are added">
  <figcaption>The middle column is what has not changed since before LLMs, and the right column is what changes with LLMs. The tags on the right show the condition that causes each difference.</figcaption>
</figure>

Whether a tag's condition holds is decided by the task and the system design, not by whether an LLM is used.

| Condition | Where it holds | Where it does not |
| --- | --- | --- |
| The model is not trained in-house | Calling a model provided through an API | Using a model you fine-tuned yourself |
| Correctness is not decided by matching | Answer text, summarization, translation | Classification, field extraction |
| The output changes between runs | Systems that use an LLM | Inference with a classifier that has finished training |
| The steps of the process are not fixed | Agents | Processes with a fixed order, such as retrieval followed by generation |

The condition that correctness is not decided by matching did not appear with LLMs. The correctness of translation and summarization was never decided by matching. LLMs made development under these conditions the norm.

The top three rows of the table hold for the example chatbot. It generates after retrieving, so its steps are fixed. The sections below follow the numbers in the figure.

## 1. Collect errors

The starting point is still the cases that failed on the evaluation set. Ng (2018) recommends gathering about 100 failed cases and looking at them by hand. He says that about 20 errors give a rough sense of the major causes, and about 100 give a very good sense. In the example evaluation set, 124 of the 400 cases were incorrect. That is enough to read.

What changes is how correctness is decided. It changes when correctness is not decided by matching against a correct answer.

| | Decided by matching | Not decided by matching |
| --- | --- | --- |
| How correctness is decided | Whether the output matches the correct answer | A person or an LLM judges it against criteria |
| What gets mixed into the list of errors | Errors in the correct labels | Errors in the judgment |

The correctness of the chatbot's answer text is not decided by whether it matches a correct text. The 124 is the number of cases that an LLM judged incorrect against the criteria. Biases have been reported in judgment by LLMs, such as being affected by the order in which answers are shown and by the length of the text (Li et al., 2024).

When the judgment has errors, correct answers are mixed into the 124 incorrect cases, and wrong answers are mixed into the 276 correct cases. Step 2 deals with the former, and step 5 with the latter.

Errors on the measuring side existed before as well. Ng (2018) adds the cases whose correct label is wrong as one of the error categories and counts them. The difference is how often such errors enter. A correct label only has to be assigned once, but the judgment is redone every time the answers change. Each time the system is fixed, new judgment errors can enter.

When collecting, keep the intermediate outputs as well as the final output. The cause cannot be found without looking at the intermediate outputs. In the example, the following are lined up for each case.

- The user's question
- The chatbot's answer
- The documents retrieved
- The part of the specification that the correct answer is based on
- The judgment result and its reason

## 2. Split by cause

### Less is known before reading

When you train the model yourself, you had a sense of the direction of the fix before reading any cases. Compare the error rate on the training data with the error rate on the validation data. The numbers below are examples from Ng (2018).

| Error rate on training data | Error rate on validation data | What it shows | Direction of the fix |
| --- | --- | --- | --- |
| 15% | 16% | The model does not fit even the training data | Make the model larger |
| 1% | 11% | The model fits only the training data | Add training data |

When you call a provided model, there is no training data, so this comparison is not available. The direction of the fix is unknown until the cases are read.

That does not mean aggregates no longer tell anything. For a classification task, the confusion matrix is still useful. Which label was mistaken for which is visible from the aggregate. Why it was mistaken was, and still is, found by reading the cases.

### Read and form categories

How to read has not changed. Ng's (2018) example is image classification, where the misclassified images are looked at one by one and recorded in a table. Error categories such as "dog" and "blurry image" are the columns, and observations go in a comments column. The categories do not have to be decided at the start. Ones that come to mind while looking are added along the way.

Do the same for the chatbot. For each case, write what happened in one line.

| Question | What happened |
| --- | --- |
| I want to change the addressee on the invoice | The document retrieved was the one on changing the billing address. The document on the addressee was not retrieved |
| When is my data deleted after I cancel? | The help has no statement on this. The answer asserts "after 30 days" |
| Is it cheaper if I pay annually? | Answered 20%, as the document says. The document is out of date, and it is now 15% |

Write only what was observed. Not an evaluation such as "retrieval is weak", but what was retrieved and what was not. The reader should be someone who knows the product specification. They need to be able to say, against the specification, which part of the answer is wrong.

Once there are about 30 to 50 notes, group similar ones to form the categories.

- Separate by cause, not by symptom. "The answer is wrong" is a symptom, and "the right document was not retrieved" is a cause.
- Put things that are fixed in different places in different categories. Separating things that are fixed in the same place has no use.
- If "other" exceeds 20%, redo the categories.

### If there are intermediate outputs, attribute errors to parts

In a process with intermediate outputs, attribute each error to a part. This method also existed before. Ng (2018) uses as an example a process that connects a part that detects a cat and a part that classifies the breed. Look at the output of each part and decide which one made the mistake. When looking is not enough to decide, replace the earlier part's output with a correct one and rerun the later part. If the result becomes correct, the error belongs to the earlier part. If it stays wrong, it belongs to the later part.

In the chatbot, retrieval is the earlier part and generation is the later part. If the right document was not retrieved, count the case as a retrieval failure. When looking at the retrieved documents is not enough to decide, pass in the right document and generate the answer again. If the answer is now correct, it is a retrieval failure. If it is still wrong, it is a generation failure.

The cases counted as retrieval failures can include ones where generation would fail even with the right document. Regenerating the answer for all the cases counted as retrieval failures shows how many. In the example, the answer was regenerated only for the cases that could not be decided by looking at the retrieved documents.

After LLMs, processes that connect parts, such as retrieval and generation, became the norm, and this method is used more often.

For agents, this method cannot be used as it is. Ng's (2018) method assumes that the parts can be arranged in a fixed order. In an agent, the model decides what to run and in what order, so the number and order of steps differ from run to run. Read the record of actions in order and find the first step that went wrong. The categories end up being formed by the content of the error, such as a planning error, a wrong choice of tool, a wrong argument, or a misreading of a result.

### Make judgment errors one of the categories

In the example, the categories came out as follows.

| Category | What is happening | Where to fix |
| --- | --- | --- |
| Retrieval failure | The right document is not retrieved | Retrieval |
| No answer in the documents | The help has no statement, yet the chatbot answers | The documents, or the decision to reply "I don't know" |
| Outdated document | The answer follows the document, but the document differs from the current specification | The process for updating documents |
| Missing steps | The right document is retrieved, but the answer lacks necessary steps | The generation prompt |
| Misreading | The right document is retrieved, but the answer says something different from its content | The generation model or prompt |
| Judgment error | The answer is correct, but it is judged incorrect | The judgment criteria |

A judgment error is an error on the measuring side, not an error of the chatbot. It corresponds to the "mislabeled" category from before. When one is found, go back to the procedure in [the article on label design](/blog/en/label-design/) and fix the criteria or the judgment prompt.

The judgment criteria can change as you read. In a study of practitioners, the criteria could not be fully decided before grading outputs. Criteria were added and their interpretation changed in the course of grading (Shankar et al., 2024).

## 3. Decide the order

This step does not change. Count by category, read the share as a ceiling on improvement, and decide the order of fixes.

### Count by category

Count the 124 incorrect cases by category and stratum.

| Category | How-to | Account | Cancellation | Billing | Total |
| --- | --- | --- | --- | --- | --- |
| Retrieval failure | 5 | 6 | 8 | 9 | 28 |
| No answer in the documents | 2 | 3 | 14 | 9 | 28 |
| Outdated document | 1 | 2 | 4 | 17 | 24 |
| Missing steps | 3 | 5 | 9 | 5 | 22 |
| Misreading | 2 | 2 | 3 | 5 | 12 |
| Judgment error | 1 | 2 | 2 | 5 | 10 |
| Total | 14 | 20 | 40 | 50 | 124 |

These counts cannot be read as how frequent each category is in production. The evaluation set samples 100 cases from each of four strata. In production, How-to is 50%, Account 35%, Cancellation 10%, and Billing 5%. Weight by the share of each stratum to convert the counts into a share of all production inquiries. For retrieval failure, it is as follows.

$$
0.50 \times \frac{5}{100} + 0.35 \times \frac{6}{100} + 0.10 \times \frac{8}{100} + 0.05 \times \frac{9}{100} = 0.0585
$$

Calculating this for every category changes the ranking.

| Category | Count in the evaluation set | Share in production |
| --- | --- | --- |
| Retrieval failure | 28 | 5.85% |
| Missing steps | 22 | 4.40% |
| No answer in the documents | 28 | 3.90% |
| Outdated document | 24 | 2.45% |
| Misreading | 12 | 2.25% |
| Judgment error | 10 | 1.65% |
| Total | 124 | 20.50% |

Missing steps, fourth by count, moves up to second. That is because it occurs in How-to and Account, the strata with many inquiries. The total of 20.5% matches 100% minus the accuracy of 79.5%.

### Read the share as a ceiling on improvement

Ng (2018) reads the share of a category as the ceiling on the errors that fixing that category can remove. In the example, fixing every retrieval failure raises accuracy from 79.5% to 85.35% at most. Fixing every misreading raises it by only 2.25 points.

A ceiling is not a forecast. The cases counted as retrieval failures can include ones that fail in generation even after retrieval is fixed. The actual gain is smaller than the ceiling.

The order of fixes is not decided by the share alone. Ng (2018) also says to take into account how much progress can be expected and how much work it takes. Here, the cost of an error is considered as well.

| Category | Share in production | Concentration in high-cost strata | Effort to fix |
| --- | --- | --- | --- |
| Retrieval failure | 5.85% | Little imbalance | Medium. Add reranking |
| Missing steps | 4.40% | Somewhat more in Cancellation | Small. Fix the prompt |
| No answer in the documents | 3.90% | More in Cancellation | Large. Documents have to be written |
| Outdated document | 2.45% | Concentrated in Billing | Medium. Set up an update process |
| Misreading | 2.25% | Little imbalance | Large. Requires changing the model |
| Judgment error | 1.65% | Somewhat more in Billing | Small. Fix the criteria |

Outdated document is fourth by share in production. But answering a Billing question with an old price means telling the customer a wrong amount. Seventeen of the 100 Billing cases have this cause. A category with a small share moves up in the order if it is concentrated in a stratum where errors are costly.

Judgment error is handled outside this order. It is an error on the measuring side, so leaving it makes the numbers for the other categories unreliable too. Fix the criteria in parallel with the other fixes.

In this example, the order is retrieval failure, missing steps, and then outdated document.

## 4. Fix

This step changes when the model is not trained in-house.

| | The model is trained | Not trained |
| --- | --- | --- |
| What gets fixed | Training data, features, model architecture | Prompts, retrieval, documents, tools, the choice of model |
| Time for one trial | The time to retrain. Hours to days if the model is large | The time to rewrite a prompt and run it. Minutes |
| What fixing the data means | Adding training data. Correcting labels | Adding to the documents that retrieval searches. Updating them |

In the example, no answer in the documents and outdated document are the data problems. What gets fixed is not training data but the help documents and the process that updates them.

When one trial takes minutes, the number of trials goes up. The prompt is fixed while looking at the cases in that category, so the more trials there are, the more the fix comes to fit the cases that were read. Results on the cases that were read stop being reliable.

The remedy is the same as before. Ng (2018) recommends splitting the validation data into a part you look at and a part you do not look at and use only for measuring. If performance rises quickly only on the part you look at, you have fitted to that part. That is why the article on sampling design says to separate the development set from the release-decision set.

Fix one category at a time. Fixing several categories at once makes it impossible to tell which change had the effect. In the example, the first fix is adding reranking to retrieval.

## 5. Verify

### Measure again and check each category

Looking at the change in each category after a fix, and not only at accuracy, has not changed. Suppose reranking is added to retrieval, the evaluation is rerun on the same 400 cases, and the result is as follows. The fix to the judgment criteria is not yet in.

| Category | Before the fix | After the fix | Change |
| --- | --- | --- | --- |
| Retrieval failure | 5.85% | 2.55% | Down 3.30 points |
| Missing steps | 4.40% | 5.35% | Up 0.95 points |
| No answer in the documents | 3.90% | 4.00% | Up 0.10 points |
| Outdated document | 2.45% | 2.45% | No change |
| Misreading | 2.25% | 2.85% | Up 0.60 points |
| Judgment error | 1.65% | 1.65% | No change |
| Total | 20.50% | 18.85% | Down 1.65 points |

Retrieval failure fell by 3.30 points. But accuracy rose by only 1.65 points. That is because missing steps and misreading increased.

The retrieval fix did not break generation. The questions on which retrieval failed had been counted as retrieval failures without checking whether generation would fail too. Now that the right document is retrieved, the generation failures are counted. In a process that connects parts, fixing the earlier part brings the errors of the later part to the surface.

Looking only at accuracy leads to the conclusion "retrieval was fixed, yet accuracy rose by only 1.65 points". Looking by category leads to the conclusion "retrieval is fixed. Generation is next".

Also check whether any question that was correct before the fix has turned incorrect. Read each such question one by one.

These 400 cases are the ones that were read and used for fixing. What they show is only which category the errors moved to. How much accuracy rises in production is checked on the release-decision set.

### Each condition adds a check

| Condition | Added check | Reason |
| --- | --- | --- |
| The output changes between runs | Whether the difference is larger than the range seen when rerunning with nothing changed | Accuracy changes between runs even when nothing is changed |
| The model is not trained in-house | Whether the results have changed although nothing was changed | The provider updates the model |
| Correctness is not decided by matching | Whether wrong answers are mixed into the answers judged correct | Reading only the incorrect cases finds only the errors where a correct answer was judged incorrect |

For the first row, run both the before and the after several times and see whether the difference exceeds the range. A difference of 1.65 points in accuracy can fall within the range with 400 cases. Read the large changes first, such as the 3.30-point fall in retrieval failure, and do not read the small ones, such as the 0.10-point rise. What to do when classification labels change between runs is covered in [the article on labels that change between runs](/blog/en/run-to-run-variance/).

For the second row, measure again periodically even when the system has not been changed. A model you trained yourself did not change unless you retrained it.

For the third row, sample a few dozen of the answers judged correct and read them too. If wrong answers are hidden among the correct ones, accuracy comes out higher than it is. Ng (2018) also writes that when correcting labels, the labels of the correctly classified cases should be checked as well. Correcting only the labels of the misclassified cases biases the evaluation.

Collecting the remaining incorrect cases is where the procedure returns to step 1. Fixing the system changes the breakdown of errors, so read again and update the categories too.

## What can be said after one cycle

> Accuracy is 79.5%, and the remaining 20.5% was split by cause. The largest is retrieval failure, at 5.85% of production inquiries. Next is missing steps, at 4.40%. Errors from outdated documents are 2.45%, but most of them occur in Billing questions. After adding reranking to retrieval, retrieval failure fell to 2.55% on the same 400 cases. Missing steps rose to 5.35%, so the generation prompt is fixed next. The change in accuracy will be checked on the release-decision set.

## References

- Li, H., Dong, Q., Chen, J., Su, H., Zhou, Y., Ai, Q., Ye, Z., & Liu, Y. (2024). LLMs-as-Judges: A Comprehensive Survey on LLM-based Evaluation Methods. arXiv:2412.05579.
- Ng, A. (2018). *Machine Learning Yearning*. deeplearning.ai.
- Shankar, S., Zamfirescu-Pereira, J. D., Hartmann, B., Parameswaran, A. G., & Arawjo, I. (2024). Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences. *UIST '24*. arXiv:2404.12272.
