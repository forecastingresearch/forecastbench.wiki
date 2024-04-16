### Intro

We get data from various sources every night, beginning at 12AM UTC.

For every source that we get data from, we create two output files:
1. Question File: `<<source>>_questions.jsonl`
1. Resolution File: `<<source>>_resolutions.jsonl`

Where `<<source>>` is the source of the questions (e.g. `manifold`, `wikidata_head_of_state_gov`, ...).

These files are stored as JSON Lines files.

### Question File Fields
* `id`: `str` (unique id given source)
* `question`: `str`
* `background`: `str` or `"N/A"`
* `source_resolution_criteria`: `str` or `"N/A"` (the resolution criteria provided by the source)
* `begin_datetime`: `str` or `"N/A"` (UTC date like `2022-05-02T05:00:00+00:00`) 
* `close_datetime`: `str` or `"N/A"` (UTC date like `2022-05-02T05:00:00+00:00`)  
* `url`: `str` (where the resolution value is found; using this to generate the resolution criteria)
* `resolved`: `bool`
* `resolution_datetime`: `str` or `"N/A"` (UTC date like `2022-05-02T05:00:00+00:00`) 
* `continual_resolution`: `bool` True if we will resolve this value when it's actually available versus on the $T+horizon$ date
* `forecast_horizons`: `list` of `int` that contains the horizons over which we want forecasts for this question

### Resolution File Fields
* `id`: `str` (unique id given source, maps to `id` in Question File Field)
* `datetime`: `str` (UTC date like `2022-05-02T05:00:00+00:00`) 
* `value`: `Any` (float for prediction markets, list of str for wikidata, ...)

