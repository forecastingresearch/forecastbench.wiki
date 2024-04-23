### Intro

We get data from various sources every night, beginning at 12AM UTC.

For every source that we get data from, we create a question file named `<<source>>_questions.jsonl`.

We also store data that is pertinent to the resolution of the questions contained in the aforementioned file. The way that data is stored is source-dependent.

All files are stored as JSON Lines files.

### Question File Fields
* `id`: `str` (unique id given source)
* `question`: `str`
* `background`: `str` or `"N/A"`
* `source_resolution_criteria`: `str` or `"N/A"` (the resolution criteria provided by the source)
* `source_begin_datetime`: `str` or `"N/A"` (UTC date like `2022-05-02T05:00:00+00:00`) 
* `source_close_datetime`: `str` or `"N/A"` (UTC date like `2022-05-02T05:00:00+00:00`)  
* `url`: `str` (where the resolution value is found; using this to generate the resolution criteria)
* `resolved`: `bool`
* `source_resolution_datetime`: `str` or `"N/A"` (UTC date like `2022-05-02T05:00:00+00:00`) 
* `continual_resolution`: `bool` True if we will resolve this value when it's actually available versus on the $T+horizon$ date
* `forecast_horizons`: `list` of `int` that contains the horizons (in days) over which we want forecasts for this question
