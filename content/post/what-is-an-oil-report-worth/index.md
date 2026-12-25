---
title: "What Is an Oil Report Worth? A Worked Example"
description: "Companion to “What Should an Investor Learn?”: a €1 million portfolio, competing reports, and the highest price worth paying for each."
slug: "what-is-an-oil-report-worth"
author: "Aurélien Giroux"
draft: false
date: 2026-12-25
math: true
build:
  list: never
categories:
  - Finance
  - Mathematics
  - Data Science
---

How much could the supplier of a forecast of Middle Eastern oil exports charge an investor with €1 million to divide between oil producers, airlines and cash? In the calculation that follows, the answer depends in part on the terms offered by a competitor from whom the investor will buy nothing.

Were the forecast, priced at €8,000, the only one on offer, the investor could pay as much as €38,269 for it. If a more accurate one were also available for €30,000, the first supplier could charge at most €15,001, since the investor would then have the option of paying more for a better basis on which to invest. An offer that is finally declined can impose so severe a limit on the price of the one accepted because the investor judges each by what can be earned on the capital left after paying for it.

This application of [*What Should an Investor Learn?*](https://aurelien-giroux.github.io/blog-finance/p/what-should-an-investor-learn/) uses constructed returns and forecasts and allows the purchase of at most one of the two supply reports. The [accompanying programs](https://github.com/aurelien-giroux/investor-learning-example) reproduce the portfolio weights and the valuations.

## The event to be forecast

A reduction in production may cause no loss of exports if producers release oil from storage or if domestic consumption falls. Even an observed fall in shipments may owe as much to a decline in orders as to the interruption of deliveries, with quite different implications for the price at which producers elsewhere can sell their oil. Kilian, writing on the crude oil market, distinguishes shocks to crude oil supply from changes in world demand for industrial commodities and in demand specific to oil. In their study of US real stock returns, Kilian and Park find that even the response of petroleum and natural gas shares depends on the origin of the price increase. In their estimates these shares gain following an unexpected expansion of global demand, whereas their cumulative response to an adverse oil supply shock is eventually negative.[1]

A forecast intended to distinguish an interruption of deliveries from a loss of orders must therefore specify what would have been shipped had delivery remained possible. An *export shortfall* will here mean that disruptions reduce the crude shipments of a specified group of exporters by at least one million barrels a day, on average over the coming quarter, relative to what they would otherwise have shipped. As only actual shipments appear in the export statistics, the missing quantity must be estimated from the dates of outages, outstanding orders, cancellations and changes in inventories. Any error in this reconstruction may consequently be charged to the forecaster, or credited as a success.

Even a correct diagnosis of the shortfall would leave the investor to establish how a quarter’s disruption affects the value of the shares over a year at the prices paid for them. The calculation assumes that the producers outside the affected region can maintain deliveries and sell enough oil at higher prices to benefit, while the airlines bear fuel costs they have neither hedged nor passed on in full to passengers. Both groups suffer in a broader contraction. The exposure assumed for these particular producers would require evidence about their contracts and capacity, especially in view of the industry results just cited.

## The portfolio with and without a report

To price the opportunity to act on a forecast of such a shortfall, suppose the investor may place up to 60% of the capital in each of two baskets, one of shares in producers outside the affected region and the other of airline shares, leaving any balance in cash at zero interest. Borrowing and short sales are excluded, and the one-year returns below are net of assumed trading costs.

The investor assigns probabilities of 35% to a shortfall and 20% to a broader contraction. Treating the events as independent gives the four probabilities in the table, although in practice a disruption might itself contribute to a contraction or the two events might have a common cause.

| Outcome over the investment horizon | Probability | Producer basket | Airline basket |
|---|---:|---:|---:|
| Export shortfall, no broader contraction | 28% | +22% | −14% |
| Export shortfall, broader contraction | 7% | −2% | −38% |
| No shortfall, no broader contraction | 52% | −2% | +18% |
| No shortfall, broader contraction | 13% | −26% | −6% |

The producer and airline baskets offer expected returns of 1.6% and 2.0% respectively, yet the higher average return on airlines is of little comfort in the event of a shortfall. Precisely when the airlines suffer from the interruption of deliveries, the producers fare better than they otherwise would, so that holding both baskets limits the loss. To allow for a loss weighing more heavily than a gain of the same size, suppose the investor maximises the expected logarithm of final wealth. The resulting portfolio allocates 51.6% to producers and 48.4% to airlines, leaving nothing in cash.

Diversification affords little protection against a broader contraction, in which the mixed portfolio loses about 19% with a shortfall and about 16% without one. It does, however, afford considerable protection against a mistake about oil supplies, and it is this advantage that the investor would relinquish by concentrating the investment in whichever industry the forecast favoured.

Whether the forecast warrants such a concentration depends on how much can be inferred from it before the investor places an order. Suppose the €8,000 report arrives in time to trade at the original prices and warns in 80% of shortfalls, giving the all-clear in 80% of other cases. As the probability of either error is the same in a contraction as in its absence, and the two events are independent, the report leaves the probability of a contraction unchanged.

A warning nevertheless raises the probability of a shortfall from 35% to about 68.3%, while an all-clear lowers it to about 11.9%. In either case the resulting preference for one basket is so pronounced that the investor buys as much of it as the 60% limit permits, as the following allocations of the capital remaining after fees show.

| Information available | Producers | Airlines | Cash |
|---|---:|---:|---:|
| No report | 51.6% | 48.4% | 0% |
| Supply warning | 60% | 0% | 40% |
| Supply all-clear | 0% | 60% | 40% |

As either answer lowers the expected return on the other basket too far below zero for its protection to be worth having, the balance of 40% goes into cash, and the investor already has some protection against a broader contraction. This will affect the price worth paying for an independent assessment of that risk.

## The price of a report paid in advance

Howard considered a bidder who was uncertain of a cost, and valued advance knowledge of that cost by what the bidder stood to gain from revising the bid.[2] Here the investor can revise the allocation on evidence that is itself fallible. Before any fee is deducted, the alternative to buying the mixed portfolio outright is to hold producers and cash after a warning, which occurs with probability 41%, and airlines and cash after an all-clear, which occurs with probability 59%.

To express the advantage of this freedom in money, each policy can be valued at the sum which, received for certain at the end of the year, would give the same expected logarithm of wealth. This *certainty equivalent* rises from approximately €1,012,806 for the mixed portfolio to €1,053,108 with the 80% report supplied free of charge.

The difference of €40,302 would be the gain in certainty equivalent at the end of the year, whereas the supplier must be paid out of the initial €1 million. Since reducing the investment by a given proportion reduces every possible final sum in the same proportion, the investor can part with at most €38,269 and still match the original €1,012,806. At the asking price of €8,000 the certainty equivalent is about €1,044,683.

The competing report, delivered at the same time and correct in 90% of cases in each export state, would justify a fee of about €52,914 against the same unaided investment. The extra accuracy thus raises the ceiling by some €14,600, while the asking price, at €30,000, is €22,000 higher. The better forecast consequently leaves the investor with a certainty equivalent of €1,037,310, against €1,044,683 for its rival.

The preference for the cheaper report rests on the accuracy claimed for it. If the report proves correct only 60% of the time in each state, its maximum fee falls to about €8,298, leaving little margin even at €8,000. Nor would a record of 80% correct answers overall establish the report’s value, since the same proportion can be obtained by detecting every shortfall at the cost of a false alarm in about 31% of other periods, or by detecting only 60% of them while raising a false alarm in about 9%. The first record would justify about €45,000 and the second about €31,500. To account for a difference of some €13,500 the investor needs the frequencies of missed shortfalls and false alarms separately.

There is nevertheless a price above which the investor can dispense with an examination of the record, because a report that bears on the export event alone cannot be worth more than certain knowledge of that event. An investor who had this knowledge could always imitate the report, choosing between a warning and an all-clear at random with the supplier’s probabilities for the event in question and placing exactly the orders prescribed for the resulting answer. Provided the report conveys nothing further about the economy once the export event is known, this procedure reproduces the joint distribution of orders and outcomes. It follows from Blackwell’s comparison of experiments that with the same trading opportunities the investor can do at least as well with certain knowledge.[3] Since this remains true when both are offered at the same fee, whatever that fee may be, the €67,335 payable for perfect knowledge of the shortfall sets an upper bound on the price of any such report bought alone.

<details>
<summary><strong>Portfolio choice and the maximum fee payable in advance</strong></summary>

Let \(\theta\) index the four rows of the return table and let \(p_\theta\) be their prior probabilities. The vector \(r_\theta\in\mathbb R^2\) contains the two net risky returns. Portfolio weights belong to

$$
\mathcal W=\{w\in\mathbb R^2:0\le w_i\le0.6,\quad w_1+w_2\le1\}.
$$

The remainder is cash. For capital \(B>0\), final wealth is \(B(1+w^\top r_\theta)\). Because it is linear in \(w\), its minimum over \(\mathcal W\) is attained at a vertex of the polygon. The smallest value of \(1+w^\top r_\theta\) is 0.764, at \(w=(0.4,0.6)\) in the second row. Final wealth is therefore positive for every feasible portfolio. Under a probability vector \(p\), write

$$
\begin{aligned}
F_p(w)&=\sum_\theta p_\theta\ln(1+w^\top r_\theta),\\
g(p)&=\max_{w\in\mathcal W}F_p(w).
\end{aligned}
$$

Each term of \(F_p\) is concave in \(w\). The gradient and Hessian are

$$
\begin{aligned}
\nabla F_p(w)&=\sum_\theta\frac{p_\theta r_\theta}{1+w^\top r_\theta},\\
\nabla^2F_p(w)&=-\sum_\theta\frac{p_\theta r_\theta r_\theta^\top}{(1+w^\top r_\theta)^2}.
\end{aligned}
$$

If \(p\) gives positive probability to two states whose return vectors are linearly independent, the Hessian is negative definite and the optimal weights are unique. Any two rows of this table qualify, so every posterior met in the example has a unique optimum except those that put all probability on a single row. For such a posterior \(F_p\) is concave but not strictly concave, and uniqueness has to be checked directly. Here it holds because each single row’s linear return is maximised at one vertex.

Concavity also gives a computable optimality check. For a feasible \(w\),

$$
0\le g(p)-F_p(w)\le\max_{v\in\mathcal W}\nabla F_p(w)^\top(v-w),
$$

and the maximum on the right is attained at one of the five vertices. The bound certifies the objective value of a numerical solution. Bounding the error in the weights themselves would also require a lower bound on the curvature of \(F_p\).

An information channel \(\kappa\) specifies the probability \(\kappa(s\mid\theta)\) of each possible report \(s\) in each state. Its message probabilities and posteriors are

$$
\pi_s=\sum_\theta p_\theta\kappa(s\mid\theta),
\qquad
p_\theta^s=\frac{p_\theta\kappa(s\mid\theta)}{\pi_s},
$$

for messages with \(\pi_s>0\). Reoptimisation after each report gives

$$
g_\kappa=\sum_s\pi_s g(p^s),\qquad g_0=g(p).
$$

For the supply report, \(\Pr(\text{warning})=0.35(0.8)+0.65(0.2)=0.41\). The posterior shortfall probabilities are \(0.28/0.41\) after a warning and \(0.07/0.59\) after an all-clear.

A fixed fee \(k\) is paid before investing and reduces capital to \(B-k\). Final wealth becomes \((B-k)(1+w^\top r_\theta)\), so the expected log final wealth is

$$
J_\kappa(k)=\ln(B-k)+g_\kappa .
$$

The fee shifts the objective by a constant and leaves the optimal weights unchanged. That separation uses four assumptions: the position limits are fractions of the capital remaining after the fee, the fee is fixed and paid before investing, the investor has no other wealth or liabilities, and buying the report does not move prices. Without the report \(J_0=\ln B+g_0\). The maximum fee, in the sense of willingness to pay, solves \(J_\kappa(k)=J_0\):

$$
k_\kappa^*=B\left[1-\exp(g_0-g_\kappa)\right].
$$

Here \(g_0\simeq0.01272503\) and \(g_\kappa\simeq0.05174589\) for the 80% report. Equivalently, the gross certainty equivalents are approximately 1.01280633 and 1.05310810 times initial capital, and \(k_\kappa^*\simeq38{,}269\). The ceiling is \(B\) times one minus the ratio of the two certainty equivalents, not their difference.

The same separation holds for any utility given by a power or the logarithm of wealth (constant relative risk aversion), with \(\exp(g)\) replaced by the certainty equivalent per unit of capital. If a limit were fixed in euros, or the investor had outside income or liabilities, the fee could change the optimal weights. The general definition is then

$$
k_\kappa^*=\sup\{k\ge0:J_\kappa(k)\ge J_0\},
$$

with every cost included in final wealth before utility is evaluated, and the fee and the allocation must be solved jointly.

The same formulas apply when the reliability of the report is itself uncertain. Suppose that with probability \(\lambda_a\), independent of \(\theta\), it is generated by channel \(\kappa_a\). The investor’s joint law of state and message is then \(p_\theta\bar\kappa(s\mid\theta)\) with \(\bar\kappa=\sum_a\lambda_a\kappa_a\), so a single report is valued as if it were \(\bar\kappa\). If the investor cannot tell whether the €8,000 report is 60% or 80% reliable and regards the two as equally likely, it is worth what a 70% report would be worth, about €23,399. The argument needs the reliability to remain unobserved when the portfolio is chosen and to affect nothing but the report. Two reports sharing an uncertain reliability can remain dependent given \(\theta\), so multiplying two copies of \(\bar\kappa\) can give the wrong joint channel (second box).

For the upper bound stated in the text, observe that any channel whose law depends on \(\theta\) only through the export state can be produced from perfect knowledge of the export state by adding noise that does not depend on \(\theta\). Blackwell’s theorem then implies that its gross value cannot exceed that of perfect export knowledge, under the same actions and payoffs.[3] Perfect export knowledge is worth €67,335 to this investor, which therefore bounds the fee for every report of that kind bought alone.

</details>

## When the market learns first

The ceiling of €38,269 for the 80% report bought alone supposes that it arrives in time to trade at the original prices. Suppose instead that the report takes a week to arrive and must be paid for when ordered. A public announcement might settle the export question in the meantime, so that by the time of delivery the news of a disruption might already have made producer shares dearer and airline shares cheaper. An investor who declines the report then has a choice between investing at once and waiting in cash for a week in the hope of learning the outcome free of charge.

Once the news is public the report has nothing to add, and the price adjustment affects the subscriber and the investor who has waited in exactly the same way. It therefore drops out of the comparison between them, leaving a gain from subscribing only when the news fails to arrive and trading terms are unchanged. If the probability of an announcement is 50%, independently of the export state and of what the report would say, the maximum fee falls to about €19,300. With a 25% chance of news it falls to about €28,800.

This comparison determines the fee so long as waiting in cash is at least as good as investing at once without the report. The condition is met here whether the movement in prices removes the whole or only half of the change that the news has made in the expected return on each basket. Nor is there any gain from buying part of the position early, even if it could later be adjusted without cost, since under either assumption neither basket is expected to appreciate before delivery.

An early copy delivered to another client can have much the same effect. If the client’s orders reveal the answer through prices, a subscriber yet to trade has lost the advantage of knowing the answer even though the export outcome itself remains uncertain. Under the same conditions an even chance of such disclosure again reduces the ceiling to about €19,300.

## A second report that changes nothing

Even when the forecast remains private and the original prices are available, the purchase of one report can deprive another of its value. Consider a €5,000 forecast of the broader contraction, accurate in four cases out of five in each state. As contractions account for only 20 cases in a hundred, 16 correct warnings would be matched by 16 false alarms in the other 80 cases, so that only half the warnings would be borne out.

A probability of contraction of one half is nevertheless sufficient to justify remaining entirely in cash in the absence of other information. Since an all-clear would favour an allocation close to the original mixture, the option of retreating into cash gives the report a value of about €20,216 on its own. To decide whether to order it alongside either supply forecast before any results arrive, suppose initially that within each of the four outcomes a mistake by one forecaster leaves the other’s chances of being right unchanged.

After either answer from the 80% supply report, the allocation already includes 40% in cash. Even a warning of contraction would leave the investor willing to commit the remaining 60% to producers after a supply warning or to airlines after a supply all-clear. Buying the second report would therefore mean making the same investments with €5,000 less capital.

Without the 60% limit, a contraction warning would reduce the holding of producers from 100% to about 86%, or that of airlines from 100% to about 79%, adjustments that would justify a fee of only about €170. As both reduced holdings still exceed 60%, neither adjustment is available while the limit applies. A more reliable warning could carry the desired holding below that limit, and at 90% accuracy the contraction forecast would justify a fee of up to about €5,500 even with the limit in force. At the original rates of 80%, the following comparison of all available purchases shows just how much the investor would sacrifice by ordering both reports.

| Information purchased | Fee | Certainty equivalent of final wealth, after the fee |
|---|---:|---:|
| None | €0 | €1,012,806 |
| 80% supply report | €8,000 | €1,044,683 |
| 90% supply report | €30,000 | €1,037,310 |
| 80% contraction report | €5,000 | €1,028,535 |
| Both 80% reports | €13,000 | €1,039,418 |
| 90% supply and 80% contraction reports | €35,000 | €1,031,963 |

Although the contraction report adds nothing to the 80% supply forecast, it remains an alternative to buying it. Its availability at €5,000 would therefore suffice, even in the absence of the other supply forecast, to lower the first supplier’s ceiling from €38,269 to about €23,334. The more demanding comparison is with the 90% supply report, which leaves the investor a certainty equivalent of €1,037,310. At the quoted prices the cheaper report improves on that sum by €7,373. Since each euro taken out of the portfolio to pay the supplier costs about €1.053 in certainty equivalent at the end of the year, the supplier can raise the fee by only about €7,001, from €8,000 to about €15,001. A supplier asking €25,000 for the 80% report should be refused, although €25,000 is well below €38,269, because buying the 90% report for €5,000 more would leave the investor better off.

The same comparison can be made in terms of accuracy. At €8,000, a supplier equally reliable in both export states needs about 59.8% accuracy to match the unaided investment and 75.4% to match the competing report at €30,000. The quotation eventually declined thus determines how often the successful forecaster can afford to be wrong.

Removing the 60% limit would even reverse the preference between suppliers, since the investor could then commit the entire capital remaining after fees to the favoured basket. With so much more at stake in a mistaken choice, the extra accuracy of the €30,000 report would justify the difference in price.

## An asset the investor would not otherwise buy

Increasing the sum that can be invested in either industry still leaves the investor with a particular difficulty in a contraction, since every mixture of the two baskets loses money. Suppose instead that the original 60% limit is restored and extended to a third investment, a fund of long-dated government bonds. If interest rates fall sufficiently in a contraction, the fund might gain 15% after costs, losing 6% otherwise, irrespective of exports. At a 20% probability of contraction its expected return is then −1.8%.

Despite the protection it would afford, the fund enters neither the original portfolio of 51.6% producers and 48.4% airlines nor any of the portfolios chosen after either answer from either supply report alone. A preliminary list of investments confined to those held in these portfolios would therefore eliminate the one investment that could make the contraction forecast worth buying alongside the 80% report.

The fund becomes attractive on the 32 occasions in a hundred when the contraction forecaster issues a warning. At the revised probability of 50%, the expected return on the bond fund rises to 4.5%, with the highest return in precisely the circumstances in which both baskets lose. Whichever answer the 80% supply report has given, the investor consequently buys bonds up to the permitted limit.

| 80% supply report | Contraction report | Best portfolio without the fund | Best portfolio with the fund permitted |
|:---|:---|:---|:---|
| Warning | Warning | 60% producers, 40% cash | 40% producers, 60% bonds |
| Warning | All-clear | 60% producers, 40% cash | 60% producers, 40% cash |
| All-clear | Warning | 60% airlines, 40% cash | 40% airlines, 60% bonds |
| All-clear | All-clear | 60% airlines, 40% cash | 60% airlines, 40% cash |

Before either result is known, adding the contraction report to the supply report is now worth up to €8,100. Ordering both reports gives a certainty equivalent of €1,047,975, about €3,291 more than the supply report alone. Replacing the 80% supply report with the 90% one in this combination would give only €1,038,710.

The same €8,100 also answers a question about the price of extending the mandate. With the supply report already ordered, permission to buy bonds would be worthless in the absence of the contraction forecast, just as the forecast would be worthless without that permission. Since the capital left to invest depends only on the total paid for the permission and the forecast together, €8,100 is the most the investor could pay for the two, each of which would be declined separately at any positive price.

The complementarity here is between the right to buy bonds and the contraction forecast, given the supply report. The two reports, by contrast, remain substitutes whether or not bonds are allowed, since the contraction forecast contributes less to expected log wealth once the supply report is available than it would on its own. In the [main article](https://aurelien-giroux.github.io/blog-finance/p/what-should-an-investor-learn/), where two forecasters both predict contractions, access to bonds makes the better forecast sufficient for every order and thereby leaves the other with nothing to add. Here it has the opposite effect, because it confers an advantage only on an investor who can also consult the second forecaster.

The chart follows the value of the contraction report, with and without permission to buy bonds, as the supply report becomes more accurate. Without bonds, an investor whose supply report is hardly better than chance would hold both baskets, and a contraction warning would send the whole sum into cash, so that the contraction report is worth about €20,000. As the supply report improves, the intended order comes to consist of a single basket at its limit and the balance in cash, and any further protection then comes at the expense of the very shares that the supply report has given the investor reason to buy. The more convincing the supply report, the less readily the investor reduces the intended purchase. When the accuracy of the supply report reaches about 69%, the contraction report ceases to justify its €5,000 fee. By about 78%, the investor would retain the entire holding even after a contraction warning.

The investor allowed to buy bonds can use the cash already available to acquire an asset that gains during a downturn. With the 80% supply report the investor also reduces the proposed purchase of the favoured basket to bring the bond holding up to its limit. Even if the supplier could establish with certainty whether a shortfall would occur, the investor would still be willing to pay about €6,000 for the contraction report.

<figure class="info-value" style="width:auto;max-width:480px;margin:2em auto">
<svg viewBox="0 0 360 298" role="img" aria-labelledby="fees-t fees-d" style="width:100%;height:auto;display:block;font:14px system-ui,sans-serif" fill="currentColor">
<title id="fees-t">Value of the contraction report for different accuracies of the supply report</title>
<desc id="fees-d">For an investor with €1 million. Without the bond fund, the value of the contraction report stays near €20,000 while the supply report is right less than about 55% of the time, then falls steeply and reaches zero at about 78%. With the fund it falls from about €28,000 and levels off near €6,000, above the price of €5,000.</desc>
<text x="4.0" y="16.0" text-anchor="start" font-weight="600">Value of the contraction report</text>
<text x="38.0" y="243.0" text-anchor="end">€0</text>
<text x="38.0" y="177.7" text-anchor="end">€10k</text>
<text x="38.0" y="112.3" text-anchor="end">€20k</text>
<text x="38.0" y="47.0" text-anchor="end">€30k</text>
<text x="46.0" y="262.0" text-anchor="middle">50%</text>
<text x="155.9" y="262.0" text-anchor="middle">69%</text>
<text x="336.0" y="262.0" text-anchor="middle">100%</text>
<line x1="155.9" x2="155.9" y1="205.3" y2="243.0" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" opacity=".7"/>
<text x="191.0" y="290.0" text-anchor="middle">How often the supply report is right</text>
<line x1="46.0" x2="336.0" y1="238.0" y2="238.0" stroke="currentColor" opacity=".6"/>
<line x1="46.0" x2="46.0" y1="42.0" y2="238.0" stroke="currentColor" opacity=".6"/>
<line x1="46.0" x2="336.0" y1="205.3" y2="205.3" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" opacity=".7"/>
<text x="50.0" y="223.3" text-anchor="start">€5,000</text>
<polyline points="46.0,107.0 53.2,107.5 60.5,108.9 67.7,110.3 75.0,112.5 82.2,116.4 89.5,122.6 96.8,130.9 104.0,140.2 111.3,149.8 118.5,159.4 125.7,169.0 133.0,178.6 140.2,188.2 147.5,196.9 154.8,204.3 162.0,210.6 169.2,216.7 176.5,222.5 183.8,227.6 191.0,232.0 198.2,235.5 205.5,237.6 212.8,238.0 220.0,238.0 227.2,238.0 234.5,238.0 241.8,238.0 249.0,238.0 256.2,238.0 263.5,238.0 270.8,238.0 278.0,238.0 285.2,238.0 292.5,238.0 299.8,238.0 307.0,238.0 314.2,238.0 321.5,238.0 328.8,238.0 336.0,238.0" fill="none" stroke="#338ced" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"/>
<polyline points="46.0,56.9 53.2,57.4 60.5,58.8 67.7,60.2 75.0,62.3 82.2,66.2 89.5,72.3 96.8,80.6 104.0,89.9 111.3,99.4 118.5,108.9 125.7,118.4 133.0,128.0 140.2,137.5 147.5,146.1 154.8,153.0 162.0,158.6 169.2,163.6 176.5,167.8 183.8,171.5 191.0,175.1 198.2,178.7 205.5,181.6 212.8,183.6 220.0,185.1 227.2,186.6 234.5,188.1 241.8,189.6 249.0,191.1 256.2,192.6 263.5,194.0 270.8,195.1 278.0,195.9 285.2,196.7 292.5,197.3 299.8,197.8 307.0,198.1 314.2,198.3 321.5,198.4 328.8,198.5 336.0,198.6" fill="none" stroke="#e76624" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"/>
<text x="162.0" y="143.3" text-anchor="start" font-weight="600">with bonds</text>
<text x="336.0" y="229.0" text-anchor="end" font-weight="600">without bonds</text>
</svg>
<figcaption style="text-align:left">The €8,000 supply report leaves €992,000 to invest. The dashed line marks the fee for the contraction report, which is right 80% of the time in each state.</figcaption>
</figure>

Although this advantage persists as the supply forecast improves, it depends on the returns chosen for the bond fund. An annual holding cost of two percentage points would reduce the assumed gain in a contraction to 13% and increase the loss otherwise to 8%. With the 80% supply forecast, the second report would then be worth only €4,418, below the €5,000 asking price.

<details>
<summary><strong>Competing offers, joint forecasts, the bond fund and early news</strong></summary>

Let \(p_\theta\) be the probabilities of the four economic states, \(r_\theta\) their two basket returns, and \(\mathcal W=\{w:0\le w_i\le0.6,\ w_1+w_2\le1\}\) the permitted portfolio weights. Write \(F_p(w)=\sum_\theta p_\theta\ln(1+w^\top r_\theta)\), \(g(p)=\max_{w\in\mathcal W}F_p(w)\), and for a channel \(\kappa\) write \(g_\kappa\) for the expected value of \(g\) at the posterior after its message, as in the first box. With capital \(B\) and prior value \(g_0\), a fee ceiling has the form \(B[1-\exp(g_{\text{without}}-g_{\text{with}})]\).

**Comparing offers.** Let \(C_{\text{alt}}\) be the certainty equivalent of the best alternative policy, after its own fee. Paying \(k\) for a report with channel \(\kappa\) is preferred when \(\ln(B-k)+g_\kappa\ge\ln C_{\text{alt}}\), so the most the investor should pay is

$$
k^*=B-C_{\text{alt}}\,e^{-g_\kappa}.
$$

With \(C_{\text{alt}}=Be^{g_0}\), the no-report portfolio, this is the first box’s formula. For the 80% supply report, the 80% contraction report at 5,000 gives \(k^*\approx23{,}334\), and the 90% supply report at 30,000 gives \(k^*\approx15{,}001\). These ceilings compare offers of a single report, bought before any result is known. The same comparison can be read in terms of accuracy or of the competing price. At a fee of 8,000, a supply report with the same accuracy of at least 50% in both export states must be right about 59.8% of the time to beat investing without a report, and about 75.4% of the time to beat the 90% report. The 90% report would itself beat the 80% report at 8,000 only if it cost less than about 23,100.

**Combinations.** Two reports with channels \(\kappa_1(s\mid\theta)\) and \(\kappa_2(t\mid\theta)\) are conditionally independent when their joint channel is

$$
\kappa_{1,2}(s,t\mid\theta)
=\kappa_1(s\mid\theta)\kappa_2(t\mid\theta).
$$

Two suppliers who consult the same sources may make related errors even within a given state. The joint posterior and message probabilities determine

$$
g_{1,2}=\sum_{s,t}\Pr(s,t)\,g(p^{s,t}).
$$

In the supply-and-contraction example, the joint message probabilities are 0.1312 (two warnings), 0.2788 (supply warning, contraction all-clear), 0.1888 (supply all-clear, contraction warning) and 0.4012 (two all-clears). Since \(w_1+w_2\le1\) is slack at \((0.6,0)\), that point is optimal when \(\partial F_p/\partial w_1\ge0\) and \(\partial F_p/\partial w_2\le0\) there. After two warnings the posterior gives the shortfall probability 0.683 and the contraction probability 0.5, and the two partial derivatives are approximately 0.0074 and −0.156. The 60% limit therefore binds. Without this constraint, the optimum would be about 85.7% in producers. The corresponding derivative for airlines at \((0,0.6)\), after a supply all-clear and a contraction warning, is approximately 0.0059, and the optimum without the limit is about 79.4%. The two branches with a contraction all-clear satisfy the same sign conditions. After two all-clears the producer derivative at \((0,0.6)\) is about −0.0023, also close to zero. In all four branches the optimum is the same as with the supply report alone, so \(g_{1,2}=g_1\) although \(g_2>g_0\). Every one of these sign conditions holds strictly, the smallest margin being the 0.0023 just quoted, so sufficiently small changes to the posteriors or the returns leave the same corners optimal and the increment exactly zero. Because the margins are small, that region is narrow: the airline weight first drops below its limit after a supply all-clear and a contraction warning, when the contraction report is right about 81.5% of the time. When it is right 85% of the time, the producer weight after two warnings has also fallen to about 12%. When each of the eight entries of the return table is moved independently by a uniform random amount, with probabilities, reliabilities and prices unchanged, the additional fee justified by the contraction report is at least €1 in 79 of 200 draws with moves of up to one percentage point and in 130 of 200 draws with moves of up to three (fixed seed). Its maxima are about €669 and €3,976, below the €5,000 fee. The increment is also zero at each concentration limit tested between 50% and 75%.

**A third asset.** Let \(r_\theta\in\mathbb R^3\) now include the bond fund, with return 0.15 in the two contraction rows and −0.06 in the others, and let \(\mathcal W_3=\{w:0\le w_i\le0.6,\ \sum_iw_i\le1\}\). Every former portfolio remains feasible, so \(g(p)\) cannot fall at any \(p\). The value of a report can move in either direction, because it is a difference between two such maxima. An asset that was best in every state, and whose weight was not limited, would make every report worthless. Here the best bond weight is zero under the prior and after each message of the supply report, so \(g_0\) and \(g_1\) are unchanged. After a contraction warning, whatever the supply report said, the optimum moves to a vertex with 40% in the favoured basket and 60% in bonds, and \(g_{1,2}\) rises from 0.05174589 to 0.05994460. The ceiling for the contraction report, bought with the 992,000 left after the supply report, is

$$
992{,}000\left[1-\exp(g_1-g_{1,2})\right]\approx8{,}100 .
$$

For a purchase after supply result \(s\), the same formula uses the optimised log returns conditional on \(s\) on both sides. With a loss of 6% outside contractions, the ceiling for a purchase before either result reaches 5,000 when the fund gains about 11.6% in a contraction. Holding fund returns fixed and varying only the prior probability of a contraction, the ceiling crosses the fee near 16.9%. At about 25.7% the fund first enters one of the portfolios chosen before the contraction result. When the twelve returns are moved independently by up to two percentage points (200 draws, fixed seed), the ceiling ranges from about 5,812 to 11,706, while without the fund the largest value in the same draws is about 2,015. In 186 of the 200 draws the fund also stays out under the prior and after either answer from the supply report alone. With moves of up to one point, the ceiling exceeds 5,000 and the fund stays out of the portfolio before a contraction warning in all 200 draws.

**Which comparison?** Write \(g^A_T\) for the gross expected log return achievable with mandate \(A\) and evidence \(T\). Let \(D(T)\) be its increase on admitting bonds. With supply denoted by \(S\) and contraction by \(C\), the effect of admitting bonds on the additional value of \(C\) is \(D(S,C)-D(S)\), which here equals \(D(S,C)>0\). To compare the reports themselves, the relevant difference under each mandate is

$$
(g^A_{S,C}-g^A_S)-(g^A_C-g^A_{\varnothing}).
$$

The sign can be established without trusting a rounded portfolio weight. The first term is below \(-\ln(0.99)\) under either mandate, since even with bonds the second report is worth less than 1% of the capital remaining. The second term exceeds \(-\ln(0.99)\). Indeed the best unaided expected log return is at most \(\ln(1.02)\) by Jensen’s inequality, since no asset earns more than 2% in expectation. With only the contraction report, holding cash after a warning and equal weights of the two baskets otherwise already yields an expected log return above \(\ln(1.02/0.99)\). The difference is therefore strictly negative under either mandate.

Both inequalities admit exact checks. At any proposed corner \(w\), concavity certifies optimality if \(\nabla F_p(w)^\top(v-w)\le0\) at every vertex \(v\). The derivatives here are rational. To compare two policies, let \(m_i\) be the joint probabilities of states and messages and \(R_i>0\) the ratios of their final wealths, including any fees. For a common denominator \(K\) of the \(m_i\),

$$
\sum_i m_i\ln R_i>0
\quad\Longleftrightarrow\quad
\prod_i R_i^{Km_i}>1.
$$

The [exact calculation](https://github.com/aurelien-giroux/investor-learning-example) checks the corners and compares the resulting rational products. In particular, adding the contraction report at a fee of 1% of remaining capital does worse than the supply report alone, even with bonds, while the simple contraction policy just described exceeds its stated bound.

**Complements.** Let \(X\) be a fair coin independent of everything else, and let \(Y=X\) if the 80% supply report would warn and \(Y=1-X\) otherwise. Each of \(X\) and \(Y\) is a fair coin independent of \(\theta\), so either alone is worthless. Together they reveal the supply report’s message and are worth €38,269. Values of separate sources need not add, in either direction.

**News before delivery.** These calculations use the two baskets and cash. Suppose the export state becomes public before the report is delivered with probability \(\rho\), independent of \(\theta\) and of the report’s message. If publication were more likely when the report would have erred, the report’s error rates in the no-news branch would differ from \(\kappa\). Let \(N\) be the expected optimised log return when the export state is known and prices have adjusted to the news. Without news, prices are unchanged and the report is the only new information. Since the report’s messages depend on the state only through the export state, it adds nothing once the news is public. With the fee \(k\) paid at the order,

$$
\begin{aligned}
J_{\text{report}}(k)&=\ln(B-k)+\rho N+(1-\rho)g_\kappa,\\
J_{\text{wait}}&=\ln B+\rho N+(1-\rho)g_0 .
\end{aligned}
$$

If waiting without the report is at least as good as investing immediately, \(J_{\text{wait}}\ge\ln B+g_0\), the ceiling is

$$
k^*=B\left[1-\exp\{-(1-\rho)(g_\kappa-g_0)\}\right],
$$

which does not depend on \(N\). For the 80% report this gives about €28,842 at \(\rho=0.25\) and €19,321 at \(\rho=0.5\). On news, each basket’s price moves by a factor depending only on the revealed export state, chosen so that its expected return conditional on that state becomes the prior expected return plus a fraction \(1-\phi\) of the amount by which, at the old price, the conditional expected return differs from it, with \(\phi=1\) or \(0.5\): the returns keep either none or half of the advantage conferred by knowing the export state. In both cases waiting is at least as good as investing immediately. Repricing that removes the whole expected-return advantage does not make the news worthless: the conditional return distributions still differ, which is why waiting retains a small value. The policies compared are investing at once and waiting in cash, with or without the report. Buying part of the portfolio before the news and the rest afterwards does not help here. If \(j\) is the proportional price change before delivery and the early weights \(w\) can be adjusted at no cost, the maximum expected log return after delivery is independent of wealth, so the early purchase adds \(E\ln(1+w^\top j)\le\ln(1+w^\top E[j])\le0\), because \(E[j]\le0\) for both baskets at both values of \(\phi\). This last fact follows from Jensen’s inequality, since the ratio of the new price to the old is a concave function of the conditional expected return at the old price and equals one when that return takes its prior value, which is also its average. The week of elapsed time and any return on cash are ignored.

The same derivation covers other buyers. Suppose that with probability \(\rho\), independent of \(\theta\) and of the message, prices come to reflect the report’s own message before the investor trades, and that the investor can infer the message from them. Replace \(N\) by the expected optimised log return when the message is known and prices have adjusted to it. This term is again common to both policies and cancels, so the ceiling is the same function of \(\rho\). Under the same repricing rule, applied to the message instead of the state, waiting remains at least as good as investing immediately. At \(\rho=1\) the ceiling is zero.

</details>

## When the two forecasters err together

The conclusion that a contraction warning added to the supply report would change nothing under the original mandate presumes that the warning gives no reason to reconsider the forecast of oil supplies. With independent errors within each outcome, two reports each wrong once in five cases err together four times in a hundred. Were the errors to coincide fourteen times in a hundred in each outcome, with both individual records unchanged, the contraction forecast would earn its €5,000 fee even without bonds.

Consider what the investor would make of two warnings. If errors are independent within each outcome, the probability of an export shortfall is then about 68% and that of a contraction 50%. When errors coincide fourteen times in a hundred, those probabilities fall to about 46% and 40% respectively. Although the two warnings now give less reason to expect a contraction, the investor confined to the two baskets and cash would abandon the intended purchase of producers and keep the entire sum in cash.

In the assumed returns, an export shortfall adds 24 percentage points to the producers’ return, exactly as much as a contraction takes away. With neither event the producers lose 2%, so the probability of a shortfall must exceed that of a contraction by more than 8⅓ percentage points for their expected return to be positive. As the two forecasters come to err together more often, paired warnings become easier to explain by a double false alarm and harder to explain by a shortfall in an otherwise healthy economy. The gap between the estimates consequently narrows from about 18 points to 6, too little to justify buying producers. Part of what the investor buys from the contraction forecaster is a reason to doubt the supply report on which the purchase of producers depended.

To examine whether the errors coincide more often than independence would imply within each outcome, the investor needs the dated assessments of both suppliers for the same episodes, including those in which neither issued a warning. Two complete and accurate compilations of individual forecasting records, covering different years, would leave precisely this question unanswered.

<details>
<summary><strong>How joint errors affect the order after two warnings</strong></summary>

**What separate records leave undetermined.** In each economic state let \(z\) be the probability that both 80% reports err. Their individual error rates fix the probabilities of a supply error alone, a contraction error alone and two correct answers at \(0.2-z,0.2-z,0.6+z\), with \(0\le z\le0.2\). For illustration take the same \(z\) in all four states. Independence gives \(z=0.04\). At \(z=0.14\) adding the contraction report to the supply report is worth about €5,537 even without bonds, enough to reverse the purchase decision. Both forecasters retain exactly their former error rates. The [calculation](https://github.com/aurelien-giroux/investor-learning-example) reoptimises the portfolio for each pair of answers.

This sensitivity has a useful general property. For any fixed rule assigning an order to every pair of messages, expected utility is linear in their joint conditional probabilities. Optimising over rules gives a convex function of those probabilities. Holding the individual conditional distributions fixed also fixes the value of either report alone. Hence the gross increment is convex along any line of joint distributions with those same marginals. Its maximum along a closed segment is attained at an endpoint, although its minimum can lie in the interior. This argument concerns gross utility and imposes no general direction on the effect of more frequent joint errors.

**What a double warning means.** Let \(S,C\) denote the events of a shortfall and a contraction, and \(W\) the receipt of two warnings. Suppose that, within every state, each report has error probability \(e\) and both err with probability \(z\). In either state where exactly one event occurs, two warnings require precisely one particular error, of probability \(e-z\). The states in which both events occur or both are absent cancel in the difference. Consequently, whenever \(\Pr(W)>0\),

$$
\Pr(S\mid W)-\Pr(C\mid W)
=\frac{(e-z)[\Pr(S)-\Pr(C)]}{\Pr(W)}.
$$

This identity permits dependence between the economic events. In the example the four joint masses of state and double warning, in table order, are

$$
0.28(0.2-z),\quad 0.07(0.6+z),\quad
0.52z,\quad 0.13(0.2-z).
$$

They sum to \(M=0.124+0.18z\). The producers earn \(-0.02+0.24(\mathbf1_S-\mathbf1_C)\) and the airlines \(0.18-0.32\mathbf1_S-0.24\mathbf1_C\). Multiplying each conditional expected return by \(M\) gives, respectively,

$$
0.00472-0.0396z,\qquad -0.02536+0.114z.
$$

The latter is negative throughout \(0\le z\le0.2\). Cash is optimal without bonds exactly when \(z\ge59/495\), or about 11.9%. With both means nonpositive, Jensen’s inequality bounds the expected log return of any permitted portfolio by zero. A positive mean, conversely, gives a positive derivative at zero for a small purchase of that basket. This threshold concerns the order after two warnings. The subscription decision uses all four pairs of answers and the fee.

</details>

## What determines the price of a report

The highest fee a supplier can command is the one at which a subscriber can just match the best investment available without that subscription. A competitor can lower this ceiling without making a single sale, just as permission to buy a security can raise it even when the security would be absent from every portfolio chosen without the report.

At the quoted prices the €8,000 supply report is worth ordering under either mandate provided the original trading terms remain available. Whether the additional €5,000 is well spent depends on what a warning can change. If the errors are independent within each outcome, the warning earns its price by giving the investor a reason to buy bonds. When the errors coincide in fourteen cases out of a hundred within each outcome, it earns its price even without bonds by giving the investor a reason to doubt the forecast on which the purchase of producers depended.

## References

[1] Lutz Kilian, “Not All Oil Price Shocks Are Alike: Disentangling Demand and Supply Shocks in the Crude Oil Market”, *American Economic Review* 99(3), 1053–1069 (2009), DOI: 10.1257/aer.99.3.1053. Lutz Kilian and Cheolbeom Park, “The Impact of Oil Price Shocks on the U.S. Stock Market”, *International Economic Review* 50(4), 1267–1287 (2009), DOI: 10.1111/j.1468-2354.2009.00568.x. See especially §4.1, Figure 6 and pp. 1283–1284.

[2] Ronald A. Howard, “Information Value Theory”, *IEEE Transactions on Systems Science and Cybernetics* 2(1), 22–26 (1966), DOI: 10.1109/TSSC.1966.300074.

[3] David Blackwell, “Equivalent Comparisons of Experiments”, *The Annals of Mathematical Statistics* 24(2), 265–272 (1953), pp. 265–267, Theorem 3. Henrique de Oliveira, “Blackwell’s Informativeness Theorem Using Diagrams”, *Games and Economic Behavior* 109, 126–131 (2018), Theorem 1 and §3.
