---
layout: post
title: "A/B Test Design: Minimum Detectable Effect, Randomization Unit, Stopping Rules, and Primary and Guardrail Metrics"
description: "Whether an A/B test result can be trusted is decided by the design made before the test starts. Using e-commerce search as the example, this article goes through the detectable difference and required sample size, the randomization unit, duration and stopping rules, and how to set primary and guardrail metrics."
date: 2026-12-04 01:00:00
lang: en
ref: experiment-design
permalink: /en/experiment-design/
translation: /ja/experiment-design/
translation_label: "日本語"
---

An A/B test tells you whether a change moved the KPI. Whether you can trust the result depends on what was decided before the test started. With too small a sample, a change that works comes out as "no significant difference". If you watch the result and stop partway, a change that does nothing tends to come out as "significant".

This article uses e-commerce search as the example and goes through why A/B tests are needed and what to decide before starting one.

## Why A/B tests are needed

Comparing the KPI before and after a release does not tell you the effect of the change. When a seasonal shift, a sale, or another release falls in the same period, you cannot separate how much of the KPI movement came from the change itself.

An A/B test splits users at random into two groups and applies the change to only one of them. Seasons and sales affect both groups in the same way, so the difference between the groups can be attributed to the change.

Prior expectations and offline evaluation do not replace an A/B test.

- Microsoft reports that fewer than one third of the ideas it evaluated in controlled experiments improved the metric they were meant to improve. Many changes that looked effective before they were built do not work.
- Booking.com reports finding no correlation between the improvement in the offline metrics of its machine learning models and the improvement in online outcomes. A model that is better offline does not necessarily change user behavior.

## Calculate the detectable difference first

There is a lower limit to the difference an A/B test can detect. This limit is called the minimum detectable effect (MDE). A change whose true effect is smaller than the MDE tends to come out as "no significant difference" even though it works.

The MDE can be calculated before the test from the sample size and the variability of the metric. With a significance level of 5% (two-sided) and power of 80%, the sample size $$n$$ needed per group is approximated by the formula below. Kohavi et al. present it as a rule of thumb in their book. $$\delta$$ is the difference you want to detect and $$\sigma^2$$ is the variance of the metric.

$$
n \approx \frac{16\,\sigma^2}{\delta^2}
$$

For a proportion such as conversion rate, the variance is $$\sigma^2 = p(1-p)$$, where $$p$$ is the proportion. Power of 80% means that when the true difference is $$\delta$$, the test detects it as significant four times out of five.

Suppose the conversion rate per search is 3.0% and you want to detect a difference of 0.1pt, that is, 3.0% versus 3.1%. Write the proportions as decimals and put $$p = 0.03$$ and $$\delta = 0.001$$ into the formula.

$$
\sigma^2 = 0.03 \times 0.97 = 0.0291
$$

$$
n \approx \frac{16 \times 0.0291}{0.001^2} = 465{,}600
$$

You need about 470,000 searches per group, or about 930,000 across the two groups.

The required sample size is inversely proportional to the square of $$\delta$$. Halving the difference you want to detect quadruples the sample. Detecting a difference of 0.05pt at the same conversion rate takes about 1.86 million searches per group.

Solving the formula for $$\delta$$ gives the MDE for the sample you can collect.

$$
\delta \approx \sqrt{\frac{16\,\sigma^2}{n}}
$$

If you can collect 420,000 searches per group, the calculation below gives an MDE of about 0.1pt.

$$
\delta \approx \sqrt{\frac{16 \times 0.0291}{420{,}000}} \approx 0.00105
$$

### Compare the estimated effect with the MDE

Take e-commerce search and compare the estimated effect of each change with the MDE. The conversion rate per search is 3.0%, and there are two candidate changes. The numbers below are made up for illustration and do not come from a real case.

- A corrects spelling variants to reduce searches that return no results. Searches with no results make up 4% of all searches. Assume half of them start returning results and 3.0% of those lead to a purchase. The estimated improvement in conversion rate is 4% × 0.5 × 3.0% = 0.06pt.
- B improves ranking to reduce searches that return results but get no click. These make up 46% of all searches. Assume one in ten of them gets a click and 6.0% of the clicked searches lead to a purchase. The estimated improvement is 46% × 0.1 × 6.0% = 0.28pt.

Putting each estimate in as $$\delta$$ gives the required sample size.

| Change | Estimated improvement | Searches needed per group |
| --- | --- | --- |
| B: ranking improvement | 0.28pt | about 59,000 |
| For comparison | 0.10pt | about 470,000 |
| A: spelling correction | 0.06pt | about 1.29 million |

Suppose there are 60,000 searches a day, split evenly between two groups. Two weeks gives 420,000 searches per group, so the MDE for that period is the 0.1pt calculated above. The estimate for B is above the MDE, and a two-week test can detect it. The estimate for A is below the MDE, and detecting it takes about six weeks.

<figure>
<svg viewBox="0 0 720 300" role="img" aria-label="Experiment duration and minimum detectable effect" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="70" y1="197.5" x2="690" y2="197.5" stroke="#d4d4d4" stroke-width="1"/><text x="62" y="201.5" font-size="12" fill="#636363" text-anchor="end">0.1</text><line x1="70" y1="145.0" x2="690" y2="145.0" stroke="#d4d4d4" stroke-width="1"/><text x="62" y="149.0" font-size="12" fill="#636363" text-anchor="end">0.2</text><line x1="70" y1="92.5" x2="690" y2="92.5" stroke="#d4d4d4" stroke-width="1"/><text x="62" y="96.50000000000003" font-size="12" fill="#636363" text-anchor="end">0.3</text><line x1="70" y1="40.0" x2="690" y2="40.0" stroke="#d4d4d4" stroke-width="1"/><text x="62" y="44.0" font-size="12" fill="#636363" text-anchor="end">0.4</text><text x="62" y="254" font-size="12" fill="#636363" text-anchor="end">0</text><line x1="158.6" y1="250" x2="158.6" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="158.6" y="270" font-size="12" fill="#636363" text-anchor="middle">7</text><line x1="247.1" y1="250" x2="247.1" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="247.1" y="270" font-size="12" fill="#636363" text-anchor="middle">14</text><line x1="335.7" y1="250" x2="335.7" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="335.7" y="270" font-size="12" fill="#636363" text-anchor="middle">21</text><line x1="424.3" y1="250" x2="424.3" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="424.3" y="270" font-size="12" fill="#636363" text-anchor="middle">28</text><line x1="512.9" y1="250" x2="512.9" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="512.9" y="270" font-size="12" fill="#636363" text-anchor="middle">35</text><line x1="601.4" y1="250" x2="601.4" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="601.4" y="270" font-size="12" fill="#636363" text-anchor="middle">42</text><line x1="690.0" y1="250" x2="690.0" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="690.0" y="270" font-size="12" fill="#636363" text-anchor="middle">49</text><line x1="70" y1="40" x2="70" y2="250" stroke="#1c1c1c" stroke-width="1"/><line x1="70" y1="250" x2="690" y2="250" stroke="#1c1c1c" stroke-width="1"/><line x1="247.1" y1="40" x2="247.1" y2="250" stroke="#9a9a9a" stroke-width="1" stroke-dasharray="3 3"/><text x="253.14285714285714" y="50" font-size="12" fill="#636363">2 weeks</text><line x1="70" y1="103.0" x2="690" y2="103.0" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="6 4"/><text x="686" y="97.0" font-size="12.5" fill="#1c1c1c" text-anchor="end">Estimate for B: 0.28pt</text><line x1="70" y1="218.5" x2="690" y2="218.5" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="6 4"/><text x="686" y="212.5" font-size="12.5" fill="#1c1c1c" text-anchor="end">Estimate for A: 0.06pt</text><polyline points="82.7,43.2 85.8,65.0 89.0,81.1 92.1,93.7 95.3,103.8 98.5,112.1 101.6,119.2 104.8,125.3 108.0,130.6 111.1,135.3 114.3,139.4 117.4,143.2 120.6,146.6 123.8,149.7 126.9,152.5 130.1,155.1 133.3,157.5 136.4,159.7 139.6,161.8 142.8,163.7 145.9,165.6 149.1,167.3 152.2,168.9 155.4,170.4 158.6,171.8 161.7,173.2 164.9,174.5 168.1,175.7 171.2,176.9 174.4,178.0 177.6,179.1 180.7,180.1 183.9,181.1 187.0,182.0 190.2,182.9 193.4,183.8 196.5,184.6 199.7,185.4 202.9,186.2 206.0,186.9 209.2,187.6 212.3,188.3 215.5,189.0 218.7,189.7 221.8,190.3 225.0,190.9 228.2,191.5 231.3,192.1 234.5,192.6 237.7,193.2 240.8,193.7 244.0,194.2 247.1,194.7 250.3,195.2 253.5,195.7 256.6,196.1 259.8,196.6 263.0,197.0 266.1,197.5 269.3,197.9 272.4,198.3 275.6,198.7 278.8,199.1 281.9,199.5 285.1,199.8 288.3,200.2 291.4,200.6 294.6,200.9 297.8,201.3 300.9,201.6 304.1,201.9 307.2,202.2 310.4,202.6 313.6,202.9 316.7,203.2 319.9,203.5 323.1,203.8 326.2,204.0 329.4,204.3 332.6,204.6 335.7,204.9 338.9,205.1 342.0,205.4 345.2,205.7 348.4,205.9 351.5,206.2 354.7,206.4 357.9,206.6 361.0,206.9 364.2,207.1 367.3,207.3 370.5,207.6 373.7,207.8 376.8,208.0 380.0,208.2 383.2,208.4 386.3,208.6 389.5,208.8 392.7,209.0 395.8,209.2 399.0,209.4 402.1,209.6 405.3,209.8 408.5,210.0 411.6,210.2 414.8,210.4 418.0,210.6 421.1,210.7 424.3,210.9 427.4,211.1 430.6,211.3 433.8,211.4 436.9,211.6 440.1,211.8 443.3,211.9 446.4,212.1 449.6,212.2 452.8,212.4 455.9,212.5 459.1,212.7 462.2,212.9 465.4,213.0 468.6,213.1 471.7,213.3 474.9,213.4 478.1,213.6 481.2,213.7 484.4,213.9 487.6,214.0 490.7,214.1 493.9,214.3 497.0,214.4 500.2,214.5 503.4,214.7 506.5,214.8 509.7,214.9 512.9,215.0 516.0,215.2 519.2,215.3 522.3,215.4 525.5,215.5 528.7,215.6 531.8,215.8 535.0,215.9 538.2,216.0 541.3,216.1 544.5,216.2 547.7,216.3 550.8,216.4 554.0,216.6 557.1,216.7 560.3,216.8 563.5,216.9 566.6,217.0 569.8,217.1 573.0,217.2 576.1,217.3 579.3,217.4 582.4,217.5 585.6,217.6 588.8,217.7 591.9,217.8 595.1,217.9 598.3,218.0 601.4,218.1 604.6,218.2 607.8,218.3 610.9,218.4 614.1,218.5 617.2,218.6 620.4,218.6 623.6,218.7 626.7,218.8 629.9,218.9 633.1,219.0 636.2,219.1 639.4,219.2 642.6,219.3 645.7,219.3 648.9,219.4 652.0,219.5 655.2,219.6 658.4,219.7 661.5,219.8 664.7,219.8 667.9,219.9 671.0,220.0 674.2,220.1 677.3,220.1 680.5,220.2 683.7,220.3 686.8,220.4 690.0,220.5" fill="none" stroke="#1c1c1c" stroke-width="2.2"/><circle cx="95.3" cy="103.0" r="4" fill="#1c1c1c"/><circle cx="614.1" cy="218.5" r="4" fill="#1c1c1c"/><circle cx="247.1" cy="194.7" r="4" fill="#1c1c1c"/><text x="255.14285714285714" y="186.72342268193518" font-size="12.5" fill="#1c1c1c">MDE at 2 weeks: about 0.1pt</text><text x="103.3061224489796" y="121.0" font-size="12.5" fill="#1c1c1c">2 days</text><text x="614.0816326530612" y="238.5" font-size="12.5" fill="#1c1c1c" text-anchor="middle">43 days</text><text x="380.0" y="292" font-size="12.5" fill="#636363" text-anchor="middle">Experiment duration (days)</text><text x="18" y="20" font-size="12.5" fill="#636363">MDE (pt)</text></svg>
<figcaption>Experiment duration and MDE, with 60,000 searches a day and a conversion rate of 3.0%. Running four times as long only halves the MDE.</figcaption>
</figure>

Testing a change whose estimate is below the MDE as it is will most likely end in "no significant difference". That result does not tell you whether the change has no effect or has an effect the test could not detect. Before starting, decide which of the following to do.

- Run longer, or assign a larger share of traffic to the change, to secure the sample.
- Compare only the searches the change reaches, as described in the next section.
- Skip the test. A change whose estimate is small relative to the target is low priority even if it could be detected.

The effect estimate is useful not only for choosing a change but also for judging whether a test is feasible. How to build the estimate is covered in [the article on sizing the problem](/blog/en/problem-first-solution/).

### Compare only the searches the change reaches

Change A alters the result only for searches that return nothing in the current system, which is 4% of all searches. The other 96% return the same results in both groups. That 96% adds no difference between the groups and only adds variability.

Restricting the analysis to the searches the change reaches makes the difference easier to detect. In the control group, searches with no results do not lead to a purchase, so their conversion rate is 0%. In the treatment group, half of them return results and 3.0% of those convert under the assumption above, so the conversion rate is 0.5 × 3.0% = 1.5%. At the same significance level and power, detecting this difference takes about 500 no-result searches per group. That corresponds to about 13,000 searches overall, roughly one hundredth of what the comparison over all searches needs.

To restrict the analysis, you must be able to tell, for searches in the treatment group too, whether the current system would have returned nothing. Log the result count of the current system in the treatment group as well.

Detecting the difference this way does not change the effect on the overall KPI, which stays at 0.06pt. The judgment that the problem is small remains, separately from whether the effect can be detected.

## Choose the randomization unit

### Assign by user, session, or search

There are three candidate units for assigning A and B: user, session, and search.

| Unit | Advantage | Caveat |
| --- | --- | --- |
| User | The same person keeps the same experience. Behavior over several days can be measured | Fewer units |
| Session | More units | The same person experiences both groups. Effects of an earlier session carry over |
| Search | The most units | Cannot be used for changes users notice. Hard to link to a purchase that happens later |

Changes that users notice, such as the look of a page, are assigned by user.

Keep the unit of assignment and the unit of analysis the same. If you assign by user and compute conversion rate per search, searches by the same user are not independent, and the variance computed with the formula above is smaller than the real one. Chance differences are then more likely to be judged significant. When the units differ, compute the variance with the delta method or the bootstrap.

The table in the previous chapter shows the counts for assignment by search. For assignment by user, recalculate with the variance of the per-user values.

### When the groups affect each other

An A/B test assumes that the assignment of one user does not affect the outcome of another. In services where users share inventory or supply, this assumption breaks.

Suppose bookings by the treatment group increase in a lodging marketplace. Those listings can no longer be booked by the control group, and control bookings fall. The difference between the groups contains both the increase in treatment and the decrease in control, and the effect looks larger than it is.

Holtz et al. ran user-level assignment and cluster-level assignment at the same time on Airbnb and compared them. Of the effect estimated with user-level assignment, 32.6% was bias caused by interference between the groups.

There are two countermeasures.

- Cluster randomization groups units that are likely to affect each other and assigns them together. The Airbnb experiment clustered similar listings. Bias goes down, but with fewer units, power goes down too.
- A switchback test uses a pair of region and time window as the unit and switches the change on and off. DoorDash uses it to compare ways of assigning orders to couriers, because splitting the couriers in one region into two groups would let each group affect the other's outcome. A switchback test cannot measure effects that persist across time windows or the process of users getting used to a change.

### Interleaving for comparing rankings

For comparing search or recommendation rankings, interleaving is available. It mixes the results of two rankings into one list, shows it to the same user, and counts which ranking the chosen results came from. Because the comparison happens within the same user, variability between users cancels out.

Netflix reports that interleaving reached the same power with less than one hundredth of the users an A/B test needed.

Interleaving only tells you which results are more likely to be chosen. It cannot measure KPIs such as purchase amount or retention. Netflix narrows down many candidates with interleaving and runs A/B tests only on the ones that remain. It also serves to check, with little traffic, whether a ranking that improved in offline evaluation is preferred by real users.

<figure>
<svg viewBox="0 0 720 246" role="img" aria-label="User-level assignment, switchback, and interleaving" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="120.0" y="20" font-size="14" fill="#1c1c1c" text-anchor="middle" font-weight="600">User-level assignment</text><rect x="12" y="32" width="216" height="150" fill="#f5f5f3" stroke="#b8b8b8" stroke-width="1"/><text x="120.0" y="202" font-size="12" fill="#636363" text-anchor="middle">Each user gets A or B</text><text x="360.0" y="20" font-size="14" fill="#1c1c1c" text-anchor="middle" font-weight="600">Switchback</text><rect x="252" y="32" width="216" height="150" fill="#f5f5f3" stroke="#b8b8b8" stroke-width="1"/><text x="360.0" y="202" font-size="12" fill="#636363" text-anchor="middle">Switch per region (R) and time window</text><text x="600.0" y="20" font-size="14" fill="#1c1c1c" text-anchor="middle" font-weight="600">Interleaving</text><rect x="492" y="32" width="216" height="150" fill="#f5f5f3" stroke="#b8b8b8" stroke-width="1"/><text x="600.0" y="202" font-size="12" fill="#636363" text-anchor="middle">Mix results from A and B in one list</text><circle cx="45" cy="62" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="75" cy="62" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="105" cy="62" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="135" cy="62" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="165" cy="62" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="195" cy="62" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="45" cy="107" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="75" cy="107" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="105" cy="107" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="135" cy="107" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="165" cy="107" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="195" cy="107" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="45" cy="152" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="75" cy="152" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="105" cy="152" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="135" cy="152" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="165" cy="152" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="195" cy="152" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><text x="286" y="69" font-size="11.5" fill="#636363" text-anchor="end">R1</text><rect x="292" y="52" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="319" y="52" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="346" y="52" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="373" y="52" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="400" y="52" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="427" y="52" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="286" y="99" font-size="11.5" fill="#636363" text-anchor="end">R2</text><rect x="292" y="82" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="319" y="82" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="346" y="82" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="373" y="82" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="400" y="82" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="427" y="82" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="286" y="129" font-size="11.5" fill="#636363" text-anchor="end">R3</text><rect x="292" y="112" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="319" y="112" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="346" y="112" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="373" y="112" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="400" y="112" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="427" y="112" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><line x1="292" y1="150" x2="452" y2="150" stroke="#1c1c1c" stroke-width="1"/><path d="M450 146 L458 150 L450 154 Z" fill="#1c1c1c"/><text x="373" y="168" font-size="11.5" fill="#636363" text-anchor="middle">Time</text><text x="526" y="56.0" font-size="11.5" fill="#636363" text-anchor="end">#1</text><rect x="534" y="42.0" width="150" height="18" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="55.5" font-size="11.5" fill="#ffffff" text-anchor="middle">From B</text><text x="526" y="78.5" font-size="11.5" fill="#636363" text-anchor="end">#2</text><rect x="534" y="64.5" width="150" height="18" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="78.0" font-size="11.5" fill="#1c1c1c" text-anchor="middle">From A</text><text x="526" y="101.0" font-size="11.5" fill="#636363" text-anchor="end">#3</text><rect x="534" y="87.0" width="150" height="18" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="100.5" font-size="11.5" fill="#ffffff" text-anchor="middle">From B</text><text x="526" y="123.5" font-size="11.5" fill="#636363" text-anchor="end">#4</text><rect x="534" y="109.5" width="150" height="18" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="123.0" font-size="11.5" fill="#1c1c1c" text-anchor="middle">From A</text><text x="526" y="146.0" font-size="11.5" fill="#636363" text-anchor="end">#5</text><rect x="534" y="132.0" width="150" height="18" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="145.5" font-size="11.5" fill="#1c1c1c" text-anchor="middle">From A</text><text x="526" y="168.5" font-size="11.5" fill="#636363" text-anchor="end">#6</text><rect x="534" y="154.5" width="150" height="18" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="168.0" font-size="11.5" fill="#ffffff" text-anchor="middle">From B</text><rect x="270" y="222" width="14" height="14" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><text x="290" y="234" font-size="12.5" fill="#1c1c1c">A (current)</text><rect x="382" y="222" width="14" height="14" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><text x="402" y="234" font-size="12.5" fill="#1c1c1c">B (new)</text></svg>
<figcaption>Ways of assigning. A switchback assigns A and B to pairs of region and time window; interleaving assigns them to positions within a list.</figcaption>
</figure>

## Decide the duration and the stopping rule

### Make the duration a multiple of one week

The mix of users and their behavior differ between weekdays and weekends. Even when the required sample arrives in three days, run for at least a week. Make the duration a multiple of one week so that every day of the week appears the same number of times.

Two more things matter when setting the duration.

- Right after a change, clicks may rise because it is new or fall because users are not used to it. Line up the effect by day and judge on the value after it settles.
- During a sale or a large promotion, the mix of users and their behavior differ from normal. The result from that period may not hold in normal times, so avoid the overlap or extend the test to include a normal period.

### Do not watch the result and stop partway

The 5% significance level holds when you test once, at the point where the planned sample size is reached. If you look every day and stop when the result becomes significant, the share of ineffective changes judged "significant" goes up.

Even between two groups with no difference, the observed difference moves up and down by chance from day to day. When you test once, the chance of being over the threshold at that moment is 5%. When you test every day, crossing the threshold once at any point in the period is enough to be called "significant", so the share is above 5%.

Armitage et al. calculated the share judged significant when two groups with no difference are tested repeatedly at equal intervals and the test stops the first time it is significant. With one test it stays at 5%. It rises to 14.2% with five tests, 19.3% with ten, and 24.8% with twenty. Testing a two-week experiment every day means judging an ineffective change "significant" roughly one time in five.

<figure>
<svg viewBox="0 0 720 250" role="img" aria-label="Number of looks and the false positive rate" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="90" y1="171.7" x2="690" y2="171.7" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="175.66666666666666" font-size="12" fill="#636363" text-anchor="end">5%</text><line x1="90" y1="143.3" x2="690" y2="143.3" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="147.33333333333334" font-size="12" fill="#636363" text-anchor="end">10%</text><line x1="90" y1="115.0" x2="690" y2="115.0" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="119.0" font-size="12" fill="#636363" text-anchor="end">15%</text><line x1="90" y1="86.7" x2="690" y2="86.7" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="90.66666666666667" font-size="12" fill="#636363" text-anchor="end">20%</text><line x1="90" y1="58.3" x2="690" y2="58.3" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="62.333333333333314" font-size="12" fill="#636363" text-anchor="end">25%</text><line x1="90" y1="30.0" x2="690" y2="30.0" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="34.0" font-size="12" fill="#636363" text-anchor="end">30%</text><rect x="130" y="171.7" width="64" height="28.3" fill="#9a9a9a"/><text x="162" y="164.66666666666666" font-size="13" fill="#1c1c1c" text-anchor="middle">5.0%</text><text x="162" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">1</text><rect x="246" y="153.0" width="64" height="47.0" fill="#1c1c1c"/><text x="278" y="145.96666666666667" font-size="13" fill="#1c1c1c" text-anchor="middle">8.3%</text><text x="278" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">2</text><rect x="362" y="119.5" width="64" height="80.5" fill="#1c1c1c"/><text x="394" y="112.53333333333333" font-size="13" fill="#1c1c1c" text-anchor="middle">14.2%</text><text x="394" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">5</text><rect x="478" y="90.6" width="64" height="109.4" fill="#1c1c1c"/><text x="510" y="83.63333333333334" font-size="13" fill="#1c1c1c" text-anchor="middle">19.3%</text><text x="510" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">10</text><rect x="594" y="59.5" width="64" height="140.5" fill="#1c1c1c"/><text x="626" y="52.46666666666667" font-size="13" fill="#1c1c1c" text-anchor="middle">24.8%</text><text x="626" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">20</text><line x1="90" y1="171.7" x2="690" y2="171.7" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="6 4"/><line x1="90" y1="200" x2="690" y2="200" stroke="#1c1c1c" stroke-width="1"/><text x="390" y="242" font-size="12.5" fill="#636363" text-anchor="middle">Number of times the result is tested</text></svg>
<figcaption>Share of comparisons judged significant at least once when two groups with no difference are tested repeatedly at equal intervals. The dashed line is the chosen significance level. Values from Armitage et al. (1969).</figcaption>
</figure>

There are two countermeasures.

- Fix the duration and sample size in advance and do not test the primary metric until then. Along the way, look only at the guardrail metrics and the assignment ratio described in the next chapter.
- If you may stop early, use a test that keeps the false positive rate however many times you look. A group sequential test fixes the number of looks and the threshold for each in advance. The always-valid p-values proposed by Johari et al. keep the false positive rate whenever you look, and are implemented in Optimizely's experimentation platform.

Both group sequential tests and always-valid p-values need a larger sample to detect the same difference than a single test does.

## Set primary and guardrail metrics and check the assignment

### Use one metric for the decision

If you line up many metrics and call the test a success when any one is significant, each metric adds another chance of a false positive. Testing 20 metrics at the 5% level gives one significant metric on average even when the change does nothing.

Before the test, sort the metrics by role.

- The primary metric decides whether the change ships. Keep it to one, and calculate the required sample size with it.
- Guardrail metrics are numbers that must not get worse, such as page load time, error rate, and return rate. Decide how much degradation is acceptable and the threshold at which the test is stopped.
- Supporting metrics are for interpreting the result. Record the components of the primary metric, such as click-through rate, purchase rate, and order value. They are not used for the ship decision.

If the decision should balance several metrics, combine them with weights into one metric and make that the primary metric. Kohavi et al. call this the OEC (Overall Evaluation Criterion). Fix the weights before the test.

### Check the experiment system with an A/A test

An A/A test serves the same thing to both groups. Since there is known to be no difference, checking whether the result says so tests the assignment and the analysis pipeline. Run one before starting to use a new experimentation platform or a new metric.

An A/A test checks three things.

- Whether the assignment ratio matches the setting. If the ratio is off even though both groups get the same thing, the problem is in the assignment or in log collection.
- Whether the share of significant results matches the significance level. Across repeated A/A tests about 5% should be significant. If more are, the variance is being underestimated. This tends to happen when the unit of assignment and the unit of analysis differ.
- How large the variance of the metric is. This gives the $$\sigma^2$$ for the sample size formula from real data.

Kohavi et al. describe re-splitting past data many times to repeat A/A tests and checking that the p-values are evenly distributed. This checks the analysis pipeline without using live traffic.

### Check the assignment ratio in every test

Even after an A/A test has checked the system, the ratio can be off in an individual test. A sample ratio mismatch (SRM) is the state where traffic was split evenly but the counts left in the analysis are not even.

Suppose the setting should give 50,000 each and 50,500 and 49,500 remain. The gap is only 1%, but the p-value of a chi-squared test is about 0.002, which is unlikely to be chance. Data from particular users or particular situations is probably missing from one group. Causes include errors that occur in only one group, drop-off from redirects, and uneven bot filtering.

In a test with an SRM, the remaining data is not under the same conditions in the two groups, so do not use the metric difference for the decision. Find the cause first. According to Fabijan et al., about 6% of A/B tests at Microsoft show an SRM.

## What to write down before the test starts

Before the test, write the following items in a document. This prevents changing the metric or the threshold to suit the result after seeing it.

| Item | What to write |
| --- | --- |
| Hypothesis and estimate | Which problem the change addresses and how much the primary metric is estimated to move |
| Primary metric | The one metric used for the decision, and the unit of analysis |
| MDE and sample size | The sample size that can detect the estimated effect, and the calculation |
| Randomization unit | User, session, search, cluster, or time window. Whether the groups affect each other |
| Duration | A number of days that is a multiple of one week. Any overlapping sale or promotion |
| Stopping rule | When the result is tested. The test used if stopping early is allowed |
| Guardrail metrics | Acceptable degradation and the threshold for stopping the test |
| Checks | A/A test result. SRM test. Share of traffic the change reached |
| Decision per outcome | Which results lead to shipping, not shipping, or further investigation |

## References

- Kohavi, R., Tang, D., & Xu, Y. (2020). Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing. *Cambridge University Press*.
- Deng, A., Knoblich, U., & Lu, J. (2018). Applying the Delta Method in Metric Analytics: A Practical Guide with Novel Ideas. *KDD 2018*.
- Holtz, D., et al. (2025). Reducing Interference Bias in Online Marketplace Experiments Using Cluster Randomization: Evidence from a Pricing Meta-Experiment on Airbnb. *Management Science*.
- Kastelman, D., & Ramesh, R. (2018). Switchback Tests and Randomized Experimentation Under Network Effects at DoorDash. *DoorDash Engineering Blog*.
- Netflix Technology Blog (2017). Innovating Faster on Personalization Algorithms at Netflix Using Interleaving.
- Johari, R., Koomen, P., Pekelis, L., & Walsh, D. (2017). Peeking at A/B Tests: Why It Matters, and What to Do About It. *KDD 2017*.
- Kohavi, R., et al. (2009). Online Experimentation at Microsoft.
- Bernardi, L., Mavridis, T., & Estevez, P. (2019). 150 Successful Machine Learning Models: 6 Lessons Learned at Booking.com. *KDD 2019*.
- Armitage, P., McPherson, C. K., & Rowe, B. C. (1969). Repeated Significance Tests on Accumulating Data. *Journal of the Royal Statistical Society, Series A*, 132(2), 235–244.
- Fabijan, A., et al. (2019). Diagnosing Sample Ratio Mismatch in Online Controlled Experiments: A Taxonomy and Rules of Thumb for Practitioners. *KDD 2019*.
