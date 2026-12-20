# Dialogic vs. Non-Dialogic Reading

## Project Overview

The purpose of this project was to examine whether dialogic reading produces larger effects on children's language skills than non-dialogic reading.

The main question was whether the difference remained after accounting for dependence among multiple effect sizes from the same study.

## Data

The dataset contains 316 effect sizes from 54 studies (Noble et al., 2019). The effect sizes are reported using Hedges' g.

Since a single study can contribute multiple effect sizes, observations from the same study may be statistically dependent and should not automatically be treated as independent.

## Statistical Analysis

I first examined the data structure and the distributions of effect sizes. I then compared the results using different statistical approaches.

The analysis was conducted in R and included:

- Mixed-effects models with study-level random intercepts
- Robust variance estimation (RVE)
- Kenward–Roger model comparisons
- Adjusted models and outcome-measure interactions
- Model diagnostics and sensitivity analysis
- Follow-up analysis

## Results

| Model | Estimate | p-value |
|---|---:|---:|
| Baseline Mixed Model | 0.083 | 0.405 |
| Adjusted Mixed Model | 0.131 | 0.267 |
| Main RVE | 0.044 | 0.685 |
| Adjusted RVE | -0.005 | 0.966 |

The estimated differences were small, and none of the main models showed a statistically significant difference between dialogic and non-dialogic reading.

The results were also consistent across the sensitivity analyses, even after potentially influential observations and studies were excluded.

Overall, there was no clear evidence that dialogic reading produced larger effects than non-dialogic reading.

## Project Files

- `Dialogic Reading.Rmd` — R analysis code
- `reading.csv` — Dataset
- `Final Project.docx` — Final report
