# Weekly Influenza Admissions Ensemble

`nkrishna-weekly` estimates how many people will be admitted to the hospital with confirmed influenza each week in the United States. It is an independent forecasting project by **Neal Krishna**, University of Connecticut School of Medicine, for the [2026–27 CDC FluSight collaboration](https://github.com/cdcepi/FluSight-forecast-hub).

## Reading a forecast

Each Wednesday's forecast covers the week ending that Saturday and the next three weeks. The model estimates admissions separately for the United States, the 50 states, the District of Columbia and Puerto Rico.

Each location and week has 23 estimates, called quantiles. The median is the middle estimate. The interval from the 0.025 to the 0.975 quantile is intended to contain the reported count about 95% of the time across repeated forecasts. Actual coverage can differ, particularly near a peak or when hospitals revise recent reports. National quantiles are estimated separately and need not equal the sum of state quantiles.

## How the model works

The model starts from public [CDC surveillance data distributed by FluSight](https://github.com/cdcepi/FluSight-forecast-hub/tree/main/target-data). The main series is weekly hospital admissions from the National Healthcare Safety Network. The proportion of emergency department visits with an influenza diagnosis from the National Syndromic Surveillance Program provides a second measure of recent activity where available.

1. **Account for delayed reports.** Compare earlier releases with updated counts available on the forecast date. Adjust the three most recent weeks, drawing more heavily on national patterns when local evidence is sparse.
2. **Estimate several possible paths.** Quantile regression trees learn from changes across jurisdictions, including regional trends and holiday patterns. A regularized autoregression uses recent observations and calendar effects. A third model projects recent growth with diminishing influence over time.
3. **Combine the estimates.** The weight on each component depends on how far ahead it predicts. The model widens the uncertainty intervals when components disagree about the median.

The forecasts describe individual locations and weeks. They cannot directly answer questions about the probability of simultaneous peaks in several states. They are research estimates for population-level forecasting. They do not provide individual medical advice.

## Evaluation and attribution

The [FluSight forecast archive](https://github.com/cdcepi/FluSight-forecast-hub/tree/main/model-output) is the record of accepted forecasts. The model's identifier is `nkrishna-weekly`. The [CDC forecast page](https://www.cdc.gov/flu-forecasting/data-vis/current-week.html) provides the agency's own presentation of influenza activity.

Forecast outputs are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Neal Krishna and `nkrishna-weekly`, link to the forecast you used and indicate any changes. CDC is the source of the surveillance data. The school affiliation identifies the contributor. This project does not represent the views of the university or CDC.

AI tools assisted with development and analysis. This repository documents the model and its limitations. Version 1.0 covers hospital admissions.
