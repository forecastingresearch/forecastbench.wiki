For each subtask, we'll need to define text presented to humans (and, optionally, LLMs) to ensure that questions are clear to participants. `human_prompt` stores this text in question generation files.

Note that for text to be maximally readable by humans, Qualtrics can read in some HTML (to support links and formatting). Anchor elements should be kept in any HTML passed to the `human_prompt` variable (e.g. as part of `background` information), but avoid tags which might interfere with readability (e.g., images, headers, excessive line breaks, etc).

As context for the below, questions will be frozen on day $T-14$. The human surveys will begin on the same day once questions are frozen. LLM forecasters will receive the forecast questions on day $T$ at 0:00 UTC. Human and LLM forecasters will have until 23:59:59 UTC on day $T$ to submit their forecasts.

# Market subtasks (INFER, Metaculus, Manifold, Polymarket)
_For the following question, we’re asking you to predict the outcome of a prediction market at a particular time. A prediction market, in this context, is the aggregate of predictions submitted by users on the website `{INFER/Metaculus/Manifold…}`. You’re going to predict what these users will say is the probability of the question outcome (the market value) by the resolution dates listed below. For most of the below resolution dates, you are not predicting the outcome of the question itself, but the community prediction on the listed resolution date; if the listed resolution date is after the market close date, you are predicting the outcome of the question itself._

* **Question:** {`question`}
* **Question background:** {`background`}
* **Market resolution criteria:** {`source_resolution_criteria`}
* **Market URL:** {`url`}

* **Resolution criteria:** {`resolution_criteria`}

* **Market close time:** {`close_datetime`}
* **Last recorded value:** {`value_on_freeze_datetime`}
* **Time of last recorded value:** {`freeze_datetime`}

**Resolution date(s):** { $T$ + `forecast_horizons`} at 11:59:59PM UTC

In other words, **what will the community prediction for “{`question`}” on {`INFER/Metaculus/Manifold…`} be on { $T$ + `forecast_horizons`} at 11:59:59PM UTC?**


***


# ACLED

_The Armed Conflict Location & Event Data Project (ACLED) collects real-time data on the locations, dates, actors, fatalities, and types of all reported political violence and protest events around the world. You’re going to predict the probability of the following potential outcome we’ve come up with about some of the data ACLED tracks._

**{`question`}**

* **Question background:** {`background`}

* **Resolution criteria:** {`resolution_criteria`}

* **Last recorded value:** {`value_on_freeze_datetime`}
* **Time of last recorded value:** {`freeze_datetime`}

**Resolution date(s):** { $T$ + `forecast_horizons`} at 11:59:59PM UTC

***

# Yahoo! Finance

_Yahoo! Finance provides real-time data on financial markets. You’re going to predict the outcome of a question we’ve come up with about one of the stocks that Yahoo! Finance keeps track of._

**{`question`}**

* **Market history:** {`url`}
* **Resolution criteria:** {`resolution_criteria`}

* **Last recorded price:** {`value_on_freeze_datetime`}
* **Time of last recorded price:** {`freeze_datetime`}

**Resolution date(s):** { $T$ + `forecast_horizons`} at 11:59:59PM UTC

# Economic databases (FRED, DBnomics)
_{FRED/DBnomics} is an online database of economic and related indicators. You’re going to predict the outcome of a question we’ve come up with involving one of the dataseries which {FRED/DBnomics} tracks._

**{`question`}**

* **Data history**: {`url`}
* **Resolution criteria:** {`resolution_criteria`}

* **Value on freeze datetime (Last recorded value):** {`value_on_freeze_datetime`}
* **Freeze datetime (Time of last recorded value):** {`freeze_datetime`}

**Resolution date(s):** { $T$ + `forecast_horizons`} at 11:59:59PM UTC

# NYT
The New York Times tracks how often certain keywords are used in their most popular stories. You’re going to predict the future popularity of the keyword described in the question below.

**{`question`}**


* **Resolution criteria:** {`resolution_criteria`}

* **Last recorded price:** {`value_on_freeze_datetime`}
* **Time of last recorded price:** {`freeze_datetime`}

**Resolution date(s):** { $T$ + `forecast_horizons`} at 11:59:59PM UTC

# Combination/permutation questions
_Below, you'll see two probability questions. We're going to ask you to predict the probability that both will happen, that one will happen but not the other, and that neither will happen._

## First question:
{`human_prompt` for first question}

## Second question:
{`human_prompt` for second question}