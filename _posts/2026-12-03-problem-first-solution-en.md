---
layout: post
title: "The Trap of Solution-Driven Problem Solving: What Happens When You Build Without Breaking Your KPI Down by Cause"
description: "When work starts from a solution, development often goes ahead without an estimate of how far the KPI can move, and the business result falls short. Using invoice processing in an accounting team as the example, this article goes through how to break down the KPI by cause, identify the problem, estimate and compare the effect of each candidate solution, and then choose which one to adopt."
date: 2026-12-03 12:00:00
lang: en
ref: problem-first-solution
permalink: /en/problem-first-solution/
translation: /ja/problem-first-solution/
translation_label: "日本語"
---

Projects sometimes start from a solution: "Can we do something with an LLM?" or "We want to bring in a state-of-the-art AI agent." Even when a project starts from a KPI it wants to improve, work sometimes starts from whatever measure is at hand, without checking why the KPI is not moving. The starting points differ, but in both cases development goes ahead without knowing whether the problem being solved is large enough, or whether it exists at all. Call this way of working solution-driven problem solving.

The more complex the problem, the more likely this way of working is to fail. When several causes drive the KPI and their shares are hard to pin down, the risk of failure becomes extremely high.

This article shows the outcome with two examples, then goes through a way of working that starts from the problem. Break down the KPI by cause and identify the problem first, estimate how far the KPI will move if that problem is solved, and only then think about solutions. The examples come from invoice processing in an accounting team.

## Example 1: the problem being solved was small

The first example is a case where the KPI and the target were decided, and the measures were chosen without checking the causes.

An accounting team reads invoices from vendors with an LLM and registers them in the accounting system. A clerk checks each reading result and corrects it when something is wrong. The share of results that get corrected, the correction rate, was 30%, and the target was 15%. The numbers are made up for illustration.

The team assumed that many corrections meant low reading accuracy. It switched models, revised the prompt, and raised accuracy on the evaluation set from 92% to 96%. Three months later the correction rate was still 28%.

Nobody had counted why clerks made corrections. The system keeps only the values before and after a correction, not the reason. When the team read 200 results corrected before the improvement work began, together with the clerks, and sorted them, the breakdown was as follows.

| Cause of correction | Example | Share of corrections | Part of the correction rate |
| --- | --- | --- | --- |
| Mismatch with the vendor master | The invoice says "Yamada Trading Co., Ltd." and the internal record says "Yamada Trading" | 40% | 12pt |
| Errors or omissions in the invoice itself | The total does not add up, or the invoice number is missing | 20% | 6pt |
| Model reading errors | An "8" read as a "3" | 15% | 4.5pt |
| Applying internal rules | The clerk re-enters the account or the tax category | 15% | 4.5pt |
| Could not be determined | The reason cannot be told from the record | 10% | 3pt |

<figure>
<svg viewBox="0 0 720 196" role="img" aria-label="Breakdown of causes for 200 corrected results" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="250" y="31" text-anchor="end" font-size="13" fill="#1c1c1c">Mismatch with the vendor master</text><rect x="262" y="14" width="360" height="24" fill="#9a9a9a"/><text x="632" y="31" font-size="13" fill="#1c1c1c">40%</text><text x="250" y="67" text-anchor="end" font-size="13" fill="#1c1c1c">Errors in the invoice itself</text><rect x="262" y="50" width="180" height="24" fill="#9a9a9a"/><text x="452" y="67" font-size="13" fill="#1c1c1c">20%</text><text x="250" y="103" text-anchor="end" font-size="13" fill="#1c1c1c">Model reading errors</text><rect x="262" y="86" width="135" height="24" fill="#1c1c1c"/><text x="407" y="103" font-size="13" fill="#1c1c1c">15%</text><text x="250" y="139" text-anchor="end" font-size="13" fill="#1c1c1c">Applying internal rules</text><rect x="262" y="122" width="135" height="24" fill="#9a9a9a"/><text x="407" y="139" font-size="13" fill="#1c1c1c">15%</text><text x="250" y="175" text-anchor="end" font-size="13" fill="#1c1c1c">Could not be determined</text><rect x="262" y="158" width="90" height="24" fill="#9a9a9a"/><text x="362" y="175" font-size="13" fill="#1c1c1c">10%</text></svg>
<figcaption>Breakdown of causes for 200 corrected results. Black marks the cause the first project was aimed at.</figcaption>
</figure>

Model reading errors were 15% of corrections, which is only 4.5pt of the correction rate. Removing all of them would bring the rate down to 25.5% at best.

The largest cause was a mismatch with the vendor master, the list of vendors registered internally. The company name was read correctly, but it was written differently from the registered one, so the clerk reselected it. Causes other than reading errors do not go down when reading accuracy goes up.

The breakdown stayed unknown partly because sorting takes effort. Some cases have overlapping causes, some are sorted differently depending on who reads them, and 10% could not be determined. While sorting was put off, measures kept being added without the causes being checked.

## Example 2: the problem being solved did not exist

Sometimes the problem is not small but absent. The same accounting team built a tool to prevent duplicate payment of invoices. The numbers here are made up as well.

A vendor sometimes sends the same invoice twice, for example by both email and post, or as a resend. Processing both means paying the same amount twice. A duplicate payment had actually happened a few years earlier, and everyone on the team remembered it. When the team was looking for the next use of the LLM after invoice reading, preventing duplicate payments came up as a candidate. So the team built an LLM tool that compares registered invoices with each other before payment and raises a warning when it finds the same one twice. In the PoC, it found 95% of the duplicates deliberately mixed into past data.

After launch, the tool did not raise a single warning in a month.

It turned out that a later update to the accounting system had made it prevent duplicates. The same invoice number from the same vendor is rejected at registration. Duplicates were never registered in the first place, so the invoices the tool compared did not contain any. A rejected invoice leaves no record, so nobody could see how many duplicate payments were being prevented.

An oversight like this happens without anyone being careless. The update to the accounting system was handled by the IT department, and the accounting side had not been told about the duplicate check. In the planning meetings, the time went to discussing the means: how to detect duplicates and whether accuracy was sufficient. That duplicate payments were still happening was something everyone took for granted, and nobody was assigned to check it.

Counting how many duplicate payments had actually happened in the past year would have shown the answer was zero. What the PoC checked was whether the tool can find duplicates, not whether duplicates were getting through in production.

## What solution-first work has in common

The two examples have one thing in common: the measure was chosen first, and the size of the problem was learned afterwards. Work done this way tends not to produce results. A RAND study (Ryseff et al., 2024) interviewed 65 people with experience in AI projects and sorted out the causes of failure. The most common cause was that the project went ahead with the problem misunderstood or poorly communicated. Another cause on the list is that attention goes to using the latest technology more than to solving a real problem for users.

<figure>
<svg viewBox="0 0 720 200" role="img" aria-label="Solution-first and problem-first compared" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="10" y="28" font-size="14" font-weight="600" fill="#1c1c1c">Solution-first</text><rect x="10" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="90" y="68" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Pick a solution</text><line x1="173" y1="63" x2="182" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M181 59 L187 63 L181 67 Z" fill="#1c1c1c"/><rect x="190" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="270" y="68" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Find a place to use it</text><line x1="353" y1="63" x2="362" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M361 59 L367 63 L361 67 Z" fill="#1c1c1c"/><rect x="370" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="450" y="68" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Build it</text><line x1="533" y1="63" x2="542" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M541 59 L547 63 L541 67 Z" fill="#1c1c1c"/><rect x="550" y="40" width="160" height="46" fill="none" stroke="#636363" stroke-width="1" stroke-dasharray="4 3"/><text x="630" y="68" text-anchor="middle" font-size="12.5" fill="#636363">No business result</text><text x="10" y="128" font-size="14" font-weight="600" fill="#1c1c1c">Problem-first</text><rect x="10" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="90" y="168" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Identify the problem</text><line x1="173" y1="163" x2="182" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M181 159 L187 163 L181 167 Z" fill="#1c1c1c"/><rect x="190" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="270" y="168" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Define the KPI change</text><line x1="353" y1="163" x2="362" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M361 159 L367 163 L361 167 Z" fill="#1c1c1c"/><rect x="370" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="450" y="168" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Choose a solution</text><line x1="533" y1="163" x2="542" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M541 159 L547 163 L541 167 Z" fill="#1c1c1c"/><rect x="550" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="630" y="168" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Build, then compare</text></svg>
<figcaption>Solution-first and problem-first compared. In problem-first work, the problem to solve and how far the KPI will move are settled before any solution is considered.</figcaption>
</figure>

Solution-first work has three problems.

### The problem is looked for afterwards

When the solution is fixed first, the discussion starts from "where can we use this?" What gets chosen is a place where the solution does well, which is not necessarily a place with a large effect on the KPI.

In the second example, the target was chosen because detecting duplicates was something an LLM could do. How many duplicate payments were actually happening was looked into for the first time after launch.

### Feasibility gets checked before the size of the problem

Validation in solution-first work starts from "can we build it?" and "is it accurate enough?" When a proof of concept shows high accuracy, the project looks like it is going well. The 96% accuracy in the first example and the 95% detection rate in the second were both numbers showing that the solution works.

A proof of concept checks whether the solution works. It does not check what share of the KPI the problem accounts for. When the proof of concept goes well, development simply starts. The project reaches launch without anyone having measured the size of the problem.

### There is no basis for stopping

Without an estimate made before starting, there is nothing to compare the outcome with. When the KPI does not move, it is impossible to tell whether the expectation was wrong or the solution just needs more work.

So the work continues on the assumption that higher accuracy will eventually pay off. In the first example, accuracy improvements went on for three months while the correction rate did not move. As the next section shows, when the problem is small, no amount of improvement in the solution moves the KPI.

## The size of the problem caps the effect

A problem is identified with numbers by breaking down the KPI by cause. "Reading accuracy is low" does not say how large it is. "15% of corrections are caused by model reading errors" does, and it fixes what share of the whole KPI the problem accounts for. That share is the size of the problem. Since it is 15% of a 30% correction rate, it is 4.5pt of the rate.

How much a solution improves the KPI can be estimated with the product below.

$$
\text{KPI improvement} = p \times s
$$

$$p$$ is the share of the whole KPI that the problem accounts for, and $$s$$ is the share of that problem the solution can remove. $$s$$ is at most 1, so the KPI improvement never exceeds $$p$$. Removing a problem that accounts for 5% of the whole improves the KPI by 5% at most. If the problem does not exist, $$p$$ is 0, and the improvement is 0 no matter how high $$s$$ is.

This has the same form as Amdahl's law in parallel computing. However much one part of a program is sped up, the overall speedup is capped by the share of time that part takes.

Making the solution better changes only $$s$$. $$p$$ is fixed the moment the problem is chosen, so it has to be measured before choosing.

Measuring $$p$$ requires both the problem and the KPI to be decided. In solution-first work, development tends to start with one of the two missing.

## The more complex the problem, the more surely starting from measures fails

When a problem has essentially one cause, starting from a measure does not go far wrong. $$p$$ is close to 1, and every measure points at the same cause.

When a problem has many causes, $$p$$ for each cause becomes small. The invoice example had five causes, and even the largest was 40%. With ten causes, the average is 10%. A measure chosen without knowing the breakdown works on only one or two of them. Whether it hits the largest cause is a matter of luck, and even when it does, only part of the KPI moves.

On top of that, the more causes a problem has, the harder the breakdown is to measure. More cases have overlapping causes, more cases are classified differently by different people, and more cannot be judged at all. Because measuring takes effort, it is put off, and in the meantime work starts from the measures that come to mind most easily. Those are measures for causes the technology at hand can deal with, which are not necessarily the large causes. In the invoice example, work started from reading accuracy because that was the cause that improving the model could deal with.

So the problems that most need a breakdown by cause are the ones where that breakdown is most often skipped. Going into a complex problem from the measures carries an extremely high risk of failure. The more complex the problem, the less the effort of measuring the breakdown first can be skipped.

## Redoing the invoice example from the breakdown of causes

Now redo the same case starting from the problem. Bringing the correction rate from 30% to 15% means removing 15pt. For each cause, multiply its part of the correction rate by the share that can be removed to estimate the effect.

| Cause | Part of the correction rate | Means | Assumed share removed | Estimated reduction |
| --- | --- | --- | --- | --- |
| Mismatch with the vendor master | 12pt | Match names while absorbing differences in how they are written | 80% | 9.6pt |
| Errors or omissions in the invoice itself | 6pt | Tell the vendors with frequent errors what format is required | 30% | 1.8pt |
| Applying internal rules | 4.5pt | Default to the account and tax category used last time for each vendor | 60% | 2.7pt |
| Model reading errors | 4.5pt | Improve the model and the prompt (already done) | 50% | 2.3pt |

The four together come to about 16pt, which brings the correction rate from 30% to about 14% and reaches the target. More than half of the reduction comes from matching against the master. Model improvement, which has already been done, accounts for a little over 2pt.

Errors in the invoice itself cannot be reduced on the reading side. Count only the part that goes down by working with vendors, and treat the rest as necessary checking, separate from the target.

The estimate depends on the assumptions. If the share removed is half of what was assumed, the correction rate stops at 22%. Before development, check the shares with a small trial, such as applying the matching logic to the 200 corrected results.

The breakdown of causes that this estimate rests on can be measured in these steps.

- Take about 200 corrected results at random. With 200, the share of each cause is known to within about ±7pt.
- Read them one by one with the clerks. Do not fix the categories in advance. Read about 50, then create them.
- Assign a case with overlapping causes to the cause that occurred first in the flow of processing.
- Have two people sort separately, and revise the category definitions where they disagree.
- Add a choice of reasons to the correction screen so that the reason is recorded from then on.

Avoid deciding the breakdown from the clerks' impressions alone. Corrections that stick in memory feel more frequent than they are.

## Steps for choosing a solution from the problem

To sum up the approach: break down the KPI by cause and identify the problem with numbers first, then define how far the KPI will move if that problem is solved. Solutions come after that: estimate the effect of each candidate and choose one that reaches the target.

The estimate is used again after the work is done. Comparing it with the outcome shows which assumption was wrong, and the next estimate gets better.

<figure>
<svg viewBox="0 0 720 168" role="img" aria-label="Flow for choosing a solution from the problem" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="70" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">1</text><rect x="6" y="40" width="128" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="70" y="63" text-anchor="middle" font-size="12" fill="#1c1c1c">Break down the KPI</text><text x="70" y="82" text-anchor="middle" font-size="12" fill="#1c1c1c">and find the problem</text><line x1="134" y1="68" x2="144" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M143 64 L150 68 L143 72 Z" fill="#1c1c1c"/><text x="214" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">2</text><rect x="150" y="40" width="128" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="214" y="63" text-anchor="middle" font-size="12" fill="#1c1c1c">Define how far</text><text x="214" y="82" text-anchor="middle" font-size="12" fill="#1c1c1c">the KPI will move</text><line x1="278" y1="68" x2="288" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M287 64 L294 68 L287 72 Z" fill="#1c1c1c"/><text x="350" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">3-4</text><rect x="294" y="40" width="112" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="350" y="63" text-anchor="middle" font-size="12" fill="#1c1c1c">List candidates,</text><text x="350" y="82" text-anchor="middle" font-size="12" fill="#1c1c1c">estimate impact</text><line x1="406" y1="68" x2="416" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M415 64 L422 68 L415 72 Z" fill="#1c1c1c"/><text x="474" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">5</text><polygon points="422,68 474,28 526,68 474,108" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="474" y="64" text-anchor="middle" font-size="12" fill="#1c1c1c">Meets the</text><text x="474" y="81" text-anchor="middle" font-size="12" fill="#1c1c1c">target?</text><line x1="526" y1="68" x2="554" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M553 64 L560 68 L553 72 Z" fill="#1c1c1c"/><text x="542" y="60" text-anchor="middle" font-size="12" fill="#636363">Yes</text><text x="637" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">6</text><rect x="560" y="40" width="154" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="637" y="63" text-anchor="middle" font-size="12" fill="#1c1c1c">Build, then compare</text><text x="637" y="82" text-anchor="middle" font-size="12" fill="#1c1c1c">estimate and result</text><path d="M474 108 L474 140 L70 140 L70 103" fill="none" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="4 3"/><path d="M66 104 L70 96 L74 104 Z" fill="#1c1c1c"/><text x="486" y="128" font-size="12" fill="#636363">No</text><text x="272" y="158" text-anchor="middle" font-size="12.5" fill="#636363">Do not build. Pick another problem.</text></svg>
<figcaption>Flow for choosing a solution from the problem. Numbers refer to the steps below. If the estimate does not reach the target, do not build, and pick another problem.</figcaption>
</figure>

1. Break down the KPI by cause and identify the problem with numbers. Measure the share of each cause with real data, not impressions.
2. Define which KPI will move, and how far, if that problem is solved. The share of the whole that the problem accounts for is the upper limit.
3. List candidate solutions for the problem you defined.
4. For each candidate, estimate the effect by multiplying by the share of the problem it can remove. Give that share as a range with an upper and a lower bound, not a single value.
5. Choose a candidate whose estimate justifies the target and the development cost. If none does, do not start building, and pick another problem.
6. After the work is done, compare the estimate with the outcome and carry the assumptions that were wrong into the next estimate.

## References

- Ryseff, J., De Bruhl, B. F., & Newberry, S. J. (2024). The Root Causes of Failure for Artificial Intelligence Projects and How They Can Succeed. *RAND Corporation*, RR-A2680-1.
- Amdahl, G. M. (1967). Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities. *AFIPS Spring Joint Computer Conference*.
