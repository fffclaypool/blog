---
layout: post
title: "How to Design the Sampling for an Evaluation Set"
description: "Accuracy can go up in the staging environment while the online KPI gets worse in production. Using a support chatbot as the example, this article goes through the possible factors, the steps for sampling at random from production, stratification and weighting, sample size and error, the split between a development set and a release-decision set, the failure-case set built after release, and resampling."
date: 2026-12-18 02:00:00
lang: en
ref: sampling-design
permalink: /en/sampling-design/
translation: /ja/sampling-design/
translation_label: "日本語"
---

When the evaluation set was run in the staging environment (STG) before release, the chatbot's accuracy went up from 69% to 78%. Yet when the change was released, the online KPI in production went down.

The cause sometimes lies in how the evaluation set was sampled or in how the accuracy was computed. An evaluation set has to be sampled at random from the inquiries in production, and the accuracy has to be computed with weights equal to the shares in production.

The example is the same SaaS support chatbot as in [the article on chatbot evaluation](/blog/en/chatbot-evaluation/). The numbers are hypothetical and are there for explanation.

## Why accuracy goes up in STG while the online KPI goes down in production

When accuracy goes up in STG but the online KPI in production does not, the following factors are possible.

| Factor | What happens | What to do |
| --- | --- | --- |
| The cases are sampled at random, but the shares of the strata differ from the production distribution and no weights are applied | A change in an oversampled stratum shows up too strongly in the accuracy | Weight by the shares in production |
| Conversations with low ratings or failure cases collected by developers are mixed in | Many failures get in, and the set no longer follows the production distribution | Resample at random from all cases |
| Some inquiries never reach the logs | Questions from customers who switched to the phone are missing | Record the range that cannot be sampled |
| The accuracy is measured on cases that were used in development | The effect of fixes tuned to the cases that were read comes out too high | Separate the development set from the release-decision set |
| A difference within the margin of error is read as an improvement | No difference appears in production | Decide the sample size from the error, and report confidence intervals |
| The set was sampled long ago | Questions about new features are missing | Resample regularly |
| Accuracy and the online KPI measure different things | Users ask for a handoff to a human even when the answer is correct | Not covered in this article |

The last row cannot be fixed by sampling. The example at the top corresponds to rows 1 and 4. Its numbers are shown in the course of the steps below.

## Sample at random from production, and measure with the shares in production

The figure shows the whole procedure.

<figure>
  <img src="{{ '/assets/img/sampling-design-flow-en.svg' | relative_url }}" alt="How the target narrows from the population to the estimate, and what to watch for at each stage. Write the target population down as a sentence. Only the questions that remain in the chat logs can be sampled. Define the strata: How-to 50%, Account 35%, Cancellation 10%, Billing 5%. Strata can use only attributes known for every case before sampling. Sample 100 cases at random from each of the four strata. Avoid a single period, conversations with low ratings, and cases used in development. After labeling, 98, 96, 93 and 88 cases remain once the unjudgeable ones are removed. Weighting back gives an estimated accuracy of 79.5% with a 95% confidence interval of plus or minus 4.5 points. This number is about the population written down at the start. The population changes, so record how the set was sampled and resample regularly.">
  <figcaption>The target narrows several times between the population and the estimate. Billing has grown from 5% to a quarter of the set and Cancellation from 10% to a quarter, so the weights are restored at the end.</figcaption>
</figure>

The sections below follow the numbers in the figure. After that come the failure-case set built after release, and resampling.

## 1. Write the population down

Decide the population to the point where it can be written as a sentence like this.

> The first question of each inquiry that arrived in Japanese from customers under contract during October 2026. Inquiries from internal and test accounts are excluded.

It contains the period, the range of customers, the language, and the exclusion rules. Without this, there is no answer when someone later asks whether the accuracy also applies to inquiries in English.

### Decide the sampling unit

Sampling by question brings in more questions from customers who ask a lot. If one company accounts for a tenth of all inquiries, a tenth of the evaluation set will be that company's questions. That is fine if the goal is the quality per inquiry. If the goal is the experience per customer, sample customers first and then sample questions.

## 2. Check what can be sampled

The population of interest and the range that can actually be sampled do not always match. Only the inquiries that remain in the logs can be sampled. The following are outside the range from the start.

- Questions from customers who used the phone or email instead of the chat.
- Questions that were typed but never sent because the user closed the window.
- Logs that were deleted after the retention period.

If many customers switch to the phone because the chatbot could not solve their problem, the questions left in the logs lean toward the ones that are easy to solve. The gap is hard to remove. Write down where it is, together with the definition of the population.

## 3. Define the strata

Divide the population into strata by attributes such as intent (how-to, billing, cancellation and so on), customer size, or inquiry channel, and sample at random within each stratum. This is called stratified sampling.

Choose the attributes from the axes along which the results need to be reported separately and the axes along which accuracy is likely to differ a lot. Only attributes that are known for every case before sampling can be used. "Whether the answer was correct" cannot define a stratum.

If the strata are too fine, each one gets too few cases. Ten intents and three customer sizes make 30 strata. Spreading 400 cases over them leaves about 13 per stratum. Limit the strata to the axes that need separate reporting.

In this example, the inquiries are divided into four strata by intent.

| Stratum | Share in the population |
| --- | --- |
| How-to | 50% |
| Account | 35% |
| Cancellation | 10% |
| Billing | 5% |

### When a classifier decides the strata

Using intent as a stratum requires an intent for every case. Nobody can read every case, so a classifier is used, and a classifier makes mistakes.

Even with mistakes, the weighted overall accuracy is not biased. As long as the stratum is defined as "questions the classifier judged as billing" and its share is used as the weight, the calculation holds.

What changes is the meaning of the number for each stratum. The "accuracy on billing" reported later is, strictly speaking, the accuracy on questions the classifier judged as billing. The billing questions the classifier missed are in the other strata. If it misses 20% of the billing questions, the 300 cases sampled from the other three strata contain only about four billing questions. The questions that get missed tend to be phrased in untypical ways, and the chatbot also tends to fail on them. The number for billing may look better than it really is.

Have a person also label the intent of the sampled cases. Counting the disagreements with the classifier shows how much is being missed.

## 4. Sample from each stratum

### Decide the sample size from the error of the numbers used for decisions

When an accuracy $$p$$ is estimated from $$n$$ cases, the standard error is $$\sqrt{p(1-p)/n}$$. The variance of a stratified, weighted estimate is the sum of the variances of the strata multiplied by the squared weights. Let $$W_h$$ be the share of stratum $$h$$ in the population and $$n_h$$ the number of cases sampled from it.

$$
\mathrm{Var}(\hat{p}) = \sum_h W_h^2\,\frac{p_h(1-p_h)}{n_h}
$$

With the same 400 cases, the error changes with how they are allocated to the strata. The comparison below assumes accuracies of 86% for How-to, 80% for Account, 60% for Cancellation and 50% for Billing.

| Allocation | How-to / Account / Cancellation / Billing | Overall | Cancellation | Billing |
| --- | --- | --- | --- | --- |
| Proportional to the population | 200 / 140 / 40 / 20 | ±3.8pt | ±15pt | ±22pt |
| Neyman allocation | 179 / 145 / 50 / 26 | ±3.8pt | ±14pt | ±19pt |
| In between | 140 / 100 / 80 / 80 | ±4.2pt | ±11pt | ±11pt |
| Equal | 100 / 100 / 100 / 100 | ±4.5pt | ±10pt | ±10pt |

The numbers are the half-widths of the 95% confidence intervals<sup id="note-ref-1"><a href="#note-1">1</a></sup>.

Neyman allocation is the allocation that minimizes the overall error (Neyman, 1934). It allocates cases in proportion to the product of the stratum's share $$W_h$$ and the standard deviation within the stratum $$\sqrt{p_h(1-p_h)}$$. In this example it is almost the same as allocating in proportion to the population.

If only the overall number matters, either of the first two is fine. But the number for Billing then has a width of around ±20pt and cannot be used for a decision. Raising Billing and Cancellation to 80 cases each widens the overall error by only 0.4pt and halves the error for Billing. For each number used in a decision, work back from the acceptable error to the number of cases.

The accuracy $$p_h$$ of each stratum is not known before sampling. Either estimate it from a small trial sample, or plug in 0.5, which gives the largest error.

### Oversample the small strata

In this example, a failure on billing or cancellation is costly, so each needs its own number. Sampling in proportion to the population would give only 20 billing cases and 40 cancellation cases, and the error would be too large. So 100 cases are sampled from each of the four strata. The overall error is ±4.5pt, and the error for Billing and for Cancellation is ±10pt. Billing is sampled at five times its share and Cancellation at 2.5 times.

When a stratum is oversampled, always record the share of each stratum together with the number of cases sampled. Without them, the weights cannot be restored later.

### Questions from the same customer carry less information than their count

The calculations so far assume that the sampled cases are independent of each other. The assumption breaks when several questions come from the same customer. The same customer asks about the same feature in similar words. If one of the answers is correct, the others tend to be correct as well.

The size of the effect can be estimated with the design effect (Kish, 1965). Let $$m$$ be the average number of cases per customer and $$\rho$$ the correlation between the results of questions from the same customer.

$$
\mathrm{deff} = 1 + (m - 1)\rho
$$

Suppose the 400 cases come from 80 companies, five each on average, and $$\rho = 0.2$$. The design effect is 1.8, which makes the set worth only about 220 independent cases. The confidence interval widens by a factor of $$\sqrt{1.8} \approx 1.3$$, and ±4.5pt becomes ±6.0pt.

When sampling, put a cap on the number of cases from the same customer or the same conversation. When computing the confidence interval, resample by customer, not by question.

### Choose a period that covers the cycles

The content of inquiries changes over time. Billing questions increase at the end of the month, and questions about a new feature increase right after it ships. On the day of an outage, the inquiries are all about the outage. Sampling from one particular day or week carries the bias of that period straight into the set. Choose a period that covers at least one weekly and one monthly cycle. Decide whether to include or exclude temporary events such as outages and campaigns, and record the decision.

### Keep out low-rated conversations and collected failure cases

A thumbs-down, a handoff to a human, and a submission to the contact form are cases where the user took an action. The users who act are a part of all users, and they lean toward the ones who are most dissatisfied. Such cases are good for finding failures, but a rate computed from them does not apply to the population. The set used for accuracy is sampled at random from all cases, regardless of what the users did.

Cases collected by developers have the same problem. A set of "interesting failures" or "questions used in the demo" leans toward the interests of the person who collected it.

### Separate the development set from the release-decision set

When incorrect answers are read and fixed again and again, the fixes come to fit the cases in that set. Accuracy measured on the same set comes out higher than accuracy on questions that have not been seen. The release decision needs a set that was not looked at during development. In the example at the top, one set was used for both.

| | Development set | Release-decision set |
| --- | --- | --- |
| Use | Run many times, read the incorrect answers, and fix | Run before a release and look at the numbers |
| Are the cases read? | Yes | As a rule, no |
| Sampling | At random from production | At random from production |
| Accuracy | Weighted by the shares in production | Weighted by the shares in production |

Both sets are sampled at random from production, and accuracy is computed with the same weights. The weights also apply when incorrect answers are counted in the development set.

The evaluation set in the example at the top was also made of 100 cases from each of the four strata. The developers decided where to fix by counting the incorrect answers as they were. Before the change, 124 of the 400 cases were incorrect, and 90 of those were billing and cancellation. After repeated fixes aimed at billing and cancellation, the answers on how-to and account questions got worse. Counted with the weights, two thirds of the incorrect answers in production are on how-to and account questions. The numbers for each stratum are shown in step 6.

Separating the sets alone would not have prevented the example at the top. If the release-decision set were also 100 cases from each of the four strata and simply pooled, it would give 78% as well.

When splitting, keep all the questions of a customer or a conversation together on the same side. Splitting by question puts nearly identical questions from the same customer on both sides. Merge near-duplicate questions before splitting.

The cases in the release-decision set are not used for any other development work either. Using them as few-shot examples or for tuning the prompt raises the numbers on that set. So does writing additional help documents based on those questions.

The release-decision set also moves closer to a development set every time it is used. If fixes are made each time its number drops, the fixes come to fit that set as well. If the accuracy on the release-decision set is clearly lower than on the development set, the system has been fitted too closely to the development set. Resample the release-decision set regularly. Resampling is covered in a later section.

When only a few cases can be labeled, give priority to the release-decision set. Splitting 400 cases in half widens an error of ±4.5pt to ±6.4pt. The development set is used mainly to read incorrect answers and find where to fix, so it is still useful with a large error. The release-decision set is used to decide by numbers, so a smaller error is better.

### Allocating the cost

The number of cases that can be labeled is limited. Decide how to allocate it across the strata and between the first round and later resampling. Labeling also has the cost of having two people label the same case. Budget for both together. Having two people label 100 of 300 cases sometimes makes the reliability of the numbers easier to explain than having one person label 400.

## 5. Label the cases

Give each sampled case a label of correct or incorrect. How to define the labels and how to check the agreement between annotators is covered in [the article on label design](/blog/en/label-design/). What matters on the sampling side is how to treat the cases that did not get a label.

Suppose 25 of the 400 sampled cases turned out to be unjudgeable. Unjudgeable cases are common among ambiguous questions and logs that were cut off partway. The chatbot also tends to fail on these. The 25 removed cases did not drop out at random.

Always report the number of cases removed. Counting them per stratum shows the skew.

| Stratum | Sampled | Unjudgeable | Judged |
| --- | --- | --- | --- |
| How-to | 100 | 2 | 98 |
| Account | 100 | 4 | 96 |
| Cancellation | 100 | 7 | 93 |
| Billing | 100 | 12 | 88 |

Unjudgeable cases make up 12% of Billing and 2% of How-to. Their effect on the accuracy is checked in the next step.

## 6. Weight back and estimate

The calculation is shown first for the case where all 400 cases received a label.

| Stratum | Share in the population | Sampled | Correct | Accuracy |
| --- | --- | --- | --- | --- |
| How-to | 50% | 100 | 86 | 86% |
| Account | 35% | 100 | 80 | 80% |
| Cancellation | 10% | 100 | 60 | 60% |
| Billing | 5% | 100 | 50 | 50% |

Pooling the 400 cases as they are gives an accuracy of $$276/400 = 69\%$$. This is the number before the change in the example at the top. Billing and Cancellation are oversampled, so it is not the accuracy in production. The overall accuracy is computed by weighting the accuracy of each stratum by its share in the population $$W_h$$.

$$
\hat{p} = \sum_h W_h\,\hat{p}_h = 0.50 \times 0.86 + 0.35 \times 0.80 + 0.10 \times 0.60 + 0.05 \times 0.50 = 0.795
$$

The estimated accuracy in production is 79.5%, which differs from the pooled number by 10.5pt.

### Add a confidence interval

Put this result into the variance formula from step 4. The standard error is about 2.3pt, and the 95% confidence interval is ±4.5pt.

$$
\sqrt{0.50^2 \times \frac{0.1204}{100} + 0.35^2 \times \frac{0.16}{100} + 0.10^2 \times \frac{0.24}{100} + 0.05^2 \times \frac{0.25}{100}} \approx 0.023
$$

For strata with few cases or with an accuracy close to 0% or 100%, the confidence interval from the formula above is not reliable. An example is 19 correct out of 20. Use a method that holds up with small counts, such as the Wilson interval (Wilson, 1927).

### Compare before and after a change with the weights

In the example at the top, these 400 cases were pooled as they were to compare before and after the change. The accuracy of each stratum had changed as follows.

| Stratum | Share in the population | Sampled | Before | After |
| --- | --- | --- | --- | --- |
| How-to | 50% | 100 | 86% | 76% |
| Account | 35% | 100 | 80% | 76% |
| Cancellation | 10% | 100 | 60% | 82% |
| Billing | 5% | 100 | 50% | 78% |

The configuration after the change is computed with the same weights.

$$
0.50 \times 0.76 + 0.35 \times 0.76 + 0.10 \times 0.82 + 0.05 \times 0.78 = 0.767
$$

| How the accuracy is computed | Before | After | Difference |
| --- | --- | --- | --- |
| Pooling the 400 cases as they are | 69% | 78% | up 9pt |
| Weighting by the shares in the population | 79.5% | 76.7% | down 2.8pt |

Pooled, the accuracy goes up. Weighted, it goes down. When comparing configurations as well, compare the weighted numbers, not the pooled ones.

The difference has an error too. It is the difference of two accuracies that each have an error of ±4.5pt, so if they were measured on separate sets, the error of the difference would be about 1.4 times as large, ±6.4pt. Running both configurations on the same set allows the results to be paired question by question, which makes the error smaller than that. Even so, a difference of 2pt or 3pt on this set cannot be read as an improvement or a decline. What this example does show is that a 9pt improvement did not happen in production.

The 76.7% cannot be read as the accuracy in production either. The accuracy on billing and cancellation went up as a result of reading and fixing the incorrect answers in this very set. On questions that were not seen during development, it may not have gone up that much. The accuracy in production may be lower than 76.7%. Checking this takes a release-decision set that was not used in development.

### Check how far the number moves with the treatment of unjudgeable cases

Now bring the 25 unjudgeable cases from step 5 into the calculation. Suppose the judged cases had the following numbers of correct answers.

| Stratum | Judged | Correct | Unjudgeable |
| --- | --- | --- | --- |
| How-to | 98 | 84 | 2 |
| Account | 96 | 77 | 4 |
| Cancellation | 93 | 56 | 7 |
| Billing | 88 | 44 | 12 |

Computed from the judged cases only, the accuracy is 50% for Billing and 79.5% overall.

If every unjudgeable case were incorrect, Billing would be $$44/100 = 44\%$$. If every one were correct, it would be $$56/100 = 56\%$$. The same calculation for the overall accuracy gives a range from 76.8% to 80.5%.

Apart from the sampling error, the number for Billing has a range of ±6pt that comes from the unjudgeable cases. Adding more cases does not narrow this range. The only way to narrow it is to reduce the unjudgeable cases. Find out why billing questions are so often unjudgeable, then add the material needed for judging or fix how the logs are recorded.

## When a weak spot is found after release, build a separate failure-case set

After release, it sometimes becomes clear that a particular kind of question fails often in production. The clues are conversations with a thumbs-down, conversations handed off to a human, and what was learned from reading the incorrect answers in the evaluation set.

Fixing a weak spot takes a good number of cases of that kind. A randomly sampled set usually contains only a few. Suppose, for example, that questions about switching from annual to monthly billing turn out to fail often. Of the 100 billing cases, six were of this kind. Six cases are not enough to tell whether the problem has been fixed.

So 50 questions of this kind are picked from the production logs and kept separately as a failure-case set. A failure-case set is a collection of cases that failed, or are likely to fail, picked on purpose.

| | Randomly sampled set | Failure-case set |
| --- | --- | --- |
| When it is built | Before the first release | After release, when a weak spot is found |
| Purpose | To know the accuracy in production | To fix a weak spot and confirm the fix |
| How it is collected | At random from the population | By picking cases that failed or are likely to fail |
| What can be reported | Rates and confidence intervals | Kinds of failure with examples, and the number of cases fixed |

Because a failure-case set is picked on purpose, the accuracy on it is not the accuracy in production. Do not report rates from this set.

Do not mix the two sets. Adding failure cases to the randomly sampled set makes the accuracy come out lower than it really is. How much lower cannot be computed afterward. Write which kind of set it is in the name or the description of the set. A failure-case set is for development and is not used for the release decision.

Check the effect of a fix on both sets. On the failure-case set, confirm that the targeted kind of question has been fixed. On the randomly sampled set, confirm that the weighted accuracy has not gone down. A fix for a weak spot can make the answers to other kinds of questions worse. The example at the top would have been prevented by the second check.

## Keep recording and resampling after the set is built

### The population changes

As features are added to the product and the customer base shifts, the distribution of inquiries changes too. An evaluation set sampled half a year ago does not contain the kinds of questions that have increased since then.

If the release-decision set is used without resampling, a change in the production distribution does not show up in the accuracy. Suppose the accuracy moved as follows when the set sampled in April was kept in use and when the set was resampled every quarter. A new feature, workflow automation, shipped in July.

| Time | Share of questions about the new feature | Keeping the April set | Resampling every quarter |
| --- | --- | --- | --- |
| April | 0% | 78% | 78% |
| July | 4% | 79% | 75% |
| October | 9% | 80% | 70% |

On the April set, the accuracy rises little by little. On the resampled sets, it falls. The April set contains no questions about the new feature, so failures on them do not show up in the accuracy.

The accuracy on a resampled set has an error of about ±5pt each time. One change alone is not enough to say that it has dropped. The share of questions about the new feature, on the other hand, is counted from all the logs and has almost no error. When a stratum's share has changed a lot, oversample that stratum alone and measure its accuracy. If it is low, resample the set without waiting for the next quarter.

The accuracy before and after resampling cannot be compared directly, because the sets are different. To compare before and after a change in the configuration, run both configurations on the same set.

### Record enough to reproduce the set

Make sure the evaluation set can be built again by the same procedure. Without a record, there is no answer when someone later asks why a case is in the set or why a stratum is small.

| Item to record | Example |
| --- | --- |
| Definition of the population | October 2026, customers under contract, Japanese, first question |
| Range that could not be sampled | Inquiries by phone and email |
| Kind of set | Release-decision set, randomly sampled |
| Sampling unit | Question, with at most three per customer |
| Exclusion rules | Internal and test accounts, the hours of the outage on October 14 |
| How the strata were decided | Output of the intent classifier v2 |
| Shares of the strata and cases sampled | 100 each from How-to 50%, Account 35%, Cancellation 10%, Billing 5% |
| Random seed and sampling code | Seed value, query, commit of the code |
| Time of the source data | Date and time the logs were retrieved |
| Unjudgeable and missing cases | Billing 12, Cancellation 7, Account 4, How-to 2 |
| How it was split from the development set | Split by customer |

Even with the random seed recorded, the same cases cannot be drawn again if the order of the source logs changes. Hashing the inquiry ID and choosing the cases by the hash value does not depend on the order. Logs have a retention period, so store the sampled cases themselves together with the evaluation set.

## What can be reported after the design

The statement at the top, "accuracy went up from 69% to 78%," did not say which inquiries the number was about. After the steps above, the report can read as follows.

> We estimated the accuracy in production for the inquiries in Japanese that arrived by chat from customers under contract in October 2026. The inquiries were divided into four strata by intent, 100 cases were sampled from each, and the results were weighted by the shares in the population. The estimate is 79.5%, with a 95% confidence interval of ±4.5pt. Depending on how the 25 unjudgeable cases are treated, it ranges from 76.8% to 80.5%. For Billing alone it is 50%, with a confidence interval of ±10pt. The configuration after the change gives 76.7% with the same weights, so the accuracy has not gone up. This number was measured on a set used in development, so the real value may be lower.

---

<span id="note-1"></span>1\. The half-width of a 95% confidence interval is 1.96 times the standard error. The overall standard error is the square root of the variance formula in the text. The variance is the sum of the terms $$W_h^2\,p_h(1-p_h)/n_h$$ over the strata.

| Stratum | $$W_h^2$$ | $$p_h(1-p_h)$$ | Term for equal allocation (100 each) | Term for proportional allocation (200, 140, 40, 20) |
| --- | --- | --- | --- | --- |
| How-to | 0.25 | 0.1204 | 0.000301 | 0.000151 |
| Account | 0.1225 | 0.16 | 0.000196 | 0.000140 |
| Cancellation | 0.01 | 0.24 | 0.000024 | 0.000060 |
| Billing | 0.0025 | 0.25 | 0.000006 | 0.000031 |
| Variance (sum of the four rows above) | | | 0.000527 | 0.000382 |
| Standard error (square root of the variance) | | | 0.0230 | 0.0195 |
| Half-width (1.96 times the standard error) | | | ±4.5pt | ±3.8pt |

The half-width for a single stratum comes from the formula for that stratum alone, $$1.96 \times \sqrt{p_h(1-p_h)/n_h}$$. For Billing it is $$1.96 \times \sqrt{0.25/20} \approx 0.22$$ with 20 cases and $$1.96 \times \sqrt{0.25/100} \approx 0.10$$ with 100 cases. <a href="#note-ref-1">↩</a>

## References

- Neyman, J. (1934). On the Two Different Aspects of the Representative Method: The Method of Stratified Sampling and the Method of Purposive Selection. *Journal of the Royal Statistical Society*, 97(4), 558-625.
- Kish, L. (1965). *Survey Sampling*. Wiley.
- Cochran, W. G. (1977). *Sampling Techniques* (3rd ed.). Wiley.
- Wilson, E. B. (1927). Probable Inference, the Law of Succession, and Statistical Inference. *Journal of the American Statistical Association*, 22(158), 209-212.
