---
layout: post
title: "Size the Problem Before Choosing a Solution: Examples from KPI Improvement and Workload Reduction"
description: "When work starts from a solution, development often goes ahead without an estimate of how far the KPI can move, and the business result falls short. Using online KPI improvement and workload reduction as examples, this article goes through how to break down the KPI, identify the problem, and estimate the effect before choosing a solution."
date: 2026-12-03 12:00:00
lang: en
ref: problem-first-solution
permalink: /en/problem-first-solution/
translation: /ja/problem-first-solution/
translation_label: "日本語"
---

Projects sometimes start from a solution: "Can we do something with an LLM?" or "We want to bring in a state-of-the-art AI agent." In some cases the KPI to improve has not been decided. In others the KPI is decided, and building starts without a quantitative estimate of how far the solution can move it. Either way, development goes ahead without knowing whether the problem being solved is large enough, or whether it exists at all. If the problem is small, the finished solution does not deliver enough business result.

This article goes through a way of working that starts from the problem and leads to a business result. Break down the KPI and identify the problem first, define how far the KPI will move if that problem is solved, and only then think about solutions. Two examples, online KPI improvement and workload reduction, show how to measure the size of a problem and how to estimate the effect.

## Why solution-first work rarely pays off

Several studies report that work started from a solution tends not to produce results.

- A RAND study (Ryseff et al., 2024) interviewed 65 people with experience in AI projects and sorted out the causes of failure. The most common cause was that the project went ahead with the problem misunderstood or poorly communicated. Another cause on the list is that attention goes to using the latest technology more than to solving a real problem for users.
- According to a report from MIT's NANDA project (2025), 95% of generative AI pilots have not produced an effect large enough to show up in the P&L.
- Microsoft reports that of the ideas it evaluated with controlled experiments, fewer than one third improved the metric they were meant to improve.

The third number shows that the feeling of "this should work" before building is not reliable. Solution-first work starts with nothing more than that feeling.

<figure>
<svg viewBox="0 0 720 200" role="img" aria-label="Solution-first and problem-first compared" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="10" y="28" font-size="14" font-weight="600" fill="#1c1c1c">Solution-first</text><rect x="10" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="90" y="68" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Pick a solution</text><line x1="173" y1="63" x2="182" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M181 59 L187 63 L181 67 Z" fill="#1c1c1c"/><rect x="190" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="270" y="68" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Find a place to use it</text><line x1="353" y1="63" x2="362" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M361 59 L367 63 L361 67 Z" fill="#1c1c1c"/><rect x="370" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="450" y="68" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Build it</text><line x1="533" y1="63" x2="542" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M541 59 L547 63 L541 67 Z" fill="#1c1c1c"/><rect x="550" y="40" width="160" height="46" fill="none" stroke="#636363" stroke-width="1" stroke-dasharray="4 3"/><text x="630" y="68" text-anchor="middle" font-size="12.5" fill="#636363">No business result</text><text x="10" y="128" font-size="14" font-weight="600" fill="#1c1c1c">Problem-first</text><rect x="10" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="90" y="168" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Identify the problem</text><line x1="173" y1="163" x2="182" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M181 159 L187 163 L181 167 Z" fill="#1c1c1c"/><rect x="190" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="270" y="168" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Define the KPI change</text><line x1="353" y1="163" x2="362" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M361 159 L367 163 L361 167 Z" fill="#1c1c1c"/><rect x="370" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="450" y="168" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Choose a solution</text><line x1="533" y1="163" x2="542" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M541 159 L547 163 L541 167 Z" fill="#1c1c1c"/><rect x="550" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="630" y="168" text-anchor="middle" font-size="12.5" fill="#1c1c1c">Build, then compare</text></svg>
<figcaption>Solution-first and problem-first compared. In problem-first work, the problem to solve and how far the KPI will move are settled before any solution is considered.</figcaption>
</figure>

Solution-first work has four problems.

### The problem is looked for afterwards

When the solution is fixed first, the discussion starts from "where can we use this?" What gets chosen is a place where the solution does well, which is not necessarily a place with a large effect on the KPI.

AI agents can carry out multi-step procedures on their own, so automating internal application procedures is an easy idea to come up with. How many of those applications come in each month, and how much time they take, has nothing to do with what AI agents are good at.

### Feasibility gets checked before the size of the problem

Validation in solution-first work starts from "can we build it?" and "is it accurate enough?" When a proof of concept reaches 90% accuracy, the project looks like it is going well.

A proof of concept checks whether the solution works. It does not check what share of the KPI the problem accounts for. Budget is approved once feasibility is shown, and the size of the problem may never be measured.

### Results get measured by the performance of the solution

If nobody has defined how far the KPI should move, the only numbers left for evaluation are those of the solution itself. Results are reported as accuracy, response time, or number of uses.

These numbers show that the solution is running. They do not show a business result. The same thing happens in projects where the KPI is decided, if the link between the solution's performance and the KPI has not been checked.

### There is no basis for stopping

Without an estimate made before starting, there is nothing to compare the outcome with. When the KPI does not move, it is impossible to tell whether the expectation was wrong or the solution just needs more work.

So the work continues on the assumption that higher accuracy will eventually pay off. As a later section shows, when the problem is small, no amount of improvement in the solution moves the KPI.

## The size of the problem caps the effect

A problem is identified with numbers by breaking down the KPI. "Click rate is low" does not say how large it is. "46% of searches end without a single click even though results were shown" does, and it fixes what share of the whole KPI the problem accounts for.

That share is the size of the problem. How much a solution improves the KPI can be estimated with the product below.

$$
\text{KPI improvement} = p \times s
$$

$$p$$ is the share of the whole KPI that the problem accounts for, and $$s$$ is the share of that problem the solution can remove. $$s$$ is at most 1, so the KPI improvement never exceeds $$p$$. Removing a problem that accounts for 5% of the whole improves the KPI by 5% at most.

This has the same form as Amdahl's law in parallel computing. However much one part of a program is sped up, the overall speedup is capped by the share of time that part takes.

Making the solution better changes only $$s$$. $$p$$ is fixed the moment the problem is chosen, so it has to be measured before choosing.

Measuring $$p$$ requires both the problem and the KPI to be decided. In solution-first work, development tends to start with one of the two missing.

## Improving an online KPI

Take search on an e-commerce site. The KPI to improve is conversion rate per search, and the target is to raise it from 3.0% to 3.3%. The numbers below are made up for illustration.

Start by breaking down the conversion rate. Split searches by state and measure the share of each.

| State of the search | Share of searches | Conversion rate within it |
| --- | --- | --- |
| No results | 4% | 0% |
| Results shown, no click | 46% | 0% |
| At least one click | 50% | 6.0% |

The overall conversion rate is 50% × 6.0% = 3.0%.

Suppose there are two candidate solutions.

- A: correct spelling variants to reduce searches with no results.
- B: improve ranking to reduce searches with no click.

<figure>
<svg viewBox="0 0 720 160" role="img" aria-label="Share of each search state and the range each solution covers" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><rect x="10" y="44" width="28" height="40" fill="#1c1c1c"/><rect x="38" y="44" width="322" height="40" fill="#d4d4d4"/><rect x="360" y="44" width="350" height="40" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><rect x="10" y="44" width="700" height="40" fill="none" stroke="#1c1c1c" stroke-width="1"/><text x="10" y="32" font-size="13" fill="#1c1c1c">No results   4%</text><text x="199" y="69" text-anchor="middle" font-size="13" fill="#1c1c1c">Results shown, no click   46%</text><text x="535" y="69" text-anchor="middle" font-size="13" fill="#1c1c1c">At least one click   50%</text><line x1="38" y1="100" x2="360" y2="100" stroke="#1c1c1c" stroke-width="2"/><text x="199" y="121" text-anchor="middle" font-size="13" fill="#1c1c1c">B: Better ranking   estimate +0.28pt</text><line x1="10" y1="100" x2="34" y2="100" stroke="#1c1c1c" stroke-width="2"/><line x1="22" y1="100" x2="22" y2="136" stroke="#1c1c1c" stroke-width="1"/><text x="30" y="148" font-size="13" fill="#1c1c1c">A: Spelling correction   estimate +0.06pt</text></svg>
<figcaption>Share of each search state and the range each solution covers.</figcaption>
</figure>

The improvement in conversion rate is estimated as the product of three numbers: the share of searches covered, the share of those that get fixed, and the rate at which the fixed searches convert.

A covers only 4% of searches. Assume half of the no-result searches start returning results, and those searches convert at the overall average of 3.0%. The improvement is 4% × 0.5 × 3.0% = 0.06pt. Even fixing every no-result search gives 0.12pt, short of the 0.3pt target.

B covers 46% of searches. Assume one in ten of them starts getting a click, and those convert at 6.0% like other clicked searches. The improvement is 46% × 0.1 × 6.0% = 0.28pt.

Spelling correction is easy to implement, and the fixed results are easy to see. Even so, B is the one that can reach the target, and the problem A addresses is too small. That judgment is not possible without measuring the share of each state. Even with the KPI and the target decided, choosing from the solution side tends to lead to A.

Having the estimate first also makes the A/B test easier to interpret. If B delivers 0.05pt, either the assumption that one in ten gets a click or the assumption that 6.0% of them convert was wrong. Breaking down an online KPI is covered in more detail in [the previous article](/blog/en/offline-metrics-business-kpi/).

## Reducing workload

Workload reduction follows the same thinking. Take an accounting team that handles expense claims. The KPI to improve is monthly hours, and the target is to cut 20% from 800 hours. The numbers are made up here as well.

Solution-first work tends to start from an idea like "automate claim intake with an AI agent." Accepting a claim through chat and checking its contents suits an AI agent, and a demo is easy to build. Measuring the hours per task, however, gave the following.

<figure>
<svg viewBox="0 0 720 196" role="img" aria-label="Monthly hours by task" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="222" y="31" text-anchor="end" font-size="12.5" fill="#1c1c1c">Intake and format check</text><rect x="234" y="14" width="40" height="24" fill="#1c1c1c"/><text x="284" y="31" font-size="12.5" fill="#1c1c1c">40 hours (5%)</text><text x="222" y="67" text-anchor="end" font-size="12.5" fill="#1c1c1c">Matching receipts to statements</text><rect x="234" y="50" width="320" height="24" fill="#9a9a9a"/><text x="564" y="67" font-size="12.5" fill="#1c1c1c">320 hours (40%)</text><text x="222" y="103" text-anchor="end" font-size="12.5" fill="#1c1c1c">Handling returned claims</text><rect x="234" y="86" width="240" height="24" fill="#9a9a9a"/><text x="484" y="103" font-size="12.5" fill="#1c1c1c">240 hours (30%)</text><text x="222" y="139" text-anchor="end" font-size="12.5" fill="#1c1c1c">Payment processing</text><rect x="234" y="122" width="120" height="24" fill="#9a9a9a"/><text x="364" y="139" font-size="12.5" fill="#1c1c1c">120 hours (15%)</text><text x="222" y="175" text-anchor="end" font-size="12.5" fill="#1c1c1c">Monthly summary and reporting</text><rect x="234" y="158" width="80" height="24" fill="#9a9a9a"/><text x="324" y="175" font-size="12.5" fill="#1c1c1c">80 hours (10%)</text><line x1="234" y1="8" x2="234" y2="190" stroke="#1c1c1c" stroke-width="1"/></svg>
<figcaption>Monthly hours by task. Black marks the task picked in the solution-first approach.</figcaption>
</figure>

| Task | Monthly hours | Share |
| --- | --- | --- |
| Intake and format check | 40 hours | 5% |
| Matching receipts to statements | 320 hours | 40% |
| Handling returned claims | 240 hours | 30% |
| Payment processing | 120 hours | 15% |
| Monthly summary and reporting | 80 hours | 10% |

Intake and format check is only 5% of the total. Cutting it by 90% with an AI agent saves 36 hours, or 4.5% of the total. Automating intake completely still does not reach the 20% target.

Most of the hours go to matching receipts to statements and to handling returned claims. If automatic matching against card statements cuts matching by 40%, that saves 128 hours. If input checks on the claim form cut returned claims by 30%, that saves 72 hours. Together that is 200 hours, or 25% of the total. Neither needs an AI agent.

Choosing a solution without measuring the hours means building for a problem that does not exist, on the belief that "intake must be taking a lot of time."

Hours can be measured in ways like these.

- Have the people doing the work record time per task for one or two weeks.
- Aggregate, from the expense system's logs, how long claims stay in each state.

Do not rely on interviews with a few people alone. Tasks that stick in memory tend to be reported as taking longer than they do.

## Steps for choosing a solution from the problem

The approach is the same in the conversion rate example and the workload example. Break down the KPI and identify the problem with numbers first, then define how far the KPI will move if that problem is solved. Solutions come after that: estimate the effect of each candidate and choose one that reaches the target.

The estimate is used again after the work is done. Comparing it with the outcome shows which assumption was wrong, and the next estimate gets better.

<figure>
<svg viewBox="0 0 720 168" role="img" aria-label="Flow for choosing a solution from the problem" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="70" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">1</text><rect x="6" y="40" width="128" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="70" y="63" text-anchor="middle" font-size="12" fill="#1c1c1c">Break down the KPI</text><text x="70" y="82" text-anchor="middle" font-size="12" fill="#1c1c1c">and find the problem</text><line x1="134" y1="68" x2="144" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M143 64 L150 68 L143 72 Z" fill="#1c1c1c"/><text x="214" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">2</text><rect x="150" y="40" width="128" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="214" y="63" text-anchor="middle" font-size="12" fill="#1c1c1c">Define how far</text><text x="214" y="82" text-anchor="middle" font-size="12" fill="#1c1c1c">the KPI will move</text><line x1="278" y1="68" x2="288" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M287 64 L294 68 L287 72 Z" fill="#1c1c1c"/><text x="350" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">3-4</text><rect x="294" y="40" width="112" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="350" y="63" text-anchor="middle" font-size="12" fill="#1c1c1c">List candidates,</text><text x="350" y="82" text-anchor="middle" font-size="12" fill="#1c1c1c">estimate impact</text><line x1="406" y1="68" x2="416" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M415 64 L422 68 L415 72 Z" fill="#1c1c1c"/><text x="474" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">5</text><polygon points="422,68 474,28 526,68 474,108" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="474" y="64" text-anchor="middle" font-size="12" fill="#1c1c1c">Meets the</text><text x="474" y="81" text-anchor="middle" font-size="12" fill="#1c1c1c">target?</text><line x1="526" y1="68" x2="554" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M553 64 L560 68 L553 72 Z" fill="#1c1c1c"/><text x="542" y="60" text-anchor="middle" font-size="12" fill="#636363">Yes</text><text x="637" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">6</text><rect x="560" y="40" width="154" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="637" y="63" text-anchor="middle" font-size="12" fill="#1c1c1c">Build, then compare</text><text x="637" y="82" text-anchor="middle" font-size="12" fill="#1c1c1c">estimate and result</text><path d="M474 108 L474 140 L70 140 L70 103" fill="none" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="4 3"/><path d="M66 104 L70 96 L74 104 Z" fill="#1c1c1c"/><text x="486" y="128" font-size="12" fill="#636363">No</text><text x="272" y="158" text-anchor="middle" font-size="12.5" fill="#636363">Do not build. Pick another problem.</text></svg>
<figcaption>Flow for choosing a solution from the problem. Numbers refer to the steps below. If the estimate does not reach the target, do not build, and pick another problem.</figcaption>
</figure>

1. Break down the KPI and identify the problem with numbers. Split it into components that multiply or add up, and measure each with real data.
2. Define which KPI will move, and how far, if that problem is solved. The share of the whole that the problem accounts for is the upper limit.
3. List candidate solutions for the problem you defined.
4. For each candidate, estimate the effect by multiplying by the share of the problem it can remove. Give that share as a range with an upper and a lower bound, not a single value.
5. Choose a candidate whose estimate justifies the target and the development cost. If none does, do not start building, and pick another problem.
6. After the work is done, compare the estimate with the outcome and carry the assumptions that were wrong into the next estimate.

## References

- Ryseff, J., De Bruhl, B. F., & Newberry, S. J. (2024). The Root Causes of Failure for Artificial Intelligence Projects and How They Can Succeed. *RAND Corporation*, RR-A2680-1.
- MIT NANDA (2025). The GenAI Divide: State of AI in Business 2025.
- Kohavi, R., et al. (2009). Online Experimentation at Microsoft.
- Kohavi, R., et al. (2013). Online Controlled Experiments at Large Scale. *KDD 2013*.
- Shopify Engineering. Shopify's Data Guide to Opportunity Sizing.
- Amdahl, G. M. (1967). Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities. *AFIPS Spring Joint Computer Conference*.
