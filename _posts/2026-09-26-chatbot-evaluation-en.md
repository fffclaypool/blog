---
layout: post
title: "A Systematic Guide to Evaluating LLM Chatbot Accuracy"
description: "A chatbot's accuracy score alone does not tell you what to fix next. This article explains how to measure failures separately for the scope check, retrieval and generation, how to check an LLM judge, how to build the evaluation set, and how to divide the work between offline evaluation and online metrics."
date: 2026-09-26 18:00:00
lang: en
ref: chatbot-evaluation
permalink: /en/chatbot-evaluation/
translation: /ja/chatbot-evaluation/
translation_label: "日本語"
---

Suppose a chatbot evaluation reports that "accuracy was 62%." That number does not say what to fix next. The place to fix differs depending on whether retrieval missed the document, the document was retrieved but the answer was wrong, or a question that should have been answered was refused.

This article uses a support chatbot for a business software (SaaS) product as the example, and explains how to measure failures by kind and by component. The system is a RAG pipeline: it checks whether the question is in scope, retrieves help documents, and generates an answer from them. The numbers are made up for illustration.

## Breaking down the 62%

The evaluation set has 200 questions, and 124 were handled correctly. Reading the 76 failures one by one and sorting them gave the following.

| Kind of failure | Example | Count |
| --- | --- | --- |
| Retrieval did not return the right document | A question about billing is given only login documents | 30 |
| The answer contradicts the document | The document says "the trial is 14 days" and the answer says "30 days" | 15 |
| The answer does not fully address the question | Asked how to cancel, it replies only "You can cancel" | 10 |
| The documents have no answer, and one was made up | There is no document on single sign-on, and it replies "It is supported" | 9 |
| A question that should be answered was refused | "I want to delete a former employee's account" is refused as out of scope | 8 |
| The format was not followed | The output is not the specified JSON | 4 |

Retrieval failures are the largest group, and switching the generation model does not reduce them. Starting with prompt tuning on the strength of the 62% alone leaves these 30 questions untouched.

The rest of the article explains how to set up the evaluation so that this breakdown is measured from the start.

## Five aspects of an answer

An answer is checked on five separate aspects.

| Aspect | What is checked | What the check needs |
| --- | --- | --- |
| Correctness | Does the answer match the facts? | A reference answer |
| Faithfulness | Can the answer be derived from the documents given to the model? | The documents given |
| Helpfulness | Does it answer the question, no more and no less? | The question and a rubric |
| Policy compliance | Does it refuse what should be refused and answer what should be answered? | Scope labels |
| Format | Does it follow the specified JSON, length and tone? | The specification |

Correctness and faithfulness are measured separately, because in RAG the two can diverge. An answer can follow the document exactly and still be wrong if the document is out of date. In that case the index is what needs fixing. Conversely, an answer can be factually right while the model fills in knowledge that is not in the documents. In that case generation is what needs fixing.

[The previous article](/blog/en/rag-lora-finetuning/) divided chatbot failures into "doesn't know" and "behaves wrong". Correctness and faithfulness check for "doesn't know", and the other three check for "behaves wrong". Dividing the evaluation the same way makes it easier to pick the fix from the result.

## Measure per component

<figure>
  <img src="{{ '/assets/img/eval-pipeline-en.svg' | relative_url }}" alt="Chatbot pipeline with per-component metrics. A query passes through scope check, retrieval and generation. The scope check is measured by over-refusal and leak rates, retrieval by Recall@k and MRR/nDCG, generation by correctness, faithfulness, helpfulness and format. The whole is measured by end-to-end task success and by production escalation rates and A/B tests">
  <figcaption>An upstream failure cannot be recovered downstream, so the scope check, retrieval and generation are evaluated one at a time in that order, and then the pipeline is measured end to end.</figcaption>
</figure>

A question passes through the scope check, retrieval and generation, in that order. If retrieval does not return the right document, a strong generation model still cannot give the right answer. An upstream failure cannot be recovered downstream, so the evaluation also goes from upstream to downstream.

### Scope check: count over-refusal and leakage separately

The scope check is a classification that decides whether a question may be answered. It can be wrong in two ways: refusing a question that should be answered (over-refusal), and letting through a question that should be refused. The first means frustrated users and more handoffs to people, and the second is a brand or legal risk. The costs differ, so the two rates are counted separately.

Over-refusal is easy to miss. If the evaluation set contains only typical in-scope questions and obviously out-of-scope ones, refusals of borderline questions do not show up in the numbers. "I want to delete a former employee's account" from the opening table is an example. It looks like an HR matter, but it is an account management question and should be answered. Put such "legitimate questions that look out of scope" into the evaluation set on purpose. XSTest (Röttger et al., 2024) is a test set of harmless questions that look unsafe, built to measure over-refusal. The idea is the same.

If the check outputs a probability, the threshold can be moved to balance the two kinds of error. The procedure is in [the article on classifier confidence](/blog/en/classification-confidence/).

### Retrieval: does the gold passage make it into the top k?

The evaluation data is pairs of a question and a passage that contains the answer. A person labels the gold passage.

The central metric is Recall@k. If the top $$k$$ passages go into the prompt, a question whose gold passage is not among them can hardly be answered by generation. Use MRR or nDCG when rank also matters. Their definitions are in [the article on IR metrics](/blog/en/information-retrieval-metrics/).

Retrieval evaluation calls no LLM, so it finishes in seconds and gives the same result every time. Run it whenever chunking, the embedding model or the reranker changes.

### Generation: check against a reference or against the documents

Generation outputs free text, so it takes the most effort to evaluate. How to check it depends on whether a reference answer can be prepared.

A question with a reference answer, such as "the free trial is 14 days," is checked against the reference. For short answers, exact match or token-level F1 is enough. For sentences, an answer with different wording but the same meaning should count as correct. So an LLM is often asked to judge "is this the same content as the reference?" BLEU and ROUGE correlate poorly with human judgment on free-text answers, so they are not used as the main metric.

A question without a reference answer is checked against the retrieved documents. Split the answer into individual claims and judge whether each can be derived from the documents. The share of supported claims is the faithfulness score.

$$
\mathrm{faithfulness} = \frac{\text{claims supported by the documents}}{\text{claims in the answer}}
$$

<figure>
  <img src="{{ '/assets/img/claim-faithfulness-en.svg' | relative_url }}" alt="Claim-level faithfulness. The answer is split into four claims and each is checked against the retrieved passages. Three are supported and one is not, so faithfulness is 3/4 = 0.75">
  <figcaption>The answer is split into claims and each one is checked against the context.</figcaption>
</figure>

RAGAS (Es et al., 2023) and FActScore (Min et al., 2023) take this approach. Compared with giving the whole answer a score from 1 to 5, the judgment is more stable, and it shows which claim lacks support.

Helpfulness is judged from the question and the answer side by side. Write a rubric such as "Does this answer settle the user's request? Is any needed information missing?" and have an LLM score against it. RAGAS also has a metric called answer relevance, which generates questions back from the answer and compares them with the original question. Writing your own rubric, though, is easier to fit to the purpose.

Format is checked mechanically: schema validation for JSON, character count for length, regular expressions for banned phrases. This is more reliable than asking an LLM.

### Questions the documents cannot answer: can it say "I don't know"?

Even an in-scope question may have no answer in the documents. The single sign-on question in the opening table is an example. The right response is to say it does not know and hand off to a person, not to make up a plausible answer.

The evaluations so far do not measure this failure well, because both retrieval evaluation and checking against a reference cover only questions that have an answer. So put questions with no answer in the documents into the evaluation set on purpose, and label them as having no answer.

Two rates are measured: how often it says "I don't know" to a question with no answer, and how often it says "I don't know" to a question that has one. As with the scope check, watching only one of them hides a decline in the other.

### Measure end to end

Good numbers per component can still turn bad once the components are connected. For example, the gold passage is among the five retrieved passages, but the answer is pulled off course by the other four. This failure appears neither in retrieval recall nor in a generation evaluation that passes only the right document. Evaluate from the question to the final answer, and if the result differs from the per-component numbers, look at the handoff between components.

Multi-turn conversations are evaluated per turn and per conversation. Per turn, the response is judged given the history up to that point. Per conversation, a person or an LLM judges whether the request was settled, and the result is counted as the task success rate.

## Choosing the judge

There are three ways to judge: mechanical checks, an LLM judge, and human judgment. Use them in order, starting from the cheapest and most reproducible.

### Do not use an LLM where a mechanical check works

Exact match, schema validation, regular expressions and retrieval recall are checked mechanically. The result is the same every time, the cost is close to zero, and no judge's habits come into it.

### Use an LLM for free text, and deal with its biases

Free text is judged by an LLM. Zheng et al. (2023) report that GPT-4's judgments of which answer is better agreed with human judgments a little over 80% of the time, about the same as agreement between humans.

An LLM judge has biases, however.

| Bias | Countermeasure |
| --- | --- |
| When comparing two answers, it tends to pick the one shown first (Wang et al., 2023) | Judge twice with the order swapped, and keep the result only when both agree |
| It tends to rate long answers higher | Write "deduct for unnecessary information" in the rubric, and measure length separately |
| It rates answers it generated itself higher (Panickssery et al., 2024) | Use a different model from the generator as the judge |
| Scores on a 1-to-10 scale drift | Use pass/fail, or a comparison of A and B |

### Check the LLM judge against human labels before using it

An LLM judge is itself a classifier, so its accuracy is checked before use. People label 100 to 200 examples, and the agreement with the LLM judge is computed, with a measure such as Cohen's κ. If agreement is low, rewrite the rubric. ARES (Saad-Falcon et al., 2024) is a framework that uses a small number of human labels to correct the bias of an LLM judge and to produce confidence intervals, and it rests on the same idea.

Human judgment is the most reliable and the most expensive. Having people read every item does not last. Human effort goes to making the labels that check the LLM judge, and to periodic audits.

## Building the evaluation set

### Take the questions from production logs

Take the questions from production logs wherever possible. Anonymize them and keep the original wording.

Before there are logs, have an LLM write questions from the FAQ and the documents. Questions made this way share wording with their source documents, so retrieval recall comes out higher than it really is. Replace them once logs accumulate.

### Count each kind separately

Divide the questions into kinds such as these.

- Intent (login, billing, cancellation and so on)
- Out-of-scope questions
- Ambiguous questions
- Legitimate questions that look out of scope
- Questions the documents cannot answer
- Prompt injection attempts
- Multi-turn conversations

The overall average hides failures in kinds with few questions. Kinds where a failure is costly, such as billing and cancellation, are counted on their own even when they are few.

### Decide the size from the error

The number of questions needed is estimated from the error of the estimate. When accuracy $$p$$ is estimated from $$n$$ questions, the standard error is $$\sqrt{p(1-p)/n}$$. At $$p = 0.6$$, the 95% confidence interval is as follows.

| Questions | 95% confidence interval |
| --- | --- |
| 50 | ±14pt |
| 100 | ±10pt |
| 200 | ±7pt |
| 400 | ±5pt |
| 1000 | ±3pt |

With the 200 questions in the opening example, the error is about ±7pt. If 62% becomes 65%, an improvement cannot be told apart from noise. The error for each kind is set by the number of questions of that kind, so aim for at least 100 per intent.

Comparing two configurations takes far fewer questions. Run both on the same questions and take the difference per question.

### Measure run-to-run variation too

The number of questions is not the only source of error. Both generation and the LLM judge can produce different output each time they run on the same input. Running the evaluation again with nothing changed moves the accuracy.

Before changing the configuration, run the evaluation several times on the same configuration and see how far the number moves. A difference smaller than that range does not count as an improvement.

To reduce variation in the judge, fix the judge model and prompt and set the temperature to 0. Numbers produced after the judge model is updated cannot be compared with earlier ones. Re-evaluate the baseline configuration with the new judge.

### Do not tune on the evaluation set

Fix the evaluation set and version it. If its questions are used as few-shot examples or for prompt tuning, the score rises on those questions only and production quality does not change. Keep a development set that is used repeatedly during development apart from a test set that is used only at the end.

### Keep the reference answers up to date

What is fixed is the questions, not the reference answers. If the free trial changes from 14 days to 30, the reference answer has to change too. With the old one left in place, a correct answer is counted as wrong. When a document is updated, review the questions that use it as their reference.

Gold passages for retrieval have the same problem. If they are labeled per passage, the labels stop working when chunking changes. Keep both the document ID and the sentence that contains the answer. Then, after chunking changes, the passage containing that sentence can be looked up again as the gold passage.

## Dividing the work between offline evaluation and online metrics

The job of offline evaluation is to catch a regression before it reaches production. Run the evaluation set whenever the prompt, the model, the index or the chunking changes, and compare with the result before the change. Put it in CI, and do not merge a change that falls below the threshold. Running mechanical metrics every time and the LLM judge only on the main kinds keeps the cost down.

Online metrics show how the system behaves on questions that are not in the evaluation set. Metrics like these can be used.

- User feedback buttons
- The rate of handoff to a human
- The rate at which the same question is rephrased
- The share of conversations that end with the request settled

All of these are indirect. Feedback buttons, for example, are pressed by a skewed set of users. For comparing configurations, an A/B test is the most reliable: split users between two configurations and compare handoff or resolution rates.

A rise in an offline number does not guarantee that an online metric moves. If the faithfulness score goes up and the handoff rate stays the same, the aspect being measured is off from what users are struggling with. Each time a change ships, record the change in the offline numbers next to the change in the online metrics. Revisit the definition of any metric that does not move with them. How to check this is in [the article on offline metrics and business KPIs](/blog/en/offline-metrics-business-kpi/).

Sample production traffic regularly and run it through the same judges as offline. Check whether the mix of questions has shifted and whether new kinds of questions have appeared, and add them to the evaluation set.

## Steps for introducing evaluation

1. Collect failures. Gather wrong answers from logs (or from expected questions if there are none) and sort them into correctness, faithfulness, helpfulness, policy compliance and format.
2. Make evaluation data for each component: (question, label) for the scope check, (question, gold passage) for retrieval, and (question, documents, reference answer or rubric) for generation.
3. Start with the metrics that can be checked mechanically (Recall@k, confusion matrix, schema validation).
4. Build the LLM judge, and check its accuracy against human labels before using it.
5. Put it in CI and compare with the result before each change.
6. In production, watch the online metrics and add samples to the evaluation set.

The metric, the evaluation data and the judge for each thing measured are as follows.

| What is measured | Metric | Evaluation data | Judge |
| --- | --- | --- | --- |
| Scope check | Over-refusal rate, leak rate, confusion matrix | Questions and labels | Mechanical |
| Retrieval | Recall@k, MRR, nDCG | Questions and gold passages | Mechanical |
| Correctness | Match rate with the reference | Questions and reference answers | Mechanical or LLM |
| Faithfulness | Share of claims supported by the documents | Questions and documents | LLM (checked by humans) |
| Unanswerable questions | Rate of correct "I don't know", rate of unneeded "I don't know" | Questions with a has-answer label | Mechanical or LLM |
| Helpfulness | Rubric scoring, pairwise comparison | Questions and a rubric | LLM (checked by humans) |
| Format | Schema, length, banned phrases | Specification | Mechanical |
| End to end | Task success rate | Conversations | Human or LLM |
| Production | Handoff rate, rephrase rate, A/B | Logs | User behavior |

When asked about "accuracy," answer with the number in each row of this table. If a single number is needed, weight each row by its business cost and add them up. As with the 62% at the start, though, a combined number does not show what to fix. Keep the number for reporting apart from the table for development.

## References

- Zheng, L., et al. (2023). Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. *NeurIPS 2023*.
- Es, S., et al. (2023). RAGAS: Automated Evaluation of Retrieval Augmented Generation. *EACL 2024 (System Demonstrations)*.
- Min, S., et al. (2023). FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation. *EMNLP 2023*.
- Wang, P., et al. (2023). Large Language Models are not Fair Evaluators. *ACL 2024*.
- Panickssery, A., Bowman, S. R., & Feng, S. (2024). LLM Evaluators Recognize and Favor Their Own Generations. *NeurIPS 2024*.
- Saad-Falcon, J., et al. (2024). ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems. *NAACL 2024*.
- Röttger, P., et al. (2024). XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models. *NAACL 2024*.
