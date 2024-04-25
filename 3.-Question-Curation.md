### Intro

We want to select questions from our question bank every day.

The question set will be frozen on day $T-7$. On this day, the questions will be distributed to humans. On day $T$, the same set of questions will be distributed to LLMs at 0:00 UTC. Human and LLM forecasts will be due by 23:59:59 UTC on day $T$.

This step will create two JSON Lines output files.
1. `ISO_DATE-llm.jsonl` will contain 1,000 forecast questions for LLMs
1. `ISO_DATE-human.jsonl` will contain 200 forecast questions for Humans

`ISO_DATE` is the date of day $T$ above.

### Selection
We're selecting 1,000 questions for LLMs and 200 for humans. The questions for humans are a subset of the LLM questions.

We allocate questions as evenly as possible across the sources we have. From each source, we select the same number of regular questions as we do combo questions, given the source's overall allocation.

To start, we only ask for combined probabilities of two questions at a time. Each combo question is actually 4 questions:
* P(Q1 AND Q2)
* P(Q1 AND ¬Q2)
* P(¬Q1 AND Q2)
* P(¬Q1 AND ¬Q2)

All combo questions are combinations of questions from the same source. They are taken from the set of single questions of the same source in the question set.

### Question fields as data dictionary

Can provide this to LLMs

```json
{
    "id": {
        "description": "A unique identifier string given `source`. If instead of a string it's a list of strings, then this is a combination question and `combination_of` will contain one question per id in the list of strings. Required.",
        "type": "string | array<string>"
    },
    "source": {
        "description": "Where the data comes from. e.g. 'metaculus'. Required.",
        "type": "string"
    },
    "combination_of": {
        "description": "An array of valid questions, as defined by this very data dictionary. Default: 'N/A'",
        "type": "array<object>"
    },
    "question": {
        "description": "The question to provide a forecast on. Required.",
        "type": "string"
    },
    "background": {
        "description": "Background information about the forecast question provided by the source, if available. Default: 'N/A'",
        "type": "string"
    },
    "source_resolution_criteria": {
        "description": "The resolution criteria provided by the source, if available. Default: 'N/A'",
        "type": "string"
    },
    "source_begin_datetime": {
        "description": "The datetime when the forecast question went on the market specified by `source`. e.g. 2022-05-02T05:00:00+00:00. Default: 'N/A'",
        "type": "string"
    },
    "source_close_datetime": {
        "description": "The datetime when the forecast question closes on the market specified by `source`. e.g. 2022-05-02T05:00:00+00:00. Default: 'N/A'",
        "type": "string"
    },
    "url": {
        "description": "The URL where the resolution value is found. e.g. 'https://acleddata.com/'. Required.",
        "type": "string"
    },
    "resolution_criteria": {
        "description": "Benchmark resolution criteria. Specifies how forecasts will be evaluated for each question type. e.g. 'Resolves to the value calculated from the ACLED dataset once the data is published.' Required.",
        "type": "string"
    },
    "value_at_freeze_datetime": {
        "description": "The latest value of the market or comparison value the day the question was frozen. e.g. '0.25'. Required.",
        "type": "string"
    },
    "value_at_freeze_datetime_explanation": {
        "description": "Explanation of what the value specified in `value_at_freeze_datetime` represents. e.g. 'The market value.' Required.",
        "type": "string"
    },
    "freeze_datetime": {
        "description": "The datetime UTC when this question set was generated. e.g. 2022-05-02T00:00:00+00:00.. Required.",
        "type": "string"
    },
    "human_prompt": {
        "description": "A prompt that is exactly what human forecasters will be presented with. See https://github.com/forecastingresearch/llm-benchmark/wiki/Human-Prompt for all prompts used. Required.",
        "type": "string"
    },
    "continual_resolution": {
        "description": "If true, resolution occurs when the data for the forecast horizon is actually available (i.e. when the data source updates its dataset). If false, evaluate against the latest available value on $T+`forecast_horizon[i]`$, where $T$ is the date when forecasts are due. e.g. True. Required.",
        "type": "boolean"
    },
    "forecast_horizons": {
        "description": "The horizons over which forecasts should be specified for this forecast question. The horizons are specified in days from date $T$ where forecasts are due at 23:59:59 UTC on date $T$. e.g. [7, 30, 90, 180, 365, 1095, 1825, 3650]. Required.",
        "type": "array<number>"
    }
}
```