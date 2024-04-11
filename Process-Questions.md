### Intro
After we've obtained all of the questions, we need to process them in certain ways before we can include them in the set of questions to sample from.

The output of this step will be a file called `processed_questions.jsonl`.

This file is stored as a JSON Lines file.

### Processed Questions File Fields
* `id`: `str` (unique id given source)
* `source`: `str` (source of data, e.g. manifold)
* `gpt_category`: `str` (categorize questions with LLM)
* `num_news_articles`: `int` (Run a few searches to see how many news articles show up for the question)
* `characteristics`: `str` (seasonal, stationary, exponential, etc.) (maybe not by June 5)