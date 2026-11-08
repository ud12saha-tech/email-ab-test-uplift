# Email Campaign A/B Test + Uplift Targeting

**Question:** Did a Mens or Womens promotional email increase site visits and spend — and who should receive it?

**Data:** 64,000 customers randomized into Mens email / Womens email / No email (Hillstrom dataset).

**Key findings**
- [Mens email lifted visits by X pp (95% CI: A–B), spend by $Y per customer]
- [Womens email lift was concentrated among womens buyers (interaction p = ...)]
- [Targeting top X% by predicted uplift captures Y% of incremental visits with Z% fewer emails]

**Recommendation:** [1–2 sentences a marketing manager could act on]

**Methods:** SRM + covariate balance checks · power/MDE · two-proportion z-tests and Welch t-test
with Holm correction · bootstrap CIs · CUPED-style regression adjustment · interaction tests ·
T-learner uplift model (gradient boosting) evaluated with Qini curve and decile lift

**Limitations:** 2-week outcome window (no long-term or unsubscribe effects); segment findings are
exploratory and should be confirmed in a follow-up test; email costs not included.

**Dashboard:** [Tableau Public link]
