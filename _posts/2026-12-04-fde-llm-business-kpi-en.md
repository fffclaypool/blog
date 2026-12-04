---
layout: post
title: "How a Forward Deployed Engineer Transforms Business Operations with LLMs: Working Backward from Business KPIs to Target Selection, Evaluation Design, and Adoption"
description: "The definition of a Forward Deployed Engineer (FDE) differs from company to company. Focusing on FDEs who transform a customer's operations with LLMs, this article goes through how to set and break down a business KPI, choose targets, build offline evaluation that tracks the KPI, improve, get the result adopted, and hand it over."
date: 2026-12-04
lang: en
ref: fde-llm-business-kpi
permalink: /en/fde-llm-business-kpi/
translation: /ja/fde-llm-business-kpi/
translation_label: "日本語"
---

A Forward Deployed Engineer (FDE) is an engineer who works inside the customer's organization and owns the work from identifying the problem to running the system in production. Companies working with AI are hiring for this role in growing numbers, and what the job involves differs a lot from one company to another.

This article focuses on FDEs who transform a customer's business operations with LLMs, and goes through how the work proceeds. It starts from the business KPI and covers choosing targets, building evaluation, improving, adoption, and handover in that order.

## The definition of FDE differs by company

Palantir created the FDE role in the early 2010s. Internally it is called Delta, and it is described as a software engineer who embeds with customers and uses the company's platforms to solve their hardest problems.

The name has since spread to many companies. In a 2026 study, IDC says the FDE label can no longer be captured by a single definition. An investor who worked as an FDE at Palantir splits the jobs called FDE into two.

| Type | Core of the work | Where it fits |
| --- | --- | --- |
| FDE who builds product | Decides what to build and builds software for each customer | Complex operations at large enterprises, domains where work differs a lot between customers |
| FDE who operates a platform | Configures an existing platform and drives rollout and adoption | Rolling out the same product to many customers |

Under the same title, some companies have FDEs working mainly on data integration and pipelines, and others have them transforming the customer's operations with LLMs.

OpenAI positions its FDEs as the people who close the gap between what a model appears able to do and what users can rely on. Anthropic's FDEs also embed in the organizations of strategic customers and ship AI applications that solve business problems into production. This article is about FDEs of this kind, who transform business operations with LLMs.

## Go on site and set the business KPI and its target

Decide the number to move before deciding what to build. Choose a number that expresses the customer's business result, such as handling time, volume handled, cost, or revenue, as the business KPI, and agree with the customer on how far to move it. OpenAI's FDE team also puts starting from the outcome as its first principle.

Setting a business KPI requires knowing the work. OpenAI's FDEs spend several weeks on site to understand the whole flow of work before choosing a target. Atlassian's FDE team says it first maps who is involved, which systems hold the necessary knowledge, and where handoffs stall.

On site, check the following.

- Sit next to the people doing the work and watch a task from start to finish. Steps that do not appear in documents or interviews show up.
- Measure the current value of the business KPI. Often it is not being measured, in which case the work starts with building the measurement.
- Derive the target from the customer's business plan. Write "from 40 minutes per case to 28" and not "as fast as possible."

Starting from "build something with an LLM" without a business KPI means development goes ahead without knowing whether the problem is large enough. That issue is covered in [Size the Problem Before Choosing a Solution](/blog/en/problem-first-solution/).

## Break down the KPI and choose targets by share and feasibility

Once the business KPI is set, break it into components and measure the share each takes of the whole.

Take the assessment of insurance claims as an example. The numbers below are made up for illustration and do not come from a real case. The business KPI is handling time per case, and the target is to go from 40 minutes to 28, a 30% reduction. Measuring how the assessors spend their time gives the following breakdown.

| Task | Time | Share | Expected reduction from automation | Effect on the whole |
| --- | --- | --- | --- | --- |
| Document completeness check | 6 min | 15% | 70% | 10.5% |
| Policy and precedent research | 16 min | 40% | 50% | 20% |
| Requesting more documents | 4 min | 10% | 20% | 2% |
| Writing the assessment | 10 min | 25% | 60% | 15% |
| Approval and logging | 4 min | 10% | 10% | 1% |

The effect on the whole is estimated as the share multiplied by the expected reduction from automation.

<figure>
<svg viewBox="0 0 720 270" role="img" aria-label="Share of handling time and expected reduction from automation, by task" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="80" y1="220" x2="690" y2="220" stroke="#1c1c1c" stroke-width="1"/><line x1="80" y1="14" x2="80" y2="220" stroke="#1c1c1c" stroke-width="1"/><text x="80" y="238" text-anchor="middle" font-size="12" fill="#636363">0%</text><text x="200" y="238" text-anchor="middle" font-size="12" fill="#636363">10%</text><text x="320" y="238" text-anchor="middle" font-size="12" fill="#636363">20%</text><text x="440" y="238" text-anchor="middle" font-size="12" fill="#636363">30%</text><text x="560" y="238" text-anchor="middle" font-size="12" fill="#636363">40%</text><text x="680" y="238" text-anchor="middle" font-size="12" fill="#636363">50%</text><line x1="80" y1="170.0" x2="690" y2="170.0" stroke="#b8b8b8" stroke-width="0.6" stroke-dasharray="2 4"/><text x="72" y="174.0" text-anchor="end" font-size="12" fill="#636363">20%</text><line x1="80" y1="120.0" x2="690" y2="120.0" stroke="#b8b8b8" stroke-width="0.6" stroke-dasharray="2 4"/><text x="72" y="124.0" text-anchor="end" font-size="12" fill="#636363">40%</text><line x1="80" y1="70.0" x2="690" y2="70.0" stroke="#b8b8b8" stroke-width="0.6" stroke-dasharray="2 4"/><text x="72" y="74.0" text-anchor="end" font-size="12" fill="#636363">60%</text><line x1="80" y1="20.0" x2="690" y2="20.0" stroke="#b8b8b8" stroke-width="0.6" stroke-dasharray="2 4"/><text x="72" y="24.0" text-anchor="end" font-size="12" fill="#636363">80%</text><text x="385" y="260" text-anchor="middle" font-size="13" fill="#1c1c1c">Share of handling time</text><text x="22" y="117" text-anchor="middle" font-size="13" fill="#1c1c1c" transform="rotate(-90 22 117)">Expected reduction from automation</text><circle cx="560" cy="95.0" r="16" fill="#1c1c1c"/><text x="536" y="99.0" text-anchor="end" font-size="13" fill="#1c1c1c">Policy and precedent research   20%</text><circle cx="380" cy="70.0" r="14" fill="#1c1c1c"/><text x="358" y="74.0" text-anchor="end" font-size="13" fill="#1c1c1c">Writing the assessment   15%</text><circle cx="260" cy="45.0" r="12" fill="#9a9a9a"/><text x="278" y="49.0" text-anchor="start" font-size="13" fill="#1c1c1c">Document completeness check   10.5%</text><circle cx="200" cy="170.0" r="5" fill="#9a9a9a"/><text x="212" y="174.0" text-anchor="start" font-size="13" fill="#1c1c1c">Requesting more documents   2%</text><circle cx="200" cy="195.0" r="4" fill="#9a9a9a"/><text x="212" y="199.0" text-anchor="start" font-size="13" fill="#1c1c1c">Approval and logging   1%</text></svg>
<figcaption>Share of handling time and expected reduction from automation, by task. Circle size shows the effect on the whole. Black marks the targets to work on first.</figcaption>
</figure>

In this example, research and writing together come to 35%, which reaches the 30% target. The document completeness check has the highest expected reduction, but its share is small, so its effect on the whole is only the third largest.

Choose targets by both share and feasibility. Tasks with a large share that cannot be reduced technically, and tasks that are easy to automate but have a small share, come later.

Do not settle the expected reduction at a desk. Try it by hand on a few real cases. OpenAI's FDE team also says that in the first phase it builds something that works quickly and puts it in front of users. Keep the estimate as a range, not a single value.

Even after the target is chosen, an LLM is not always the best tool. Processing that can be written as rules, such as checking that required fields are present or that dates are consistent, should be implemented as ordinary code. Ordinary code gives the same result every time, is easy to verify, and costs less. Use the LLM for the parts that rules cannot express, such as reading free text and drafting documents. OpenAI's FDE team also makes it a principle to prefer simple solutions that work reliably.

## Build offline metrics that track the business KPI

The business KPI can only be measured after the system has been in production for some time. During development, improvement is driven by offline metrics that can be computed locally.

Define each offline metric so that it corresponds to the component chosen as the target.

- To cut research time, measure how often the policy clause the assessor needed appears in the top five search results.
- To cut writing time, measure the share of drafts the assessor could use without editing.

A generic metric such as "naturalness of the answer" corresponds to no component, so the business KPI does not move when it goes up. The gap between offline metrics and KPIs is covered in [Why Online KPIs Don't Move When Offline Metrics Improve in Search Ranking](/blog/en/offline-metrics-business-kpi/).

### Build the evaluation set with domain experts

Only the people who do the work can decide what the right answer is. OpenAI's FDE team builds a labeled evaluation set together with domain experts before serious development starts. It also has a rule that code using an LLM is not considered done until there is a way to verify it.

### Match the mix of the evaluation set to production

The evaluation set should have the same mix as the cases that actually arrive in production.

<figure>
<svg viewBox="0 0 720 180" role="img" aria-label="Mix of production claims and of evaluation sets" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><rect x="180" y="6" width="12" height="12" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="198" y="17" font-size="13" fill="#1c1c1c">Outpatient</text><rect x="295" y="6" width="12" height="12" fill="#d4d4d4" stroke="#1c1c1c" stroke-width="1"/><text x="313" y="17" font-size="13" fill="#1c1c1c">Inpatient</text><rect x="410" y="6" width="12" height="12" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="428" y="17" font-size="13" fill="#1c1c1c">Surgery / high value</text><text x="168" y="54" text-anchor="end" font-size="13" fill="#1c1c1c">Production claims</text><rect x="180" y="32" width="312" height="34" fill="#f5f5f3"/><text x="336" y="54" text-anchor="middle" font-size="13" fill="#1c1c1c">60%</text><rect x="492" y="32" width="156" height="34" fill="#d4d4d4"/><text x="570" y="54" text-anchor="middle" font-size="13" fill="#1c1c1c">30%</text><rect x="648" y="32" width="52" height="34" fill="#1c1c1c"/><text x="674" y="54" text-anchor="middle" font-size="12" fill="#ffffff">10%</text><rect x="180" y="32" width="520" height="34" fill="none" stroke="#1c1c1c" stroke-width="1"/><line x1="492" y1="32" x2="492" y2="66" stroke="#1c1c1c" stroke-width="1"/><text x="168" y="102" text-anchor="end" font-size="13" fill="#1c1c1c">Skewed evaluation set</text><rect x="180" y="80" width="468" height="34" fill="#f5f5f3"/><text x="414" y="102" text-anchor="middle" font-size="13" fill="#1c1c1c">90%</text><rect x="648" y="80" width="42" height="34" fill="#d4d4d4"/><text x="669" y="102" text-anchor="middle" font-size="12" fill="#1c1c1c">8%</text><rect x="690" y="80" width="10" height="34" fill="#1c1c1c"/><rect x="180" y="80" width="520" height="34" fill="none" stroke="#1c1c1c" stroke-width="1"/><line x1="648" y1="80" x2="648" y2="114" stroke="#1c1c1c" stroke-width="1"/><text x="168" y="150" text-anchor="end" font-size="13" fill="#1c1c1c">Matched evaluation set</text><rect x="180" y="128" width="312" height="34" fill="#f5f5f3"/><text x="336" y="150" text-anchor="middle" font-size="13" fill="#1c1c1c">60%</text><rect x="492" y="128" width="156" height="34" fill="#d4d4d4"/><text x="570" y="150" text-anchor="middle" font-size="13" fill="#1c1c1c">30%</text><rect x="648" y="128" width="52" height="34" fill="#1c1c1c"/><text x="674" y="150" text-anchor="middle" font-size="12" fill="#ffffff">10%</text><rect x="180" y="128" width="520" height="34" fill="none" stroke="#1c1c1c" stroke-width="1"/><line x1="492" y1="128" x2="492" y2="162" stroke="#1c1c1c" stroke-width="1"/></svg>
<figcaption>Mix of production claims and of evaluation sets. When the evaluation set is skewed toward easy cases, the offline metric is high and production performance is lower.</figcaption>
</figure>

An evaluation set built from the cases that are easy to collect ends up skewed toward simple outpatient claims. A score of 90% on that set does not hold in production, where inpatient and surgery claims make up 40%.

When building the evaluation set, check the following.

- Sample from past cases in the same proportions as production. Match the distribution of document quality and difficulty as well as claim type.
- For types that are rare but costly to get wrong, keep a separate evaluation set and look at it on its own.
- After launch, add real cases to the evaluation set on a regular basis. The mix of work changes over time.

## Classify failures and improve

Once the evaluation set exists, read the outputs one by one and sort the failures into types. Husain and Shankar call this error analysis the most important activity in evaluation. Only when you know which failures are common can you decide which evaluations to write and what to fix.

Work through the failures starting with the most frequent. In a voice project OpenAI built for a telecom company, the evaluation score went from 60% to 80% and then above 90% over six months. Improvement goes on for months.

Rules that must always hold should be written in code, not left to the LLM. In a project for an automaker, OpenAI checks constraints in code every time, such as having at least two suppliers for critical parts, and leaves explanation and analysis to the LLM. In the claims example, calculating the payout limit is this kind of rule.

After launch, check that the offline metric and the business KPI move in the same direction. If the offline metric goes up and handling time does not go down, revisit the definition of the metric or the mix of the evaluation set.

## Get it used

The improvement in the business KPI is the share of people using what was built, multiplied by the effect when it is used.

$$
\text{Business KPI improvement} = \text{Usage rate} \times \text{Effect when used}
$$

Even with a high score on the evaluation set, if only 30% of the staff use it, only 30% of the effect appears.

In the Morgan Stanley case, the technical pipeline, including retrieval tuning and basic evaluation, was done in six to eight weeks. Building trust through pilots, user feedback, and revising the evaluation then took about four more months. In the end, 98% of the wealth advisors were using it. The period spent building trust was longer than the period spent building the system.

To get it used, work on the following.

- Show outputs to users early and feed their feedback into the evaluation set.
- Show the evidence with the output. In the claims example, display the policy clauses that were referenced so the assessor can check them right away.
- Build it into the screens and workflow people already use. A design that makes them open a new screen tends not to be used.
- Design permissions and auditing from the start. Widen what is delegated to the LLM step by step as trust builds.

Measure the usage rate from the beginning, as a component of the business KPI.

## Hand over, and make it reusable

An FDE's work is complete only when the result continues after the FDE has left. Anthropic includes handing over systems the customer can run themselves in the FDE role. Atlassian puts the time it takes for a customer's team to run things on their own at about twelve weeks.

When handing over, pass on the evaluation set and the evaluation procedure along with the code. The customer should be able to check the score themselves after changing the model or the prompt.

Mechanisms that turned out to be needed again and again across customers become shared components. OpenAI rebuilt project-specific code on shared components and removed about 90% of the custom code per project. In one use case, the first deployment took two months, and extending it to a second team took one day.

The order matters. OpenAI lists building general-purpose mechanisms without a clear problem as a cause of failure. Deliver a result for one customer first, and turn only the mechanisms that were needed repeatedly into components.

## The whole flow

<figure>
<svg viewBox="0 0 720 144" role="img" aria-label="Workflow of an FDE who transforms business operations with LLMs" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="58.0" y1="74" x2="661.5999999999999" y2="74" stroke="#1c1c1c" stroke-width="1.2"/><line x1="18" y1="34" x2="299" y2="34" stroke="#1c1c1c" stroke-width="1"/><line x1="18" y1="34" x2="18" y2="42" stroke="#1c1c1c" stroke-width="1"/><line x1="299" y1="34" x2="299" y2="42" stroke="#1c1c1c" stroke-width="1"/><text x="159" y="24" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">Decide what to solve</text><line x1="320" y1="34" x2="500" y2="34" stroke="#1c1c1c" stroke-width="1"/><line x1="320" y1="34" x2="320" y2="42" stroke="#1c1c1c" stroke-width="1"/><line x1="500" y1="34" x2="500" y2="42" stroke="#1c1c1c" stroke-width="1"/><text x="410" y="24" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">Build and verify</text><line x1="521" y1="34" x2="702" y2="34" stroke="#1c1c1c" stroke-width="1"/><line x1="521" y1="34" x2="521" y2="42" stroke="#1c1c1c" stroke-width="1"/><line x1="702" y1="34" x2="702" y2="42" stroke="#1c1c1c" stroke-width="1"/><text x="611" y="24" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">Make the result last</text><circle cx="58" cy="74" r="14" fill="#1c1c1c"/><text x="58" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">1</text><text x="58" y="112" text-anchor="middle" font-size="12" fill="#1c1c1c">Go on site,</text><text x="58" y="130" text-anchor="middle" font-size="12" fill="#1c1c1c">learn the work</text><circle cx="159" cy="74" r="14" fill="#1c1c1c"/><text x="159" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">2</text><text x="159" y="112" text-anchor="middle" font-size="12" fill="#1c1c1c">Set business KPI</text><text x="159" y="130" text-anchor="middle" font-size="12" fill="#1c1c1c">and target</text><circle cx="259" cy="74" r="14" fill="#1c1c1c"/><text x="259" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">3</text><text x="259" y="112" text-anchor="middle" font-size="12" fill="#1c1c1c">Decompose,</text><text x="259" y="130" text-anchor="middle" font-size="12" fill="#1c1c1c">pick targets</text><circle cx="360" cy="74" r="14" fill="#1c1c1c"/><text x="360" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">4</text><text x="360" y="112" text-anchor="middle" font-size="12" fill="#1c1c1c">Build eval set</text><text x="360" y="130" text-anchor="middle" font-size="12" fill="#1c1c1c">and metrics</text><circle cx="460" cy="74" r="14" fill="#1c1c1c"/><text x="460" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">5</text><text x="460" y="112" text-anchor="middle" font-size="12" fill="#1c1c1c">Sort failures,</text><text x="460" y="130" text-anchor="middle" font-size="12" fill="#1c1c1c">improve</text><circle cx="561" cy="74" r="14" fill="#1c1c1c"/><text x="561" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">6</text><text x="561" y="112" text-anchor="middle" font-size="12" fill="#1c1c1c">Drive adoption</text><text x="561" y="130" text-anchor="middle" font-size="12" fill="#1c1c1c">in the field</text><circle cx="662" cy="74" r="14" fill="#1c1c1c"/><text x="662" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">7</text><text x="662" y="112" text-anchor="middle" font-size="12" fill="#1c1c1c">Hand over,</text><text x="662" y="130" text-anchor="middle" font-size="12" fill="#1c1c1c">reuse</text></svg>
<figcaption>Workflow of an FDE who transforms business operations with LLMs. Steps 4 and 5 repeat after launch.</figcaption>
</figure>

1. Go on site and understand the whole flow of work.
2. Agree on the business KPI and its target with the customer, and measure the current value.
3. Break the KPI into components and choose targets by share multiplied by feasibility.
4. Define offline metrics that correspond to the chosen components, and build an evaluation set matched to the production mix together with domain experts.
5. Classify failures and fix the most frequent first. Write the rules that must hold in code.
6. Measure the usage rate, and get the system used by showing evidence, building it into existing work, and designing permissions.
7. Hand over to the customer together with the evaluation set, and turn the mechanisms that were needed repeatedly into components.

## References

- Orosz, G. (2025). What are Forward Deployed Engineers, and why are they so in demand? *The Pragmatic Engineer*.
- IDC (2026). The Role of Forward Deployed Engineers in Enterprise Intelligence Services.
- There are two completely different roles called FDE. *CIO.com*.
- Jarvis, C. (2026). What FDE means at OpenAI. *OpenAI*.
- ZenML LLMOps Database. Forward Deployed Engineering: Bringing Enterprise LLM Applications to Production.
- Atlassian. Forward Deployed Engineering Playbook.
- Anthropic. Forward Deployed Engineer, Applied AI (job posting).
- Husain, H., & Shankar, S. (2025). Frequently Asked Questions (And Answers) About AI Evals.
