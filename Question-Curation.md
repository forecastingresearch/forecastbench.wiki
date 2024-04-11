### Intro

We want to select questions from our question bank every day.

The question set will be frozen on day $T-14$. On this day, the questions will be distributed to humans. On day $T$, the same set of questions will be distributed to LLMs at 0:00 UTC. They will produce forecasts by day $T$ at 23:59:59 UTC.

This step will create one output file: the Question File: `questions.ISO_DATE.jsonl`. A soft link called `questions.latest.jsonl` will always point to the current distributed version of the question file that LLMs should use.

These files are stored as JSON Lines files.

### Question Fields
* `id`: `str` (unique id given `source`/`combination_of`)
* `source`: `str` or `"N/A"` (if `"N/A"`, `combination_of` must be provided)
* `combination_of`: `list` or `"N/A"` (`list` of `dict`, where each `dict` is a valid question) (if `"N/A"`, `source` must be provided)
* `question`: `str`
* `background`: `str` or `"N/A"`
* `source_resolution_criteria`: `str` or `"N/A"` (the resolution criteria provided by the source)
* `begin_datetime`: `str` or `"N/A"` (UTC date like `2024-04-01 02:48:46.584498+00:00`) 
* `close_datetime`: `str` or `"N/A"` (UTC date like `2024-04-01 02:48:46.584498+00:00`)  
* `url`: `str` (where the resolution value is found; using this to generate the resolution criteria)
* `resolution_criteria`: This is _our_ resolution criteria, showing how forecasts will be evaluated for each `source`.
* `value_on_freeze_date`: The value of the market or comparison value the day the question was frozen.

To support an unlimited number of question combinations, the 