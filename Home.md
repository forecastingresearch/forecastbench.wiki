### Project-level decisions

**Forecast Questions**

Q. Should we only ask questions about future market values?
   * Yes, where it makes sense, for now

Q. Should we only ask binary questions?
   * Yes, for now

Q Is there a minimum number of forecasters that should be active on a question that is pulled from a market (Metaculus, Manifold, etc.) before we ask it?
   * _

Q. Over what horizons should questions be asked?
   * 7 days, 30 days, 90 days, 365 days, 730 days

Q. Should we provide descriptions of questions that come from online markets?
   * Yes.

**Forecast Question Selection**

Q. Before selecting questions for humans/LLMs should we filter out ill-defined questions or those that are too personal?
   * Yes. Use an LLM to do this.

Q. Along what dimensions should we select questions from the question bank?
   * Makridakis: 8(?) process types. See Intl journal of forecasting m6 competition.
   * News: readily available, a lot of relevant news, noisy news
   * Subject: use an LLM to classify the questions

Q. How many questions should an LLM forecast?
   * 200 (decided on Slack #llm-benchmark 28 march)

**LLMs**

Q. What value should we impute for an LLM that doesn’t forecast on a question?
   * _

Q. Should we request the ability to distribute LLM forecasts & reasoning?
   * Yes.


**Leaderboard**

Q. Should we ignore questions that have resolved N/A?
   * Yes.

