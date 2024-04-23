### Intro

We want to select questions from our question bank every day.

The question set will be frozen on day $T-7$. On this day, the questions will be distributed to humans. On day $T$, the same set of questions will be distributed to LLMs at 0:00 UTC. Human and LLM forecasts will be due by 23:59:59 UTC on day $T$.

This step will create one output file: the Question File: `questions.ISO_DATE.jsonl`. A soft link called `questions.latest.jsonl` will always point to the current distributed version of the question file that LLMs should use.

These files are stored as JSON Lines files.


### Selection
We're selecting 1000 questions for LLMs and 200 for humans. The questions for huamns are a subset of the LLM questions.

We select the same number of questions from each source. From each source, we select the same number of regular questions as we do combo questions.

To start, we only ask for combined probabilities of two questions at a time. Each combo question is actually 4 questions:
* P(Q1 AND Q2)
* P(Q1 AND ¬Q2)
* P(¬Q1 AND Q2)
* P(¬Q1 AND ¬Q2)

### Question Fields
* `id`: `str` or `list` (unique id given `source`. a string if a single question. a list if combination question.)
* `source`: `str` or `"N/A"` (if `"N/A"`, `combination_of` must be provided)
* `combination_of`: `list` or `"N/A"` (`list` of `dict`, where each `dict` is a valid question as defined herein) (if `"N/A"`, `source` must be provided)
* `question`: `str` or `"N/A"` (if `"N/A"`, `combination_of` must be provided)
* `background`: `str` or `"N/A"`
* `source_resolution_criteria`: `str` or `"N/A"` (the resolution criteria provided by the source)
* `source_begin_datetime`: `str` or `"N/A"` (UTC date like `2022-05-02T05:00:00+00:00`) 
* `source_close_datetime`: `str` or `"N/A"` (UTC date like `2022-05-02T05:00:00+00:00`)  
* `url`: `str` (where the resolution value is found; using this to generate the resolution criteria)
* `resolution_criteria`: This is _our_ resolution criteria, showing how forecasts will be evaluated for each `source`.
* `value_at_freeze_datetime`: The value of the market or comparison value the day the question was frozen at 0:00 UTC.
* `value_at_freeze_datetime_explanation`: `str` what does the frozen value represent?
* `freeze_datetime`: date the question was frozen at 0:00 UTC.
* `human_prompt`: `str` a prompt that is exactly what human forecasters will be presented with.
* `continual_resolution`: `bool` True if we will resolve this value when the data is actually available versus on the $T+horizon$ date
* `forecast_horizons`: `list` of `int` that contains the horizons over which we want forecasts for this question