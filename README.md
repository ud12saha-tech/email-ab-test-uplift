# Email Campaign A/B Test + Uplift Targeting

**Question:** Did a Mens or Womens promotional email increase site visits and spend, and should the retailer target who receives it?

**Data:** 64,000 recent customers randomized into three equal arms (Mens email / Womens email / No email), outcomes tracked for two weeks ([Hillstrom MineThatData dataset](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html)).

**Dashboard:** [View the interactive dashboard](https://public.tableau.com:9443/views/Project1_17954847060120/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


![Dashboard](project1_outputs/Dashboard.png)

---

## Key findings

**1. Both emails worked; the Mens email worked much better.** All six lifts are significant after Holm correction (p < 0.01).

| Metric | No email | Mens email | Lift (95% CI) | Womens email | Lift (95% CI) |
|---|---|---|---|---|---|
| Visit rate | 10.6% | 18.3% | **+7.7 pp** (7.0 to 8.3) | 15.1% | +4.5 pp (3.9 to 5.2) |
| Conversion rate | 0.57% | 1.25% | **+0.68 pp** (0.50 to 0.86) | 0.88% | +0.31 pp (0.15 to 0.47) |
| Spend per customer | $0.65 | $1.42 | **+$0.77** (0.49 to 1.05) | $1.08 | +$0.42 (0.17 to 0.68) |

The Mens email roughly doubled conversion and spend per customer (+119% and +118%).

**2. The Womens email only works on customers who already buy womens items. The Mens email works on everyone.**

| Past purchases | Mens email visit lift | Womens email visit lift |
|---|---|---|
| Mens only | +6.9 pp (6.0 to 7.9) | **+1.1 pp** (0.2 to 2.0) |
| Womens only | +7.1 pp (6.1 to 8.0) | +7.4 pp (6.4 to 8.4) |
| Both | +13.4 pp (10.9 to 16.0) | +7.1 pp (4.6 to 9.6) |

Among mens-only buyers, the Womens email does almost nothing. Among womens-only buyers, the two emails perform about the same (the confidence intervals overlap). Lift was consistent across channel, zip code, recency and new vs. existing customers.

![Lift by buyer type](project1_outputs/lift_by_buyer_type.png)

**3. Targeting with an uplift model adds little value.** A T-learner uplift model (gradient boosting) for the Mens email performed close to random targeting on held-out data:
- Emailing the top 50% by predicted uplift captured **54%** of incremental visits. Random targeting would capture 50%.
- Actual lift did not decline across predicted-uplift deciles: the *lowest* decile showed the highest observed lift (+9.7 pp).

The model isn't broken: the Mens email lifts visits by a similar amount for nearly everyone, so there's little variation for targeting to use.

![Qini curve](project1_outputs/qini_curve.png)

---

## Recommendation

1. **Send the Mens email to the full list.** It beat or tied the Womens email in every segment. Excluding customers to "save" sends would give up incremental visits, because response is broad rather than concentrated.
2. **Never send the Womens email to mens-only buyers.** It's effectively wasted on them (+1.1 pp vs. +6.9 pp for the Mens email).
3. **Next test:** run Womens vs. Mens head-to-head among womens-only buyers, with enough sample to detect a ~1 pp difference, to decide whether category-matched creative is worth maintaining.

**Projected impact:** For every 100,000 customers emailed with the Mens email vs. no email, expect about **7,700 additional site visits** and about **$77,000 in additional two-week revenue**.

---

## Methods

- **Experiment validity:** sample ratio mismatch (chi-square) and covariate balance (standardized mean differences, all |SMD| < 0.1)
- **Power:** minimum detectable effect for visit and conversion at 80% power
- **Inference:** two-proportion z-tests, Welch t-test for spend, Holm correction across six comparisons, bootstrap CIs to check that skewed spend didn't distort the conclusion
- **Variance reduction:** CUPED-style regression adjustment with robust (HC1) standard errors
- **Heterogeneity:** segment-level lift with CIs, plus an interaction model for buyer type × Womens email
- **Uplift modeling:** T-learner with `HistGradientBoostingClassifier`, evaluated on a 30% holdout with a hand-built Qini curve, decile lift and a targeting curve

**Tools:** Python (pandas, statsmodels, scipy, scikit-learn), Google Colab, Tableau Public

---

## Limitations

- **Short window:** outcomes cover two weeks only, with no data on longer-term revenue or unsubscribes.
- **Revenue, not profit:** spend is revenue. Margins and email costs aren't in the data.
- **Exploratory segments:** segment results are exploratory and should be confirmed in a follow-up test.
- **Dataset age:** the data is from 2008, so absolute rates won't transfer to today's email benchmarks. The method transfers.

---

## Repo contents

- `email_ab_test_uplift.ipynb`: full analysis
- `outputs/`: result tables (`topline_results.csv`, `segment_lift.csv`, `uplift_deciles.csv`, `targeting_curve.csv`), charts and a dashboard screenshot
