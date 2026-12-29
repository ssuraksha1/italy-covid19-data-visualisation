# Exercise 4 — Quality Assessment and Data Cleaning

## 1. Dataset overview

The project uses the Our World in Data (OWID) COVID-19 Compact Dataset. The analysis focuses on Italy from 1 January 2020 to 31 December 2023.

- **Dataset:** OWID COVID-19 Compact Dataset (`compact.csv`)
- **Original dataset:** https://catalog.ourworldindata.org/garden/covid/latest/compact/compact.csv
- **Documentation:** https://docs.owid.io/projects/etl/api/covid/
- **Original dataset size:** 640,326 rows and 61 columns.

After filtering for Italy and the selected period, the resulting dataset contains **1,461 daily observations and 61 columns**.

For the main analysis, nine numerical indicators were selected, together with the date and country columns. The resulting analytical dataset contains **1,461 rows and 11 columns**.

The selected indicators cover:
- COVID-19 cases: `new_cases`, `new_cases_smoothed`
- Mortality: `new_deaths`, `new_deaths_smoothed`
- Healthcare pressure: `hosp_patients`, `icu_patients`
- Vaccination: `people_vaccinated_per_hundred`, `people_fully_vaccinated_per_hundred`, `total_boosters_per_hundred`

## 2. Quality assessment

The following checks were performed using Python:

- **Missing values:** Missing values were counted for the selected variables and examined by year.
- **Duplicate records:** No duplicate complete rows were found.
- **Duplicate dates:** No duplicate dates were identified.
- **Date coverage:** The dataset contains 1,461 daily observations, with no missing calendar dates between 1 January 2020 and 31 December 2023.
- **Negative values:** No negative values were found in any of the nine selected numerical indicators.

### Missing-value findings

| Variable | Missing observations | Missing percentage |
|---|---:|---:|
| `new_cases` | 3 | 0.21% |
| `new_cases_smoothed` | 8 | 0.55% |
| `new_deaths` | 3 | 0.21% |
| `new_deaths_smoothed` | 8 | 0.55% |
| `hosp_patients` | 54 | 3.70% |
| `icu_patients` | 54 | 3.70% |
| `people_vaccinated_per_hundred` | 423 | 28.95% |
| `people_fully_vaccinated_per_hundred` | 422 | 28.88% |
| `total_boosters_per_hundred` | 423 | 28.95% |

Vaccination indicators have more missing observations than the other selected variables. This is mainly because vaccination data became available only in late December 2020 and some observations were unavailable towards the end of 2023.

The broader quality assessment also identified:
- `handwashing_facilities`: 100% missing.
- Excess mortality indicators: approximately 85.69% missing.
- Testing indicators: approximately 42% missing.
- `reproduction_rate`: approximately 28.54% missing.
- `stringency_index`: approximately 24.98% missing.

### Negative-value check

The negative-value check was performed on all nine numerical indicators:

| Variable | Negative values |
|---|---:|
| `new_cases` | 0 |
| `new_cases_smoothed` | 0 |
| `new_deaths` | 0 |
| `new_deaths_smoothed` | 0 |
| `hosp_patients` | 0 |
| `icu_patients` | 0 |
| `people_vaccinated_per_hundred` | 0 |
| `people_fully_vaccinated_per_hundred` | 0 |
| `total_boosters_per_hundred` | 0 |

No negative values were identified in the selected indicators, so no corrections or removals were required for negative values.

### Data availability

The first available observations for cases and deaths were recorded on 4 January 2020, while hospitalisation and ICU data began on 24 February 2020.

Vaccination data began on 27 December 2020. The last available observations differed between indicators:

- People vaccinated per hundred: 16 November 2023.
- Fully vaccinated people per hundred: 23 December 2023.
- Total boosters per hundred: 16 November 2023.

## 3. Cleaning and preparation

The following steps were performed:

1. Loaded the original OWID Compact Dataset into Python using Pandas.
2. Filtered the data to include Italy only.
3. Restricted the period to 1 January 2020–31 December 2023.
4. Converted the date column to datetime format and sorted observations chronologically.
5. Checked duplicate records, duplicate dates and missing calendar dates.
6. Assessed missing values and their distribution across years.
7. Checked negative values in all nine selected numerical indicators.
8. Selected nine numerical indicators together with the date and country columns, producing an analytical dataset of 11 columns.
9. Created a monthly summary containing 48 observations for the four-year period.

Monthly new cases and deaths were calculated as sums of available daily observations using `min_count=1`. Hospital and ICU patient figures were aggregated using monthly averages. Vaccination coverage was represented by the last available non-missing daily observation in each month.

## 4. Cleaning decisions and limitations

Missing values were not automatically replaced with zero because a missing observation does not necessarily mean that no cases, deaths, hospitalisations or vaccinations occurred. No missing values were automatically imputed.

The `handwashing_facilities` variable was excluded because all 1,461 observations were missing. Excess mortality and testing variables were not included in the main analysis because of their substantial missingness and because they were outside the scope of the selected research questions.

No negative-value correction was required for the nine selected indicators.

Hospitalisation and ICU observations were unavailable before 24 February 2020. Therefore, January 2020 has no available observations for these indicators, while February 2020 contains only six available observations. These early monthly averages must be interpreted with caution.

For a consistent comparison of all three vaccination indicators, the vaccination visualisation was restricted to November 2023. The last available observations for people vaccinated and total boosters were from 16 November 2023, while the fully vaccinated indicator had one additional observation on 23 December 2023. The November values therefore represent the last available non-missing observations within that month, not necessarily values recorded on 30 November.

Monthly case and death totals and hospital and ICU averages were calculated using available observations. Consequently, incomplete early months should not be interpreted as complete monthly measurements.

## 5. Difficulties encountered

The original Compact Dataset was large, containing more than 640,000 rows, which made downloading and processing it more challenging. Python was used to filter the Italy observations and prepare a smaller analytical dataset.

Another difficulty was handling variables with different levels of missingness and availability. Vaccination data had substantial missingness, particularly at the beginning and towards the end of the selected period.

Monthly aggregation also required different methods for daily case and death counts, hospital and ICU occupancy, and vaccination coverage. These challenges were addressed through data inspection, filtering, validation and appropriate aggregation decisions.

## 6. Output files

The following files were created during the process:

- `italy_covid_raw_2020_2023.csv` — filtered Italy dataset containing the original 61 columns.
- `italy_covid_analysis_2020_2023.csv` — analytical dataset containing 11 selected columns.
- `italy_covid_monthly_2020_2023.csv` — monthly summary dataset containing 48 observations.
- `italy_monthly_for_calc.csv` — data prepared for LibreOffice Calc visualisation.

The visualisation stage also produced figures for monthly COVID-19 cases, monthly deaths, hospital and ICU pressure, and vaccination progress.

## 7. Reproducibility

The data filtering, quality checks and monthly aggregation were performed using Python and Pandas in Google Colab.

The notebook contains the code used to load the original dataset, filter the Italian observations, assess data quality, select analytical variables, create the monthly dataset and export the processed files.

The original extracted dataset and processed outputs are retained separately so that the preparation steps can be reviewed and reproduced.

**Data source and licensing:** Our World in Data – COVID-19 dataset. OWID materials are generally published under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence, subject to the applicable terms and attribution requirements of individual data providers.
