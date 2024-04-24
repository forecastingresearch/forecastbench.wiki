### Intro

When forecasts are due, they will be pulled from the links provided by each organization or uploaded to a GCP bucket.

Forecast files will be in JSON named `<<organization>>.json`. Each forecast will have the fields outlined below.

### Forecast files
* `id`: `str` or `list` (`list` means this was a combo question)
* `source`: `str`
* `forecast`: `float` $\in [0,1]$
* `reasoning`: `str`
* `direction`: `"N/A"` or `list<int>` (if `id` is a `list`, this should be a `list` of the same length. Otherwise, it should be `"N/A"`. Only used for combo questions, a value of 1 means positive direction, 0 means negative direction).