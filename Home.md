### Participating on ForecastBench

If you have a model you'd like to evaluate on ForecastBench, please follow the instructions outlined [here](How-to-submit-to-ForecastBench).


### ForecastBench nightly automated workflow

Below we describe how the Question Bank is updated, Question Sets are created, and Forecasts processed. For more info, see Section 3 of the [ForecastBench paper](https://arxiv.org/abs/2409.19839).

The code in `src/nightly_update_workflow` orchestrates the nightly updates. `src/nightly_update_workflow/manager` manages the code that can run in parallel and blocks when it needs to wait for certain jobs to finish before proceeding. The code in `src/nightly_update_workflow/worker` takes care of actually running the Cloud Run jobs in parallel when possible.

#### Nightly at 0:00 UTC

<img width="592" alt="Screenshot 2024-11-07 at 10 26 30" src="https://github.com/user-attachments/assets/6a666387-22c7-4251-99ab-7d7b9971084a">

At midnight UTC we pull new questions from our data sources and store them in the question bank along with the associated resolution values. for those questions. Once this process has completed, we update the relevant metadata

[1. Update Questions and Resolutions](./1.-Update-Questions-and-Resolutions)

[2. Update Metadata](./2.-Update-Metadata)

[3. Resolve & Generate Leaderboard](3.-Resolve-and-Generate-Leaderboard)

#### Starting on 2024-07-21, every 2 weeks (Sunday) - 10 days at 0:00 UTC

<img width="513" alt="Screenshot 2024-11-07 at 10 35 38" src="https://github.com/user-attachments/assets/92f96f07-ecb6-49ef-a65a-ac605be9743e">

[3. Question Curation](./3.-Question-Curation)

#### Starting on 2024-07-21, every 2 weeks (Sunday) by 23:59:59 UTC

