---
layout: post
title: "How to Read a Difference in Accuracy: Splitting the Width of the Confidence Interval by Cause"
description: "Accuracy can go up after a fix without the difference being the effect of the fix. Using a support chatbot as the example, this article splits the width of the difference into which cases were sampled, changes in the answer, and changes in the judgment, and goes through how to measure each part and how to reduce it."
date: 2026-12-24 01:00:00
lang: en
ref: reading-accuracy-differences
permalink: /en/reading-accuracy-differences/
translation: /ja/reading-accuracy-differences/
translation_label: "日本語"
---

Reranking was added to retrieval, and the evaluation was rerun on the same 400 cases. The accuracy of configuration A, before the fix, was 79.5%, and that of configuration B, with reranking, was 81.15%. This difference of 1.65 points alone does not show that reranking had an effect. Even when the results of A and B are matched case by case on the same 400 cases, the 95% confidence interval of the difference runs from -1.8 to +5.1 points and includes 0.

The causes of an interval this wide can be measured separately. Rerunning with nothing changed is enough to flip the correctness of 34 of the 400 cases. When the width of the interval is split by variance, 75% comes from this run-to-run variation and 25% from which cases were sampled. The former shrinks with more runs, and the latter shrinks only with more cases. Even when each configuration is run five times and the averages are compared, 400 cases can detect only a difference larger than 3.1 points.

The example continues from [the article on improving accuracy](/blog/en/error-analysis/). It uses the same support chatbot and the same 400 cases. The 400 cases are 100 each from four strata: How-to, Account, Cancellation, and Billing. As in [the article on sampling design](/blog/en/sampling-design/), accuracy is weighted by the share of each stratum in production. The numbers are hypothetical values for explanation.

## What is mixed into a difference

Besides the effect of the fix, a difference in accuracy contains which cases were sampled, run-to-run variation, and selection bias. Run-to-run variation splits further into changes in the answer and changes in the judgment.

The width of a confidence interval is not decided by case sampling alone. Run-to-run variation is inside the same width. The interval at the top of this article extends ±3.5 points around the difference. Split by cause, this width looks like the figure.

<figure>
  <img src="{{ '/assets/img/accuracy-difference-variance-en.svg' | relative_url }}" alt="Breakdown of the variance of the difference. With one run each, 25% comes from which cases were sampled, 46% from the answer changing between runs, and 29% from the judgment changing between runs. More runs shrink only the run-to-run part, and the standard error becomes 1.12 points with 5 runs each, 0.95 points with 20 runs each, and 0.88 points at the floor. Selection bias is not included in the width of the interval">
  <figcaption>The upper part is the breakdown when each configuration is run once. The lower part is the breakdown when the number of runs is increased.</figcaption>
</figure>

| What is mixed in | Content | Share of the variance of the difference | How to reduce it |
| --- | --- | --- | --- |
| Which cases were sampled | The difference depends on which 400 cases are in the evaluation set | 25% | Add cases. More runs do not change it |
| The answer changing between runs | The answer to the same question changes between runs | 46% | Add runs. Add cases |
| The judgment changing between runs | The judgment of the same answer changes between runs | 29% | Judge the same answer several times. Fix the judgment criteria. Add cases |
| Selection bias | When many variants are tried and the best is picked, one that came out well by chance gets picked | Not included in the width of the interval | After picking, recheck on unseen cases |

In this example, 75% of the variance of the difference comes from run-to-run variation. With case sampling alone, the width of the interval would be ±1.7 points. How to reduce the width depends on the cause. More runs do not change the part that comes from case sampling.

### Formulas for the breakdown

The width in the figure is the square of the standard error. Below, this is written $$V$$. Standard errors themselves do not add up to the total across causes. The squared value $$V$$ does.

Let $$W_h$$ be the share of stratum $$h$$ in production and $$n_h$$ its number of cases. With correct as 1 and incorrect as 0, subtract the value for A from the value for B for each case. This is called the per-case difference. It is +1 when only B is correct, -1 when only A is correct, and 0 when both agree. Let $$s_h^2$$ be the variance of this difference in stratum $$h$$. $$V$$ is given by the following formula.

$$
V = \sum_h W_h^2 \, \frac{s_h^2}{n_h}
$$

In the formula, $$s_h^2$$ is the variance of the difference of a single case. Divided by the number of cases, $$s_h^2 / n_h$$ is the square of the standard error of the mean difference in stratum $$h$$. $$V$$ is this value multiplied by the square of the weight and summed over the strata.

The weight is squared because $$V$$ is the square of a standard error. Multiplying the stratum mean by the weight $$W_h$$ multiplies its standard error by $$W_h$$. The square is multiplied by $$W_h^2$$.

The standard error of the weighted difference is the square root of $$V$$.

$$
\mathrm{SE} = \sqrt{V}
$$

The variance $$s_h^2$$ is the sum of the part from case sampling, the part from the answer changing, and the part from the judgment changing (Miller, 2024). The subscripts are case, ans, and judge, in that order.

$$
s_h^2 = s_{h,\mathrm{case}}^2 + s_{h,\mathrm{ans}}^2 + s_{h,\mathrm{judge}}^2
$$

The overall $$V$$ splits in the same way. The shares in the figure are each term divided by $$V$$.

$$
V = V_{\mathrm{case}} + V_{\mathrm{ans}} + V_{\mathrm{judge}}, \qquad V_k = \sum_h W_h^2 \, \frac{s_{h,k}^2}{n_h}
$$

| Term | Cause | What it is computed from | Value | Share of $$V$$ |
| --- | --- | --- | --- | --- |
| $$V_{\mathrm{case}}$$ | Which cases were sampled | The variance of the five-run mean difference, minus one fifth of the run-to-run part | 0.7765 | 25% |
| $$V_{\mathrm{ans}}$$ | The answer changing | The rate at which correctness disagrees between the five runs, minus the judgment part | 1.4500 | 46% |
| $$V_{\mathrm{judge}}$$ | The judgment changing | The rate at which correctness flips when the same answer is judged again | 0.9075 | 29% |
| $$V$$ | Total | The sum of the other terms | 3.1340 | 100% |

The values are in squared points. The standard error is the square root of 3.1340, which is 1.77 points. The half-width of the 95% confidence interval is 1.96 times that, ±3.5 points. Step 1 shows how to compute $$s_h^2$$, and step 2 shows how to compute the breakdown.

Selection bias is not included in the width of the interval. The interval is the width for the case where only one B was tried.

## Steps to measure and reduce the width

The figure shows the steps for building the breakdown and then using it.

<figure>
  <img src="{{ '/assets/img/accuracy-difference-flow-en.svg' | relative_url }}" alt="Steps to measure and reduce the width of the difference. Step 1 compares in pairs on the same cases and gets the overall width. Step 2 runs several times with no change and splits the width by cause. Step 3 compares the averages of several runs and reduces the run-to-run part. Step 4 sizes the set by the detectable difference and reduces the case-sampling part. Step 5 rechecks on unseen cases and removes the bias that is outside the interval">
  <figcaption>Steps 1 and 2 measure the width, steps 3 and 4 reduce it, and step 5 removes the bias. The right side shows the numbers in this article's example.</figcaption>
</figure>

Steps 1 and 2 build the breakdown figure. Steps 3 and 4 reduce the parts of the breakdown, starting from the largest. Step 5 deals with the bias placed outside the frame in the breakdown figure. The sections below follow the numbers in the figure.

## 1. Compare in pairs on the same cases

First, get the overall width. It corresponds to the top bar in the breakdown figure.

The standard error of the difference can be computed with an unpaired calculation or a paired calculation.

| Calculation | How A and B are treated | Variance of the difference |
| --- | --- | --- |
| Unpaired calculation | As if they were measured on different cases. The correspondence between cases is not used | Add the variance of A and the variance of B |
| Paired calculation | The result of A and the result of B on the same case are treated as a pair | For each case, subtract the correctness under A from the correctness under B, and use the variance of that difference |

A and B are measured on the same 400 cases, so the paired calculation is used. For each case, put the correctness under A next to the correctness under B.

| Stratum | Share | Both correct | Incorrect to correct | Correct to incorrect | Both incorrect |
| --- | --- | --- | --- | --- | --- |
| How-to | 50% | 83 | 4 | 3 | 10 |
| Account | 35% | 76 | 6 | 4 | 14 |
| Cancellation | 10% | 55 | 8 | 5 | 32 |
| Billing | 5% | 44 | 9 | 6 | 41 |
| Total | | 258 | 27 | 18 | 97 |

Only the 45 cases whose correctness flipped decide the difference. For the 258 cases that are correct under both and the 97 that are incorrect under both, the per-case difference is 0. They count toward the number of cases, but they enter both the mean and the variance of the difference as 0.

In stratum $$h$$, let $$b_h$$ be the number of cases that went from incorrect to correct and $$c_h$$ the number that went from correct to incorrect. The per-case difference is +1 for incorrect to correct, -1 for correct to incorrect, and 0 otherwise. The mean difference $$d_h$$ and the variance $$s_h^2$$ of each stratum are given by the following formulas. The variance is the mean of the squares minus the square of the mean<sup id="note-ref-1"><a href="#note-1">1</a></sup>.

$$
d_h = \frac{b_h - c_h}{n_h}, \qquad s_h^2 = \frac{b_h + c_h}{n_h} - d_h^2
$$

The weighted difference $$d$$, the squared standard error $$V$$, the standard error, and the 95% confidence interval are given by the following formulas.

$$
d = \sum_h W_h \, d_h, \qquad V = \sum_h W_h^2 \, \frac{s_h^2}{n_h}, \qquad \mathrm{SE} = \sqrt{V}, \qquad d \pm 1.96 \, \mathrm{SE}
$$

| Stratum | $$W_h$$ | $$n_h$$ | $$b_h$$ | $$c_h$$ | $$d_h$$ | $$s_h^2$$ | $$W_h^2 \, s_h^2 / n_h$$ (squared points) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| How-to | 0.50 | 100 | 4 | 3 | +1 point | 0.0699 | 1.7475 |
| Account | 0.35 | 100 | 6 | 4 | +2 points | 0.0996 | 1.2201 |
| Cancellation | 0.10 | 100 | 8 | 5 | +3 points | 0.1291 | 0.1291 |
| Billing | 0.05 | 100 | 9 | 6 | +3 points | 0.1491 | 0.0373 |
| Total | | 400 | | | 1.65 points | | 3.1340 |

The weighted difference is 1.65 points. $$V$$ is 3.1340, and the standard error is its square root, 1.77 points. The 95% confidence interval is 1.65 ± 1.96 × 1.77, which runs from -1.8 to +5.1 points. It includes 0, so at this point it is not possible to say that accuracy went up or that it went down.

The width of this interval contains not only the part from case sampling but also the part from run-to-run variation. The correctness of each case was observed in a single run. A comparison with one run each cannot separate the two. Separating them takes the next step.

With the unpaired calculation, the interval is even wider<sup id="note-ref-2"><a href="#note-2">2</a></sup>.

| Calculation | Standard error of the difference | 95% confidence interval |
| --- | --- | --- |
| Unpaired calculation | 3.19 points | -4.6 to +7.9 points |
| Paired calculation | 1.77 points | -1.8 to +5.1 points |

Pairing narrows the interval because the difficulty of a case is shared between A and B. A hard question tends to be wrong under both A and B, and an easy one tends to be right under both. Comparing on the same cases removes this shared part from the difference. Miller (2024) recommends analyzing paired differences when two models are compared on the same questions.

For an evaluation set with no strata, sampled at random from the whole, McNemar's test can be used. It is computed from the flipped counts $$b$$ and $$c$$ alone. It is the standard test for comparing two classifiers on paired data (Card et al., 2020).

In an evaluation set where questions from the same customer come in groups, treating the cases as independent makes the interval narrower than it really is. The article on sampling design covers how to handle the data by customer.

## 2. Run several times with no change

Not all of the 45 cases that flipped in step 1 flipped because of reranking. Correctness also flips from run-to-run variation. Measure how much it flips, and split the width from step 1 by cause. First, run A once more with nothing changed.

| Stratum | Incorrect to correct | Correct to incorrect |
| --- | --- | --- |
| How-to | 3 | 2 |
| Account | 4 | 4 |
| Cancellation | 5 | 5 |
| Billing | 5 | 6 |
| Total | 17 | 17 |

Nothing was changed, yet correctness flipped in 34 of the 400 cases. Accuracy went from 79.5% to 79.95%. The number that flipped between A and B was 45, which is not far from these 34.

The flips include a part where the answer changed and a part where the judgment changed. Judge the same answers again, without regenerating them. In this example, correctness flipped in 12 cases. If the judgment part is large, fix the judgment criteria and the judgment prompt first, following the procedure in [the article on label design](/blog/en/label-design/).

This check corresponds to the A/A test described in [the article on A/B test design](/blog/en/experiment-design/). It compares the same thing with itself to learn in advance how large a difference appears.

Lowering the temperature to reduce run-to-run variation during measurement is not recommended. Miller (2024) does not recommend it either. Accuracy at a lowered setting is a different value from accuracy at the production setting. Measure with the same settings as production.

### Run five times each and compute the breakdown

A single rerun gives only a rough breakdown. Only 5 to 11 cases flip per stratum, so the error in the rate is large. B also does not necessarily vary as much as A. So run A and B five times each with nothing changed. Step 3 uses these five runs as they are.

Write the difference of case $$i$$ as $$D$$. Its variance splits as in the following formula.

$$
\mathrm{Var}(D) = \mathrm{Var}\big(\mathrm{E}[D \mid i]\big) + \mathrm{E}\big[\mathrm{Var}(D \mid i)\big]
$$

The first term comes from the mean difference over repeated runs being different from case to case. This is the part from case sampling. The second term comes from the difference changing between runs for the same case.

The second term is computed from the rate at which correctness disagrees between runs. Let $$p_i$$ be the probability that case $$i$$ is correct in a single run of A. The variance of correctness in a single run is $$p_i(1 - p_i)$$. The probability that correctness disagrees between two runs is $$2 p_i (1 - p_i)$$, which is twice the variance.

There are 10 ways to pick two runs out of five. For each case, compute the share of the 10 pairs in which correctness disagrees, and average it over the stratum. Let this value be $$r_h^A$$ for A and $$r_h^B$$ for B. The variance from the correctness of A changing between runs is $$r_h^A / 2$$, and for B it is $$r_h^B / 2$$<sup id="note-ref-3"><a href="#note-3">3</a></sup>. The difference contains the variation of both A and B. The runs of A and B are independent, so the variances add.

The judgment part is computed in the same way. Let $$q$$ be the probability that the same answer is judged correct. The variance of the judgment is $$q(1 - q)$$. The probability that two judgments disagree is $$2q(1 - q)$$. Judge every answer from the five runs once more. Let the rate at which correctness flips be $$j_h^A$$ for A and $$j_h^B$$ for B.

$$
r_h = \frac{r_h^A + r_h^B}{2}, \qquad j_h = \frac{j_h^A + j_h^B}{2}
$$

This $$r_h$$ is the part of the variance of the difference that comes from run-to-run variation. $$j_h$$ is the part of it that comes from the judgment changing.

The part from case sampling is computed from the five-run averages. For each case, subtract the share of runs in which A was correct from the share in which B was correct. Let $$t_h^2$$ be the variance of this value in stratum $$h$$. Because it is an average of five runs, the run-to-run part inside $$t_h^2$$ is one fifth of its original size. What remains after subtracting that is the part from case sampling<sup id="note-ref-4"><a href="#note-4">4</a></sup>.

$$
s_{h,\mathrm{judge}}^2 = j_h, \qquad s_{h,\mathrm{ans}}^2 = r_h - j_h, \qquad s_{h,\mathrm{case}}^2 = t_h^2 - \frac{r_h}{5}
$$

The measured results are shown as counts. For each case, the five results are all the same, split 4 to 1, or split 3 to 2. The share of disagreeing pairs is 0, 0.4, and 0.6, in that order.

| Stratum | Configuration | All the same | Split 4 to 1 | Split 3 to 2 | Disagreeing pairs |
| --- | --- | --- | --- | --- | --- |
| How-to | A | 88 | 10 | 2 | 0.052 |
| How-to | B | 89 | 9 | 2 | 0.048 |
| Account | A | 81 | 16 | 3 | 0.082 |
| Account | B | 82 | 15 | 3 | 0.078 |
| Cancellation | A | 77 | 20 | 3 | 0.098 |
| Cancellation | B | 76 | 21 | 3 | 0.102 |
| Billing | A | 75 | 21 | 4 | 0.108 |
| Billing | B | 74 | 22 | 4 | 0.112 |

The rightmost column, the share of disagreeing pairs, is $$r_h^A$$ and $$r_h^B$$. For A in How-to, it is (10 × 0.4 + 2 × 0.6) / 100 = 0.052. It is close to the 5 of 100 cases that flipped when A was run only once more.

For the judgment, the 500 answers of each stratum and configuration, five runs of 100 cases, were judged once more.

| Stratum | Configuration | Answers whose correctness flipped | Share of the 500 answers |
| --- | --- | --- | --- |
| How-to | A | 11 | 0.022 |
| How-to | B | 9 | 0.018 |
| Account | A | 14 | 0.028 |
| Account | B | 16 | 0.032 |
| Cancellation | A | 16 | 0.032 |
| Cancellation | B | 14 | 0.028 |
| Billing | A | 19 | 0.038 |
| Billing | B | 21 | 0.042 |

The rightmost column is $$j_h^A$$ and $$j_h^B$$. For A in How-to, it is 11 / 500 = 0.022. The values of $$r_h$$ and $$j_h$$, averaged over A and B, and the variance $$t_h^2$$ of the difference in five-run averages are as follows.

| Stratum | $$r_h$$ | $$j_h$$ | $$t_h^2$$ |
| --- | --- | --- | --- |
| How-to | 0.05 | 0.02 | 0.0299 |
| Account | 0.08 | 0.03 | 0.0356 |
| Cancellation | 0.10 | 0.03 | 0.0491 |
| Billing | 0.11 | 0.04 | 0.0611 |

Applying the formulas gives the following breakdown for each stratum.

| Stratum | $$W_h$$ | $$s_{h,\mathrm{case}}^2$$ | $$s_{h,\mathrm{ans}}^2$$ | $$s_{h,\mathrm{judge}}^2$$ | Total |
| --- | --- | --- | --- | --- | --- |
| How-to | 0.50 | 0.0199 | 0.03 | 0.02 | 0.0699 |
| Account | 0.35 | 0.0196 | 0.05 | 0.03 | 0.0996 |
| Cancellation | 0.10 | 0.0291 | 0.07 | 0.03 | 0.1291 |
| Billing | 0.05 | 0.0391 | 0.07 | 0.04 | 0.1491 |

The total corresponds to the variance of the per-case difference when each configuration is run once. In this example, the numbers were set so that it matches $$s_h^2$$ from step 1. With real data, the value from step 1 comes from a single run, so the two differ slightly. Use the total computed from the five runs for the breakdown.

Multiplying the value for each stratum by $$W_h^2 / n_h$$ and summing gives the breakdown of $$V$$. $$W_h^2$$ is 0.25, 0.1225, 0.01, and 0.0025, in order from How-to. $$n_h$$ is 100 for every stratum.

$$
V_{\mathrm{judge}} = \sum_h W_h^2 \, \frac{j_h}{n_h} = \frac{0.25 \times 0.02 + 0.1225 \times 0.03 + 0.01 \times 0.03 + 0.0025 \times 0.04}{100} = 0.9075 \times 10^{-4}
$$

$$
V_{\mathrm{ans}} = \sum_h W_h^2 \, \frac{r_h - j_h}{n_h} = \frac{0.25 \times 0.03 + 0.1225 \times 0.05 + 0.01 \times 0.07 + 0.0025 \times 0.07}{100} = 1.4500 \times 10^{-4}
$$

$$
V_{\mathrm{case}} = \sum_h W_h^2 \, \frac{t_h^2 - r_h / 5}{n_h} = \frac{0.25 \times 0.0199 + 0.1225 \times 0.0196 + 0.01 \times 0.0291 + 0.0025 \times 0.0391}{100} = 0.7765 \times 10^{-4}
$$

In squared points, these are 0.9075, 1.4500, and 0.7765, in that order. Their sum, $$V$$, is 3.1340. Divided by $$V$$, they are 29%, 46%, and 25%, in that order.

The run-to-run part, answer and judgment together, is 75%. It is the largest part of the breakdown, so the next step reduces it first.

## 3. Compare the averages of several runs

Reduce the run-to-run part, which makes up 75% of the breakdown. This part shrinks when several runs are averaged. Use the five runs from step 2 as they are. For each case, compute the share of the five runs that were correct, and subtract the share for A from the share for B.

| Stratum | Share in production | Mean difference | Variance of the difference $$t_h^2$$ |
| --- | --- | --- | --- |
| How-to | 50% | +0.8 points | 0.0299 |
| Account | 35% | +1.6 points | 0.0356 |
| Cancellation | 10% | +3.0 points | 0.0491 |
| Billing | 5% | +2.8 points | 0.0611 |

For the five-run average, $$V$$ is computed by replacing $$s_h^2$$ with $$t_h^2$$ in the formula from step 1. The weighted difference is 1.40 points, $$V$$ is 1.2480, and the standard error is 1.12 points. The 95% confidence interval runs from -0.8 to +3.6 points. The half-width narrowed from ±3.5 points with one run each to ±2.2 points. The interval still includes 0.

More runs do not bring the width close to 0. As the lower part of the figure in "What is mixed into a difference" shows, more runs shrink only the run-to-run part. Averaging $$K$$ runs each divides this part by $$K$$. The part from case sampling stays as it is.

$$
V(K) = V_{\mathrm{case}} + \frac{V_{\mathrm{ans}} + V_{\mathrm{judge}}}{K}
$$

With five runs each, this is 0.7765 + 2.3575 / 5 = 1.2480, which matches the variance computed from the table above.

| Number of runs | $$V(K)$$ | Standard error of the difference | Half-width of the 95% interval |
| --- | --- | --- | --- |
| 1 run each | 3.1340 | 1.77 points | ±3.5 points |
| 5 runs each | 1.2480 | 1.12 points | ±2.2 points |
| 20 runs each | 0.8944 | 0.95 points | ±1.9 points |
| The floor as runs keep increasing | 0.7765 | 0.88 points | ±1.7 points |

Going from 1 run to 5 takes the half-width from ±3.5 points to ±2.2 points. Going from 5 runs to 20 takes it only to ±1.9 points.

Another option is to repeat only the judgment. It is cheaper than regenerating the answers, but it shrinks only the judgment part. In this example, judging each answer from a single run five times gives a $$V$$ of 0.7765 + 1.4500 + 0.9075 / 5 = 2.4080. The standard error is 1.55 points, and the half-width goes only from ±3.5 points to ±3.0 points.

What remains after adding runs is the part from case sampling. This part shrinks only with more cases.

## 4. Size the set by detectable difference

Reduce the part from case sampling that remained after step 3. The number of cases to grow to is decided from the detectable difference.

An interval that includes 0 does not necessarily mean there is no effect. There may be too few cases to see an effect that exists. The detectable difference shows how large a difference can be seen.

With a significance level of 5% (two-sided) and power of 80%, the detectable difference is about 2.8 times the standard error. These are the same conditions used to calculate the minimum detectable effect in the article on A/B test design. Let $$n$$ be the total number of cases. If the same number of cases is sampled from each stratum, the variance is inversely proportional to the number of cases. The detectable difference $$\delta$$ is given by the following formula.

$$
\delta \approx (1.96 + 0.84) \times \sqrt{\frac{400}{n} \, V(K)}
$$

| Number of cases | 1 run each | 5 runs each | 20 runs each |
| --- | --- | --- | --- |
| 400 cases | 5.0 points | 3.1 points | 2.6 points |
| 800 cases | 3.5 points | 2.2 points | 1.9 points |
| 1,600 cases | 2.5 points | 1.6 points | 1.3 points |

Running 400 cases five times each can detect a difference larger than 3.1 points. With 400 cases, no number of runs brings this below 2.8 × 0.88 = 2.5 points, because the part from case sampling remains. Detecting a difference of 1.5 points takes about 1,700 cases at five runs each.

For the same total number of runs, adding cases lowers the detectable difference more than adding runs. Running 400 cases 20 times each gives 2.6 points, and running 1,600 cases five times each gives 1.6 points. Adding cases, however, takes the effort of preparing the basis for the correct answers.

It has been pointed out for natural language processing before LLMs as well that many experiments use evaluation sets too small to detect differences of the size that gets reported (Card et al., 2020).

### What can still be read when cases cannot be added

Cases often cannot be added right away. A 1.5-point difference in overall accuracy cannot be read from 400 cases. The following can still be read.

A difference narrowed to the target of the fix can be read. Sample 50 new questions from the production logs on topics where retrieval failures were common. A was correct on 12 and B on 33. Incorrect to correct was 23 cases, and correct to incorrect was 2. The difference is +42 points, and the 95% confidence interval runs from +26 to +58 points. The difference is large, so 50 cases are enough to read it. What this number shows is that the fix worked on its target. It does not show how much production accuracy will rise.

That accuracy has not dropped by much can also be read. With five runs each, the lower end of the interval is -0.8 points. It is not possible to say that accuracy went up, but it is possible to say that any drop is at most 0.8 points.

## 5. Recheck on unseen cases

Last, deal with the bias that is not included in the width of the interval. It is the one placed outside the frame in the breakdown figure.

Everything so far assumed that only one B was tried. In practice, many prompts and settings are tried, and the one with the highest accuracy is picked. Picking selects the one that came out well by chance.

Suppose 20 changes with no effect are tried, with one run each. For the accuracy of a single configuration, the variance from run-to-run variation is half that of the difference, $$(V_{\mathrm{ans}} + V_{\mathrm{judge}}) / 2 = 1.18$$. The standard deviation is its square root, 1.09 points. The maximum of 20 values from a standard normal distribution is about 1.87 on average. The highest accuracy among the 20 comes out about 1.09 × 1.87 = 2.0 points higher on average. Even with no effect, a "configuration that gained 2 points" is found.

On top of this comes the part from fitting too closely to the cases that were read. Prompts are fixed while reading the incorrect cases.

The remedy is to recheck, after picking, on cases that were not used for picking. Measure the configuration picked on the 400 development cases on the release-decision set. Apply the reading in steps 1 to 4 to the difference there.

The same thing happens to the release-decision set if it is used many times. Repeatedly fixing while looking at the numbers on that set makes the fixes fit that set as well. As the article on sampling design says, limit how often the release-decision set is used, and resample it periodically.

## What can be reported after reading the difference

> Adding reranking took accuracy on the 400 development cases from 79.5% to 81.15%. Compared in pairs on the same cases, the 95% confidence interval of the difference runs from -1.8 to +5.1 points, so it is not possible to say that accuracy went up. Rerunning with nothing changed flips the correctness of 34 of the 400 cases. 75% of the variance of the difference comes from this run-to-run variation. Running five times each and comparing the averages gave a difference of 1.40 points and an interval from -0.8 to +3.6 points. The difference detectable with 400 cases and five runs is 3.1 points, and confirming a 1.5-point difference takes about 1,700 cases. On 50 cases about topics where retrieval failures were common, correct answers rose from 12 to 33, so the fix works on its target. Any drop in overall accuracy is at most 0.8 points.

---

<span id="note-1"></span>1\. In the How-to stratum, the differences of the 100 cases are +1 for 4 cases, -1 for 3 cases, and 0 for 93 cases, and the mean is 0.01. The variance is the mean of the squared distance of each value from the mean.

| Value | Cases | Distance from the mean | Its square |
| --- | --- | --- | --- |
| +1 | 4 | 0.99 | 0.9801 |
| -1 | 3 | -1.01 | 1.0201 |
| 0 | 93 | -0.01 | 0.0001 |

Computed by the definition, it is (4 × 0.9801 + 3 × 1.0201 + 93 × 0.0001) / 100 = 0.0699. The same value comes from subtracting the square of the mean from the mean of the squares. Both +1 and -1 become 1 when squared, so the mean of the squares is the share of cases whose correctness flipped, 7 / 100 = 0.07. The square of the mean is 0.0001, and subtracting it gives 0.0699. The square of the mean is small, so $$s_h^2$$ is almost the same as the share of flipped cases. <a href="#note-ref-1">↩</a>

<span id="note-2"></span>2\. The 3.19 points comes from the same results on the 400 cases, computed with the unpaired calculation. It is not a separate measurement on different cases.

Let $$p_{A,h}$$ and $$p_{B,h}$$ be the accuracy of A and of B in stratum $$h$$. In the first table of step 1, the correct answers of A are the sum of "Both correct" and "Correct to incorrect". The correct answers of B are the sum of "Both correct" and "Incorrect to correct".

In the unpaired calculation, the per-case variance of the difference is taken to be the sum of the variance of A and the variance of B. The variance of a value that is 1 for correct and 0 for incorrect is $$p(1-p)$$, where $$p$$ is the accuracy. $$V$$ is given by the following formula.

$$
V = \sum_h W_h^2 \, \frac{p_{A,h}(1 - p_{A,h}) + p_{B,h}(1 - p_{B,h})}{n_h}
$$

| Stratum | $$W_h$$ | $$n_h$$ | $$p_{A,h}$$ | $$p_{B,h}$$ | Variance sum | $$W_h^2$$ × variance sum / $$n_h$$ |
| --- | --- | --- | --- | --- | --- | --- |
| How-to | 0.50 | 100 | 0.86 | 0.87 | 0.2335 | 5.8375 |
| Account | 0.35 | 100 | 0.80 | 0.82 | 0.3076 | 3.7681 |
| Cancellation | 0.10 | 100 | 0.60 | 0.63 | 0.4731 | 0.4731 |
| Billing | 0.05 | 100 | 0.50 | 0.53 | 0.4991 | 0.1248 |
| Total | | 400 | | | | 10.2035 |

The variance sum is the variance of A plus the variance of B. The rightmost column is in squared points. Adding it up, $$V$$ is 10.2035. The standard error is its square root, 3.19 points. The 95% confidence interval is 1.65 ± 1.96 × 3.19, which runs from -4.6 to +7.9 points. <a href="#note-ref-2">↩</a>

<span id="note-3"></span>3\. The share of disagreeing pairs is counted for each case as follows. Take a case that was correct in four of the five runs and incorrect in one. Of the 10 ways to pick two runs, correctness disagrees in the 4 that pair the incorrect run with one of the four correct runs. The share is 4 / 10 = 0.4. For a case that was correct in all five runs, the share is 0.

Half of this 0.4, which is 0.2, is the estimate of the variance for this case. The share is divided by 2 because there are two ways to disagree: correct then incorrect, and incorrect then correct. The table shows two runs of a case that is correct with probability $$p$$ in a single run.

| First run | Second run | Probability | Correctness |
| --- | --- | --- | --- |
| Correct | Correct | $$p \times p$$ | Same |
| Correct | Incorrect | $$p \times (1-p)$$ | Disagrees |
| Incorrect | Correct | $$(1-p) \times p$$ | Disagrees |
| Incorrect | Incorrect | $$(1-p) \times (1-p)$$ | Same |

Each of the two ways to disagree has the same probability as the variance formula $$p(1-p)$$. The probability of disagreement is their sum, $$2p(1-p)$$, which is twice the variance. The 0.4 counted from the five runs is an estimate of this probability, so dividing it by 2 gives an estimate of the variance. The unbiased sample variance of the five results is also 0.2. <a href="#note-ref-3">↩</a>

<span id="note-4"></span>4\. For a case that A answered correctly in four of five runs and B in all five, the value is 1.0 - 0.8 = +0.2. This +0.2 does not necessarily mean that B is really better. A may simply have missed once by chance. Besides the case-to-case differences, $$t_h^2$$ still contains this run-to-run variation.

What is left is one fifth of $$r_h$$, the value for one run each. Averaging five independent measurements divides the variance by five, in the same way that the squared standard error is the variance divided by the number of cases. In the How-to stratum, 0.05 / 5 = 0.01 is left. Subtracting it from the 0.0299 of $$t_h^2$$ gives 0.0199, the part from case sampling.

| Number of runs | Part from case sampling | Part from run-to-run variation | Total |
| --- | --- | --- | --- |
| 1 run each | 0.0199 | 0.05 | 0.0699 |
| Average of 5 runs each | 0.0199 | 0.01 | 0.0299 |
| The floor as runs keep increasing | 0.0199 | 0 | 0.0199 |

The total for one run each is $$s_h^2$$ from step 1, and the total for five runs each is $$t_h^2$$. Adding runs shrinks only the part from run-to-run variation. <a href="#note-ref-4">↩</a>

## References

- Card, D., Henderson, P., Khandelwal, U., Jia, R., Mahowald, K., & Jurafsky, D. (2020). With Little Power Comes Great Responsibility. *EMNLP 2020*, 9263-9274.
- McNemar, Q. (1947). Note on the Sampling Error of the Difference Between Correlated Proportions or Percentages. *Psychometrika*, 12(2), 153-157.
- Miller, E. (2024). Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations. *arXiv:2411.00640*.
