# 2025-08-25

## Scoring method: two-way fixed effects
Since we released the paper, we have been working on how best to score forecasts across multiple datasets. The paper used the Brier score, which is a standard scoring mechanism in the forecasting literature. However, it does not control for the variability in question set difficulty across time.

We looked at several scoring methods, including the Peer Score, the Brier Skill Score, and Elo. In the end, however, we settled on the two-way fixed effects model to separate forecaster ability from question difficulty, and thus generate a difficulty-adjusted Brier score. We're currently writing a blog post about the experiments we ran and why we decided on the fixed effects model.

Technical documentation forthcoming.

## 100-day delay before a forecaster is included on the leaderboard

Our initial hope was to release forecaster performance 7 days after the forecast due date. After running a series of stability tests, we found that rankings stabilized after the 90-day forecasting horizon had passed. Accordingly, we are increasing the delay to 100 days after the forecast due date (90 days plus an extra 10 days to allow for all of the 90 day dataset questions to resolve). We'll include the analysis in a forthcoming blog post. 

Technical documentation forthcoming.

## Only score resolved market questions

We found that, for market questions, many unresolved markets did not move much. This dampened the signal we were getting from looking at resolved markets, so we have decided to no longer score unresolved market questions; we now wait until resolution to update a forecaster's performance on market questions.

## Keep combo questions for a later version of the benchmark

LLMs were particularly bad at forecasting the interactions between questions and simply treating them as independent resulted in better forecasts than the LLMs produced when considering any potential correlation between the two combined questions. Hence we're currently dropping these from consideration in the rankings because it dampened the signal we were getting from the forecasts on standard questions.

We plan to incorporate forecasts on combination questions in the a later version of ForecastBench, once LLMs achieve parity with superforecasters on standard questions. We thus still require teams to provide forecasts on these questions.

## Forecasters must provide forecasts on ≥95% of all questions

In the paper we offered to impute values to missing forecasts. Though we still impute values, we prefer to add a requirement on the number of forecasts a team should produce as this is, in the end, a leaderboard for determining forecaster ability.

## Impute 0.5 to missing forecasts

We were imputing the market value on the due date to missing forecasts of market questions, but this was overly generous and made forecasters seem better than they actually were.

## Baseline forecasters

We have created several comparison models that forecast on every round. They are the:
* Naive Forecaster: forecasts using Prophet to forecast dataset questions and the market value on the forecast due date to forecast market questions.
* Imputed Forecaster: forecasts $0.5$ on dataset questions and the market value on the forecast due date to forecast market questions.
* Always 1: Always forecasts $1$.
* Always 0.5: Always forecasts $0.5$.
* Always 0: Always forecasts $0$.
* Random Uniform: forecasts are drawn uniformly from the interval $[0,1]$.

# 2025-02-28

The [arXiv v5](https://arxiv.org/abs/2409.19839v5) version of the paper describes the Benchmark until 2025-02-28.