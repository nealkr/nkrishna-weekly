# Weekly Influenza Forecast Ensemble

`nkrishna-weekly` is an independent forecasting project by **Neal Krishna**, University of Connecticut School of Medicine, for the [2026–27 CDC FluSight collaboration](https://github.com/cdcepi/FluSight-forecast-hub).

The model estimates two measures of demand for care. A Wednesday forecast covers the week ending that Saturday and the following three weeks.

| Measure | What the forecast means | Planned coverage |
|---|---|---|
| Hospital admissions | Number of new admissions with laboratory-confirmed influenza during the week | United States, 50 states, District of Columbia and Puerto Rico |
| Emergency department (ED) visits | Proportion of reported ED visits with a discharge diagnosis of influenza | United States, 50 states and District of Columbia, subject to data availability |

The ED measure is a fraction. A forecast of 0.03 means 3% of visits. The share can rise when the total number of visits falls, even if the number of influenza visits stays the same.

## Reading the uncertainty

Each location, week and measure has 23 quantiles. The median is the model’s central estimate. The 0.025 and 0.975 quantiles form a 95% prediction interval. Across many forecasts, about 95% of reported values should fall in such intervals if the model is well calibrated. Coverage can differ near a peak, during holidays or when reports arrive late.

Each interval describes one location and week. Adding state medians or interval endpoints generally gives a different answer from the national estimate. The files do not give the probability that several states will peak together.

## How it works

1. **Estimate recent reporting gaps.** Hospitals can update admissions after their first report. The model estimates revisions to the two latest weeks using previous releases and information about hospital participation and capacity. For ED visits, it treats zeros that CDC flags as unavailable as missing, screens prolonged runs of zeros and estimates some missing recent values. Delayed reports can lead to wider intervals.
2. **Forecast each week.** Statistical models, regression trees and neural networks use recent changes, regional and national trends, historical seasonal patterns and the calendar. Some components learn from both measures. The model shares information across jurisdictions but does not use other teams’ forecasts as inputs.
3. **Combine and check.** Weights vary by measure and forecast horizon. Disagreement between models affects interval width. A year-end adjustment uses historical outpatient volume and errors in retrospective forecasts for earlier seasons. The national admissions estimate combines a direct forecast with correlated draws from local forecasts. Its mean approximately matches the sum of local means.

The [hub’s validation rules](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/hub-config/validations.yml) limit ED forecasts to 0.25. The model applies that limit to the 95th, 97.5th and 99th percentiles when necessary. An estimate above the limit at a lower percentile triggers review before release. Actual shares can exceed this reporting limit.

## Sources and limitations

CDC developed the surveillance data and makes them available free of charge. Use of the data and links to federal resources does not imply endorsement by CDC, ATSDR, HHS or the U.S. government.

* **Weekly reports.** FluSight supplies [admissions and ED shares](https://github.com/cdcepi/FluSight-forecast-hub/tree/main/target-data) and [population estimates](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/auxiliary-data/locations.csv). The model also uses [preliminary hospital reporting metrics](https://data.cdc.gov/d/mpgq-jmmr), [ED reporting status](https://data.cdc.gov/d/rdmq-nq56) when available and [releases archived by CMU Delphi](https://cmu-delphi.github.io/delphi-epidata/api/v5-signals/nhsn.html). Changes in which facilities report can distort recent trends.
* **Historical visits.** The model uses an index described by [Ray and colleagues](https://pubmed.ncbi.nlm.nih.gov/39818098/). It multiplies the share of outpatient visits for influenza-like illness by the share of influenza tests that were positive. The inputs come from [CDC FluView](https://gis.cdc.gov/grasp/fluview/fluportaldashboard.html) and the [Flusion archive](https://github.com/reichlab/flusion).
* **Geography and seasonality.** Geographic comparisons use [2010 Census population centers](https://www.census.gov/geographies/reference-files/time-series/geo/centers-population.html) and [NOAA’s 1981–2010 U.S. Climate Normals](https://doi.org/10.7289/V5PN93JP) (Arguez et al., NOAA National Centers for Environmental Information, [monthly temperature subset](https://www.ncei.noaa.gov/metadata/geoportal/rest/metadata/item/gov.noaa.ncdc%3AC00822/html), accessed December 14, 2026). The normals describe typical seasonal temperatures and contain no current weather observations.

## Version and attribution

Version 2.0 expands the initial admissions model to include ED visit shares, adds statistical and neural components and revises how late reports and holidays are handled. AI tools assisted with model development, programming and analysis. The [FluSight archive](https://github.com/cdcepi/FluSight-forecast-hub/tree/main/model-output) records the forecasts merged by the hub. CDC publishes its own [forecasts and evaluation](https://www.cdc.gov/flu-forecasting/).

Forecast outputs are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Neal Krishna and `nkrishna-weekly`, link to the dated forecast and identify changes. The affiliation identifies the contributor. The estimates and interpretations are independent and do not represent the university, CDC or other data providers. These population forecasts do not provide individual medical advice.
