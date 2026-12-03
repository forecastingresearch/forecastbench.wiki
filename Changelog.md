# 2026-12-03

Applied the changes outlined in Issue [#273](https://github.com/forecastingresearch/forecastbench/issues/273#issuecomment-7375167424) and separately emailed to teams on Nov 13, 2026. As a result, teams may make a maximum of $1$ public submission per round and we will only keep the latest $3$ public submissions per team. If a team has not submitted within the past $180$ days, their models will be available only on the leaderboard in the [forecastbench-datasets repository](https://github.com/forecastingresearch/forecastbench-datasets/). If a team has not submitted within the past $360$ days, their models will no longer be shown there either. See [`723a8f8df`](https://github.com/forecastingresearch/forecastbench/commit/723a8f8df8d949d61bb84838ac4a7a853d413f90), [`c8e63f028`](https://github.com/forecastingresearch/forecastbench/commit/c8e63f028ba0ddb10e239b633ad122be37f7ea12), and [`2f7d8cec3`](https://github.com/forecastingresearch/forecastbench/commit/2f7d8cec31f04e389c1a267755da4acfca10c6f7).

Additionally, we no longer show anonymous teams on the leaderboard as these are intended for experimentation and are not official submissions. These are now only shown in the [forecastbench-datasets repository](https://github.com/forecastingresearch/forecastbench-datasets/), with no rank number by their entry. See [`8039c2f96`](https://github.com/forecastingresearch/forecastbench/commit/8039c2f969c7c97691522dc8c27b78bfd6ae2c2a).

# 2026-11-18

Removed the baseline leaderboard which no longer served a purpose as models without web search are relatively handicapped on the benchmark. See [`48e5eed79`](https://github.com/forecastingresearch/forecastbench/commit/48e5eed791ebed8275dbd558b363cd09ab43bc47).

# 2026-10-05

## Add SerpApi questions
Add new questions from SerpApi. See [`93bd525a6`](https://github.com/forecastingresearch/forecastbench/commit/93bd525a6c8631a8b88a6eb17cb744ce6162f571).

# 2026-10-02

## Add new yfinance questions
Added new yfinance questions. See [`709be4f93`](https://github.com/forecastingresearch/forecastbench/commit/709be4f93aa01b60218360fb8103b9db59e8e50d) and [`de4588416`](https://github.com/forecastingresearch/forecastbench/commit/de4588416bbae7d8954d9a773bdca08b7b172a78).

## Remove certain types of questions from ACLED and dbnomics
Remove low probability questions from ACLED and seasonal weather questions from dbnomics. See [`c73a6367a`](https://github.com/forecastingresearch/forecastbench/commit/c73a6367a049dbf8bc95aa15e22f223411387000).

# 2026-09-30
## Reduce forecast horizon on dataset questions
Previously, dataset questions asked for forecasts [7, 30, 90, 180, 365, 1095, 1825, 3650] days in the future. We now only ask for forecasts [7, 30, 90, 180, 365] days in the future for these questions. See [`b7ea08ea8`](https://github.com/forecastingresearch/forecastbench/commit/b7ea08ea8d91b55c57957e17fd8d9fc4abe52f44).

# 2026-09-24

## Removed yfinance and manifold questions
Dropped yfinance questions. See [`709be4f93`](https://github.com/forecastingresearch/forecastbench/commit/709be4f93aa01b60218360fb8103b9db59e8e50d). Dropped Manifold questions. See [`eea35ff78`](https://github.com/forecastingresearch/forecastbench/commit/eea35ff783eaec9fbc6f6b46e8c0cbbbff872129).

# 2026-09-23

## Expand dbnomics questions
Add new questions from dbnomics. See [`ee2f0d747`](https://github.com/forecastingresearch/forecastbench/commit/ee2f0d7472ace1fde4496f46cdfa2fe0bd11f159).

# 2026-08-19

## Kalshi added as question source
Kalshi was added on a market question source. It will first appear in the question set due on 2026-08-30. More at Issue [#8](https://github.com/forecastingresearch/forecastbench/issues/8). See [`57e8d49`](https://github.com/forecastingresearch/forecastbench/commit/57e8d49c275e07f04ea7d213b844a231f2b0a303).

# 2026-08-05

## Infer / RAND Forecasting Initiative removed as source
The RAND Forecasting Initiative concluded on July 31, 2026; API access was removed and markets stopped updating. Consequently, 2026-08-02 was the last question set to contain questions from this source. More at Issue [#274](https://github.com/forecastingresearch/forecastbench/issues/274) and [#275](https://github.com/forecastingresearch/forecastbench/issues/275). See [`1b6d84b`](https://github.com/forecastingresearch/forecastbench/commit/1b6d84b0f31c12588959c2962b4676ef602bddeb).

# 2026-05-20

## Estimate question difficulty for market questions on the Baseline leaderboard via two-way fixed effects
We use the market Brier to estimate question difficulty on the Tournament leaderboard. But, for the Baseline leaderboard, models face additional difficulty in that they have absolutely no context with which to forecast beyond their training cutoff. Hence use the two-way fixed effects model to estimate question difficulty in this context. More at Issue [#190](https://github.com/forecastingresearch/forecastbench/issues/190). See [`6564a98`](https://github.com/forecastingresearch/forecastbench/commit/6564a9841bf1e85c29f717d12f9ddfb441757f4a).

# 2026-03-05

## Require a minimum of 50 resolved market questions
Following the change in sampling method to account for end-of-year effects on forecasting platform questions (mentioned in the [Changelog on 2026-02-19](#2026-02-19)) , we have introduced a minimum requirement of $50$ resolved market questions per forecasting round for models to be included on the leaderboard. See [`ea79cf3`](https://github.com/forecastingresearch/forecastbench/commit/ea79cf3ed1b93b934fafc759a8dd30f284407092).

# 2026-03-04

## Use the Brier Index to display results
While our scoring method remains unchanged, we have started using the [Brier Index](https://forecastingresearch.substack.com/introducing-the-brier-index) to make leaderboard results more interpretable. See [`3007a70`](https://github.com/forecastingresearch/forecastbench/commit/3007a702bd2c2c298d657a71d9bd8dea0bef2da8).

# 2026-02-19

## Improve sampling
Our sampling method for questions pulled from market sources suffered from end of year effects, where many questions were resolved at the end of the year. We now use stratified sampling to have a better distribution of questions across time. See [`890d263`](https://github.com/forecastingresearch/forecastbench/commit/890d263b89db813f2ba701e38a1f01d670402278).

# 2025-11-19

## Limit submissions per round
For all future rounds, each team is limited to $3$ submissions per round. If more than $3$ forecast sets are uploaded, we will only consider the first $3$ in alphabetical order by filename.

# 2025-10-17

## Removal of combination questions
Combination questions have been removed from the question set because they were not being scored on the leaderboard. We plan to include them in a future version of the benchmark. Consequently, there are now $500$ questions to forecast in the question set as opposed to $1,000$. The first question set without combination questions will be released on `2025-10-26`.

# 2025-10-07

## Scoring method: difficulty-adjusted Brier score
Since we released the paper, we have been working on how best to score forecasts across multiple datasets. The paper used the Brier score, which is a standard scoring mechanism in the forecasting literature. However, it does not control for variability in question set difficulty across time.

We looked at several scoring methods, including the Peer Score, the Brier Skill Score, and Elo. In the end, however, we settled on the two-way fixed effects model to separate forecaster ability from question difficulty, and thus generate a difficulty-adjusted Brier score. Read more about the difficulty-adjusted Brier score in the [technical report](https://www.forecastbench.org/assets/pdfs/forecastbench_technical_report.pdf).

## 50-day delay before a forecaster is included on the leaderboard

Our initial hope was to release forecaster performance 7 days after the forecast due date. After running a series of stability tests, we found that rankings stabilized after the 50-day forecasting horizon had passed. Accordingly, we are increasing the delay to 50 days after the forecast due date. The stability analysis is available in the [technical report](https://www.forecastbench.org/assets/pdfs/forecastbench_technical_report.pdf).

Technical documentation forthcoming.

## Only score resolved market questions

We found that, for market questions, many unresolved markets did not move much. This dampened the signal we were getting from looking at resolved markets, so we have decided to no longer score unresolved market questions; we now wait until resolution to update a forecaster's performance on market questions.

## Keep combo questions for a later version of the benchmark

Combination questions are currently excluded from the leaderboard rankings, consistent with the approach followed in the [original paper](https://arxiv.org/abs/2409.19839). Our initial analysis found that LLMs performed very poorly on these questions, leading us to exclude them from the main leaderboard. While these questions do not contribute to rankings at present, we require all participating teams to submit forecasts for combination questions as we plan to incorporate them in future iterations of ForecastBench.

## Forecasters must provide forecasts on ≥95% of all (standard and combo) questions in a forecasting round

In the paper we offered to impute values to missing forecasts. Though we still impute values, we prefer to add a requirement on the number of forecasts a team should produce within a forecasting round as this is, in the end, a leaderboard for determining forecaster ability.

## Forecasters must provide forecasts on ≥95% of standard dataset and ≥95% of standard market questions

A further participation requirement is that forecasters must provide forecasts on ≥95% of standard (i.e., non-combination) dataset questions and ≥95% of standard (i.e., non-combination) market questions. Again, in its current iteration, we want to judge

## Impute 0.5 to missing forecasts

We were imputing the market value on the due date to missing forecasts of market questions, but this was overly generous and made forecasters seem better than they actually were.

## Baseline forecasters

We have created several comparison models that forecast on every round. They are the:
* Naive Forecaster: forecasts using Prophet to forecast dataset questions and the market value the day before the forecast due date to forecast market questions.
* Imputed Forecaster: forecasts $0.5$ on dataset questions and the market value on the forecast due date to forecast market questions.
* Always 1: Always forecasts $1$.
* Always 0.5: Always forecasts $0.5$.
* Always 0: Always forecasts $0$.
* Random Uniform: forecasts are drawn uniformly from the interval $[0,1]$.

# 2025-02-28

The [arXiv v5](https://arxiv.org/abs/2409.19839v5) version of the paper describes the Benchmark until 2025-02-28.