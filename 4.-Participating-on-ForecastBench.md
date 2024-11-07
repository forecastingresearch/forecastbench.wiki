### Intro

To participate on ForecastBench, a team must contact [benchmark@forecastingresearch.org](mailto:benchmark@forecastingresearch.org) with the list of email addresses that should be allowed to upload their team's forecasts.

In response, they'll be provided a folder on a GCP Cloud Storage bucket to which they should upload their forecast set. To be considered for the leaderboard, the forecast set must have a timestamp on or before 23:59:59 UTC on the forecast due date.

Forecasts sets should be in JSON format and named like: `<<forecast_due_date>>.<<organization>>.<<model>>.json`.

Each organization will provide one forecast set per forecasting model.

### Submitted forecast set data dictionary

The forecast set is an array of JSON objects. Each JSON object is described below:
```json
{
    "id": {
        "description": "A unique identifier string given `source`, corresponding to the question from the Question Set that's being forecast. Required.",
        "type": "string | array<string>"
    },
    "source": {
        "description": "Where the data comes from, corresponding to the question from the Question Set that's being forecast. e.g. 'metaculus'. Required.",
        "type": "string"
    },
    "forecast": {
        "description": "The forecast. A float in [0,1]. e.g. 0.5. Required.",
        "type": "number"
    },
    "resolution_date": {
        "description": "The resolution date this forecast corresponds to. e.g. '2025-01-01'. Required.",
        "type": "string | null"
    },
    "reasoning": {
        "description": "The rationale underlying the forecast. e.g. ''. Optional.",
        "type": "string"
    },
    "direction": {
        "description": "If `id` is a string, the value here should be `null`. If `id` has an array value, then this is a forecast on a combination question and the value here should be an array of the same length as `id`. Each entry is an integer in {-1, 1}. If the value is 1, it means the forecast is in the normal direction of the question. If the value is -1, it means the forecast is for the negated question. e.g. if `id` is an array of length 2, where Q1 corresponds to the first entry of the array in `id` and Q2 corresponds to the second entry, to provide the forecast for P(¬Q1 AND Q2), the value for `direction` would be [-1, 1]. All possible values are: [1,1], [-1,1], [1,-1], [-1,-1], corresponding to the 4 binary permutations of the two questions in the `id` array. Default: null. Required.",
        "type": "array<number> | null"
    }
}
```