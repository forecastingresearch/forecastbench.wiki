### Intro

We get data from various sources every night, beginning at 12AM UTC.

For every source that we get data from, we create two output files:
1. Question File: `<<source>>_questions.jsonl`
1. Resolution File: `<<source>>_resolutions.jsonl`

Where `<<source>>` is the source of the questions (e.g. `manifold`, `wikidata_head_of_state_gov`, ...).

These files are stored as JSON Lines files.

### Question File Fields
* `id`: str (unique id given source)
* `question`: str
* `background`: str or N/A
* `source_resolution_criteria`: str or N/A (the resolution criteria provided by the source)
* `begin_datetime`: str or N/A (date with UTC timestamp) 
* `close_datetime`: str or N/A (date with UTC timestamp) 
* `url`: str (where the resolution value is found; using this to generate the resolution criteria)
* `resolved`: bool or N/A
* `resolution_datetime`: str or N/A (date with UTC timestamp) 

### Resolution File Fields
* `id`: str (unique id given source, maps to `id` in Question File Field)
* `datetime`: str (date with UTC timestamp)
* `value`: Any (float for prediction markets, list of str for wikidata, ...)

