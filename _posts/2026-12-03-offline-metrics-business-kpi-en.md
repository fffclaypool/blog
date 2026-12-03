---
layout: post
title: "Why Online KPIs Don't Move When Offline Metrics Improve in Search Ranking"
description: "Improving an offline metric such as nDCG does not always move online KPIs such as conversion rate or revenue. This article goes through cases from Booking.com, Airbnb and IKEA, splits the online KPI into components, and traces each case to the component the offline metric did or did not reach."
date: 2026-12-03
lang: en
ref: offline-metrics-business-kpi
permalink: /en/offline-metrics-business-kpi/
translation: /ja/offline-metrics-business-kpi/
translation_label: "日本語"
---

Search ranking work usually goes like this: compare models on an offline metric such as nDCG, then send the better one to an A/B test. Sometimes the offline metric goes up and the online KPIs, such as conversion rate or revenue, do not.

This article starts with published cases from well-known companies where that happened. It then splits the online KPI into components and looks at which component the offline gain reached in each case. After a few cases from other domains, it ends with a procedure for designing an offline metric that tracks the online KPI.

## Cases where the offline metric improved and the online KPI did not

### Booking.com: no correlation between the two gains

Bernardi et al. (2019) summarize what Booking.com learned from about 150 models in production. One part of the paper looks at 23 comparisons between an old and a new model. The offline metric is AUC for classifiers and MRR for rankers. The correlation between the offline gain and the conversion gain measured in A/B tests was -0.1, which is close to none.

The authors treat offline performance as a health check only, and measure the value of a model with A/B tests.

### IKEA: better offline, no difference in the A/B test

Agapaki and Gill (2026) report on improving the training data of the embedding model behind product search on IKEA.com. Offline, category accuracy on real user queries improved by about 2.6% on average. A two-week A/B test on queries of three or more words then showed no significant difference in click-through rate or add-to-cart rate.

### Airbnb: nDCG goes up, bookings do not

Airbnb evaluates search ranking offline with nDCG, using booked listings as the positive label. Its papers describe several experiments where nDCG and bookings disagreed.

- A model with a modified way of injecting noise during training gained about 1% in offline nDCG and showed no significant improvement online (Haldar et al., 2019).
- A model trained on bookings and long views together increased long views by a large margin, while bookings stayed flat (same paper).
- A model with a price term added to the loss kept offline nDCG level with the baseline, and bookings fell by 0.67% (Haldar et al., 2020).

The 2025 paper still lists the question of why some nDCG gains lead to more bookings and others do not as open.

## Split the online KPI into components

In all three companies the offline metric did improve. If the online KPI still does not move, the assumed causal link, that raising the offline metric raises the online KPI, does not hold.

Before working on an offline metric, it helps to know which part of the online KPI the improvement can affect. Splitting the online KPI into components makes that visible.

Revenue from search is the product of four components.

$$
\text{Revenue} = \text{Searches} \times \text{Click rate} \times \text{Purchase rate} \times \text{Order value}
$$

| Component | Meaning | Mostly decided by |
| --- | --- | --- |
| Searches | Number of searches run | Traffic, placement of the search box |
| Click rate | Share of searches with at least one product click | Candidate retrieval, ranking, result page design |
| Purchase rate | Share of clicked searches that end in a purchase | Ranking, product page, price, stock |
| Order value | Amount per purchase | Price range of the products ranked on top |

Click rate times purchase rate is the conversion rate per search. If the online KPI is conversion rate or number of purchases, the first three components matter. If it is revenue, all four do.

There are components outside search as well. If revenue through search goes up and revenue through recommendations or campaign pages goes down by the same amount, total revenue does not change.

## Which components an offline metric can reach

An offline gain does not reach every component. nDCG goes up when products with a positive label are ranked higher, so the choice of label decides which component it can move.

<figure>
<svg viewBox="0 0 720 205" role="img" aria-label="Components of revenue and the range an nDCG gain can reach" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><rect x="10" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="85" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">Searches</text><text x="175" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="190" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="265" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">Click rate</text><text x="355" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="370" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="445" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">Purchase rate</text><text x="535" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="550" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="625" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">Order value</text><rect x="190" y="104" width="150" height="7" fill="#1c1c1c"/><text x="190" y="132" font-size="13.5" fill="#1c1c1c">nDCG with relevance or click labels</text><rect x="190" y="160" width="330" height="7" fill="#1c1c1c"/><text x="190" y="188" font-size="13.5" fill="#1c1c1c">nDCG with purchase labels</text><line x1="190" y1="72" x2="190" y2="104" stroke="#b8b8b8" stroke-width="1" stroke-dasharray="3 3"/><line x1="340" y1="72" x2="340" y2="104" stroke="#b8b8b8" stroke-width="1" stroke-dasharray="3 3"/><line x1="520" y1="72" x2="520" y2="160" stroke="#b8b8b8" stroke-width="1" stroke-dasharray="3 3"/><text x="85" y="110" text-anchor="middle" font-size="13.5" fill="#636363">No effect</text><text x="625" y="110" text-anchor="middle" font-size="13.5" fill="#636363">No effect</text><text x="625" y="130" text-anchor="middle" font-size="12.5" fill="#636363">(may even drop)</text></svg>
<figcaption>Components of revenue and the range an nDCG gain can reach. The range depends on the label, and no label reaches searches or order value.</figcaption>
</figure>

| Label | Components it tends to move | Components it does not move |
| --- | --- | --- |
| Human relevance judgments | Click rate | Purchase rate, order value |
| Clicks | Click rate | Purchase rate, order value |
| Purchases | Click rate, purchase rate | Order value |

No label reaches the number of searches. Order value can even go down: with purchases as the label, cheap products that sell easily tend to move up.

nDCG also has limits that come from how it is computed.

- It reorders the results that were logged, so it says nothing about how users would react to a product that was never shown.
- It only looks at order, so for a search where the wanted product is not among the candidates, or where nobody clicks anything, reordering changes nothing.

When the component that decides the online KPI is one the offline metric cannot reach, the offline metric goes up and the online KPI stays where it was.

## The cases, component by component

<figure>
<svg viewBox="0 0 720 165" role="img" aria-label="The component each case failed to reach" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><rect x="10" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="85" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">Searches</text><text x="175" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="190" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="265" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">Click rate</text><text x="355" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="370" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="445" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">Purchase rate</text><text x="535" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="550" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="625" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">Order value</text><line x1="265" y1="72" x2="265" y2="92" stroke="#1c1c1c" stroke-width="1"/><text x="265" y="112" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">IKEA</text><text x="265" y="132" text-anchor="middle" font-size="12.5" fill="#636363">Many zero-click searches;</text><text x="265" y="150" text-anchor="middle" font-size="12.5" fill="#636363">reordering changes nothing</text><line x1="445" y1="72" x2="445" y2="92" stroke="#1c1c1c" stroke-width="1"/><text x="445" y="112" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">Airbnb, Booking.com</text><text x="445" y="132" text-anchor="middle" font-size="12.5" fill="#636363">Views and clicks rose,</text><text x="445" y="150" text-anchor="middle" font-size="12.5" fill="#636363">bookings did not</text><line x1="625" y1="72" x2="625" y2="92" stroke="#1c1c1c" stroke-width="1"/><text x="625" y="112" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">Airbnb</text><text x="625" y="132" text-anchor="middle" font-size="12.5" fill="#636363">Bookings and revenue</text><text x="625" y="150" text-anchor="middle" font-size="12.5" fill="#636363">grew at different rates</text></svg>
<figcaption>The component each case failed to reach.</figcaption>
</figure>

### The gain did not reach click rate

The IKEA authors went through the search logs to find out why the A/B test showed no difference. For 67% of popular searches, the zero-click rate (the share of searches with no click at all) was above 50%. When many searches get no click whatever the order is, a better order does not reach click rate, the first component.

### Clicks and views rose, purchase rate did not

In the second Airbnb experiment, long views increased and bookings did not. Booking.com names over-optimization of a proxy as one reason for the missing correlation: a model tuned to increase clicks does not necessarily increase bookings.

A metric built on click or view labels moves click rate and not purchase rate. This is the second row of the table above.

### Bookings rose, and order value moved separately

Haldar et al. (2020) report both bookings and revenue for two experiments. Switching to a two-tower architecture increased bookings by 0.6% and revenue by 0.75%. Correcting for position bias increased bookings by 0.7% and revenue by 1.8%. The booking gains are almost the same, and the revenue gains differ by more than a factor of two.

<figure>
<svg viewBox="0 0 720 225" role="img" aria-label="Booking and revenue gains in two Airbnb experiments" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="90" y1="190" x2="630" y2="190" stroke="#1c1c1c" stroke-width="1"/><rect x="200" y="142.0" width="46" height="48.0" fill="#1c1c1c"/><text x="223" y="135.0" text-anchor="middle" font-size="13.5" fill="#1c1c1c">+0.6%</text><rect x="258" y="130.0" width="46" height="60.0" fill="#9a9a9a"/><text x="281" y="123.0" text-anchor="middle" font-size="13.5" fill="#1c1c1c">+0.75%</text><text x="252" y="212" text-anchor="middle" font-size="13.5" fill="#1c1c1c">Two-tower architecture</text><rect x="450" y="134.0" width="46" height="56.0" fill="#1c1c1c"/><text x="473" y="127.0" text-anchor="middle" font-size="13.5" fill="#1c1c1c">+0.7%</text><rect x="508" y="46.0" width="46" height="144.0" fill="#9a9a9a"/><text x="531" y="39.0" text-anchor="middle" font-size="13.5" fill="#1c1c1c">+1.8%</text><text x="502" y="212" text-anchor="middle" font-size="13.5" fill="#1c1c1c">Position bias correction</text><rect x="90" y="14" width="12" height="12" fill="#1c1c1c"/><text x="108" y="25" font-size="13" fill="#1c1c1c">Bookings</text><rect x="180" y="14" width="12" height="12" fill="#9a9a9a"/><text x="198" y="25" font-size="13" fill="#1c1c1c">Revenue</text></svg>
<figcaption>Booking and revenue gains in two Airbnb experiments (Haldar et al., 2020). The booking gains are almost the same, and the revenue gains differ by more than a factor of two.</figcaption>
</figure>

Number of bookings and value per booking are separate components, so an nDCG gain on booking labels does not carry over to revenue one to one.

### The difference appeared outside what the offline metric covers

In the third Airbnb experiment, nDCG was unchanged and bookings fell. The authors point out that offline evaluation only reorders the top results that were logged, while the production system scores every listing.

### There was no room left

Booking.com gives two more reasons: there may be no value left to extract, and the old and new models may produce nearly the same output. When a component is already close to its ceiling, raising the offline metric further does not move the online KPI.

## A case where they did agree

There are also reports where the offline metric and the online KPI agreed well. Wang et al. (2023) took 113 ranking models from Amazon product search, formed 114 pairs, and checked whether the offline metric and the online experiment preferred the same model. nDCG@10 agreed with the online result for 93.9% of the 114 pairs, and for 97.0% of the 101 pairs with a significant online difference.

In this study the online KPI is purchased units, and the offline labels are also based on purchases. The label and the online KPI look at the same components, which makes agreement likely. The online KPI is not a monetary amount, so the result does not tell us whether the same holds for revenue, which includes order value.

## Cases from other domains

Search is not the only place where an offline metric improves and the online KPI does not. In each case below, the offline metric reaches only some of the components of the online KPI.

### Demand forecasting and inventory cost

In demand forecasting the offline metric is a forecast error such as MAPE or RMSE, and the online KPI is inventory cost. Theodorou et al. (2025) used the retail data of the M5 competition, split inventory cost into holding, ordering and lost-sales costs, and simulated how it relates to forecast accuracy. The link between accuracy and inventory performance is often weak and depends on the product, the ordering policy and the cost structure.

The same authors also report cases where optimizing the ordering policy helped more than improving forecast accuracy.

### Churn prediction and churn rate

In churn prediction the offline metric is classification accuracy such as AUC, and the online KPI is churn rate. For churn rate to go down, the model has to find the customers who are about to leave, and the retention offer sent to them has to work. Prediction accuracy helps only with the first.

Radcliffe and Surry (2011) describe a mobile operator whose retention campaign raised churn from 9% to 10%. Restricting the campaign to the 30% of customers on whom it worked brought churn below 8% and cut spend by 70%.

### Recommendation and viewing

Netflix never put the winning method of the Netflix Prize, which improved RMSE by 10% for a one-million-dollar award, into production. The company judged that the accuracy gain measured offline did not justify the engineering effort. Steck et al. (2021) also note that deep learning models can widen the gap between offline and online metrics.

## Designing an offline metric that tracks the online KPI

An offline metric should be designed after the online KPI has been split into components, and for the component it is meant to move.

<figure>
<svg viewBox="0 0 720 220" role="img" aria-label="Designing an offline metric that tracks the online KPI" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="10" y="22" font-size="14" font-weight="600" fill="#1c1c1c">Decompose</text><line x1="10" y1="32" x2="220" y2="32" stroke="#1c1c1c" stroke-width="1.2"/><rect x="10" y="48" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="24" y="79" font-size="15" font-weight="600" fill="#1c1c1c">1</text><text x="46" y="79" font-size="12.5" fill="#1c1c1c">Split the online KPI</text><text x="46" y="98" font-size="12.5" fill="#1c1c1c">into components</text><rect x="10" y="136" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="24" y="167" font-size="15" font-weight="600" fill="#1c1c1c">2</text><text x="46" y="167" font-size="12.5" fill="#1c1c1c">Pick the components</text><text x="46" y="186" font-size="12.5" fill="#1c1c1c">this change should move</text><line x1="115" y1="120" x2="115" y2="130" stroke="#1c1c1c" stroke-width="1"/><path d="M110 129 L115 136 L120 129 Z" fill="#1c1c1c"/><line x1="226" y1="128" x2="244" y2="128" stroke="#636363" stroke-width="1"/><path d="M243 123 L250 128 L243 133 Z" fill="#636363"/><text x="255" y="22" font-size="14" font-weight="600" fill="#1c1c1c">Design the metric</text><line x1="255" y1="32" x2="465" y2="32" stroke="#1c1c1c" stroke-width="1.2"/><rect x="255" y="48" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="269" y="79" font-size="15" font-weight="600" fill="#1c1c1c">3</text><text x="291" y="79" font-size="12.5" fill="#1c1c1c">Choose an offline metric</text><text x="291" y="98" font-size="12.5" fill="#1c1c1c">that matches them</text><rect x="255" y="136" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="269" y="167" font-size="15" font-weight="600" fill="#1c1c1c">4</text><text x="291" y="167" font-size="12.5" fill="#1c1c1c">Add guardrail metrics</text><text x="291" y="186" font-size="12.5" fill="#1c1c1c">for the other components</text><line x1="360" y1="120" x2="360" y2="130" stroke="#1c1c1c" stroke-width="1"/><path d="M355 129 L360 136 L365 129 Z" fill="#1c1c1c"/><line x1="471" y1="128" x2="489" y2="128" stroke="#636363" stroke-width="1"/><path d="M488 123 L495 128 L488 133 Z" fill="#636363"/><text x="500" y="22" font-size="14" font-weight="600" fill="#1c1c1c">Validate by experiment</text><line x1="500" y1="32" x2="710" y2="32" stroke="#1c1c1c" stroke-width="1.2"/><rect x="500" y="48" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="514" y="79" font-size="15" font-weight="600" fill="#1c1c1c">5</text><text x="536" y="79" font-size="12.5" fill="#1c1c1c">Check agreement per</text><text x="536" y="98" font-size="12.5" fill="#1c1c1c">component in A/B tests</text><rect x="500" y="136" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="514" y="167" font-size="15" font-weight="600" fill="#1c1c1c">6</text><text x="536" y="167" font-size="12.5" fill="#1c1c1c">If they disagree, revise</text><text x="536" y="186" font-size="12.5" fill="#1c1c1c">the labels or the metric</text><line x1="605" y1="120" x2="605" y2="130" stroke="#1c1c1c" stroke-width="1"/><path d="M600 129 L605 136 L610 129 Z" fill="#1c1c1c"/></svg>
<figcaption>Designing an offline metric that tracks the online KPI.</figcaption>
</figure>

1. Split the online KPI into components that multiply or add up.
2. Decide which components this change is meant to move. Search ranking can move click rate and purchase rate. It cannot move the number of searches.
3. Choose an offline metric that matches those components. Match the label to the component: to move purchase rate, use purchases as the label. To include order value, weight the gain by price.
4. Put guardrail metrics on the components you are not trying to move. For search these are the average price of the top results, the zero-click rate, and revenue through channels other than search.
5. Record the components separately in A/B tests, and check whether the offline metric and the targeted component prefer the same model.
6. If they disagree, revise the labels or the evaluation data. If they agree and the online KPI still does not move, another component is cancelling the gain, and work on that component comes first.

## References

- Haldar, M., et al. (2019). Applying Deep Learning To Airbnb Search. *KDD 2019*. [arXiv:1810.09591](https://arxiv.org/abs/1810.09591)
- Haldar, M., et al. (2020). Improving Deep Learning for Airbnb Search. *KDD 2020*. [arXiv:2002.05515](https://arxiv.org/abs/2002.05515)
- Haldar, M., et al. (2025). Beyond Pairwise Learning-To-Rank At Airbnb. [arXiv:2505.09795](https://arxiv.org/abs/2505.09795)
- Wang, X., et al. (2023). How Well do Offline Metrics Predict Online Performance of Product Ranking Models? *SIGIR 2023*.
- Agapaki, E., & Gill, A. S. (2026). Negative Data Mining for Contrastive Learning in Dense Retrieval at IKEA.com. [arXiv:2605.00353](https://arxiv.org/abs/2605.00353)
- Bernardi, L., Mavridis, T., & Estevez, P. (2019). 150 Successful Machine Learning Models: 6 Lessons Learned at Booking.com. *KDD 2019*.
- Theodorou, E., Spiliotis, E., & Assimakopoulos, V. (2025). Forecast accuracy and inventory performance: Insights on their relationship from the M5 competition data. *European Journal of Operational Research*, 322(2), 414–426.
- Theodorou, E., & Spiliotis, E. (2023). Better Forecasts or More Appropriate Stock Control Policies? *Foresight*, 68, 40–44.
- Radcliffe, N. J., & Surry, P. D. (2011). Real-World Uplift Modelling with Significance-Based Uplift Trees. *Portrait Technical Report TR-2011-1*.
- Amatriain, X., & Basilico, J. (2012). Netflix Recommendations: Beyond the 5 stars (Part 1). *Netflix Technology Blog*.
- Steck, H., et al. (2021). Deep Learning for Recommender Systems: A Netflix Case Study. *AI Magazine*, 42(3), 7–18.
