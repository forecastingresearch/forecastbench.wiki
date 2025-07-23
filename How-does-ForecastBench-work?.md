# ForecastBench nightly automated workflow

Below we describe how the Question Bank is updated, Question Sets are created, and Forecasts processed. For more info, see Section 3 of the [ForecastBench paper](https://arxiv.org/abs/2409.19839).

The code in `src/nightly_update_workflow` orchestrates the nightly updates. `src/nightly_update_workflow/manager` manages the code that can run in parallel and blocks when it needs to wait for certain jobs to finish before proceeding. The code in `src/nightly_update_workflow/worker` takes care of actually running the Cloud Run jobs in parallel when possible.

## Nightly at 0:00 UTC

<img width="592" alt="Screenshot 2024-11-07 at 10 26 30" src="https://github.com/user-attachments/assets/6a666387-22c7-4251-99ab-7d7b9971084a">

At midnight UTC we pull new questions from our data sources and store them in the question bank along with the associated resolution values. for those questions. Once this process has completed, we update the relevant metadata

[1. Update Questions and Resolutions](./1.-Update-Questions-and-Resolutions)

[2. Update Metadata](./2.-Update-Metadata)

[3. Resolve & Update Leaderboard](3.-Resolve-and-Update-Leaderboard)

## Starting on 2024-07-21, every 2 weeks (Sunday) - 10 days at 0:00 UTC

<img width="513" alt="Screenshot 2024-11-07 at 10 35 38" src="https://github.com/user-attachments/assets/92f96f07-ecb6-49ef-a65a-ac605be9743e">

### Sampling questions

<img width="633" alt="Screenshot 2024-11-07 at 10 37 39" src="https://github.com/user-attachments/assets/8e224bbd-7dee-455c-9029-09782b7e9fee">

We select questions from the question bank to create question sets that LLMs and Humans will forecast from.

The question set will be generated on day $D-10$, where $D$ is the day all forecasts are due.

This step will create two JSON output files.
1. `ISO_DATE-llm.json` will contain $1,000$ forecast questions for LLMs
1. `ISO_DATE-human.json` will contain $200$ forecast questions for Humans

`ISO_DATE` is the date of day $D$ above.

On day $D-10$, the human survey is created from `ISO_DATE-human.json` and humans begin forecasting. On day $D$, the questions in `ISO_DATE-llm.json` is distributed to LLMs at 0:00 UTC via our [GitHub dataset repository](https://github.com/forecastingresearch/forecastbench-datasets/tree/main/datasets/question_sets). 

The soft link `latest-llm.json` points to the most recently-created question set. NB we only upload the human dataset when we run a human survey round, and only after all forecasts have been submitted.

Human and LLM forecasts are due by 23:59:59 UTC on day $D$.

### Selection
We select 1,000 questions for LLMs and 200 for humans. The questions for humans are a subset of the LLM standard questions (we don't select combination questions for humans).

We allocate questions as evenly as possible across the sources we have. From each source, we allocate evenly across categories available within that source. We select the same number of regular questions as we do combo questions, given the source's overall allocation.