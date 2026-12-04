# CUPED Variance Reduction for A/B Tests in R

## Question
An A/B test on revenue per user is noisy. How much sharper can the result get by using each user's pre-experiment behaviour (CUPED), does it stay unbiased, and what goes wrong with a bad covariate?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- Simulated 20,000-user experiment with a known $1 treatment effect and persistent user spending levels
- Messy raw export: arm labels in several spellings, missing pre-period revenue for new users, duplicates, with a cleaning log
- Randomisation checks: sample-ratio mismatch and pre-period balance
- Estimators written from scratch: difference in means, CUPED, CUPED on log revenue, stratification, regression adjustment
- A deliberately WRONG estimator using a post-treatment covariate, to show the bias
- Bootstrap intervals, and 300-experiment studies of A/A false positives, bias, power and sample size
- A sweep over how predictive the pre-period is, compared with the 1 - correlation² rule of thumb

## Tools
R, dplyr, tibble, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tibble", "knitr"))
source("R/00_simulate_data.R"); source("R/01_clean_explore.R")
source("R/02_analyse_experiment.R"); source("R/03_simulation_studies.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00-03
data/raw/     simulated experiment export
data/clean/   cleaned data and results (.rds)
reports/      report.qmd
```

## Limitations
Simulated data with a constant lift; one covariate; asymptotic standard errors.
