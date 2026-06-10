# Analysis of Jail Mortality in the US

A statistical analysis of jail mortality patterns across the United States (2008–2019), examining causes of death, demographic disparities, and state-level mortality rates using logistic regression and exploratory visualization. Built with R, tidyverse, and ggplot2.

![R](https://img.shields.io/badge/R-4.0+-blue.svg)
![tidyverse](https://img.shields.io/badge/tidyverse-2.0+-green.svg)
![ggplot2](https://img.shields.io/badge/ggplot2-Visualization-orange.svg)

---

**Analysis of Jail Mortality** solves the problem of understanding why hundreds of people die in U.S. jails each year — often under preventable circumstances like suicide, drug withdrawal, or lack of medical care — by:

1. Merging individual death records with facility-level jail data across 12 years
2. Analyzing causes of death by race, gender, and age group through logistic regression
3. Computing ADP-adjusted mortality rates to reveal which states have disproportionately high risk
4. Producing visualizations that surface systemic disparities to inform policy reform

---

## Features

- **Dual-dataset integration**: Merges individual-level death records (`all_deaths.csv`) with facility-level jail data (`all_jails.csv`) on jail ID
- **Comprehensive data cleaning**: Preprocessing pipeline handling missing values, date parsing, age calculation, race/gender standardization, cause-of-death categorization, and 10-year age binning
- **Logistic regression models**: Three models examining the effect of race, gender, and age group on cause of death (medical, suicide, drug/alcohol, other)
- **ADP-adjusted mortality rates**: State-level rates per 100,000 Average Daily Population to normalize for jail size
- **7 visualization types**: Trend lines, bar charts, pie charts, faceted plots, state comparisons, and horizontal mortality rate rankings
- **12-year coverage**: Individual death records and facility statistics spanning 2008–2019

---

## Dataset

Two datasets sourced from the [Reuters Investigates](https://www.reuters.com/investigates/special-report/usa-jails-graphic/) jail deaths reporting project.

| Dataset | Description | Key Fields |
|---------|-------------|------------|
| `all_deaths.csv` | Individual-level death records | Name, age, gender, race, cause of death, jail location, custody status, date of death |
| `all_jails.csv` | Facility-level statistics | Jail name, county, state, annual deaths by type (2008–2019), ADP |

---

## Research Questions

1. What are the trends in jail deaths over time across the U.S.?
2. How do causes of death vary by age group, race, and gender?
3. Which demographic groups are most at risk for specific causes (suicide, medical, drug/alcohol)?
4. How do jail mortality rates differ by state when adjusted for Average Daily Population?
5. Which states report the highest number of jail deaths overall?

---

## Key Findings

### Logistic Regression — Race × Cause of Death

| Cause | Finding | Significance |
|-------|---------|-------------|
| Medical | Black inmates significantly more likely | p < 0.001 |
| Suicide | Black inmates significantly more likely | p < 0.001 |
| Drug/Alcohol | Higher likelihood among White inmates | p > 0.05 |
| Other | White inmates marginally lower likelihood | p = 0.058 |

### Logistic Regression — Gender × Cause of Death

| Cause | Finding | Significance |
|-------|---------|-------------|
| Medical | Elevated for Other/Unknown gender | p = 0.003 |
| Suicide | Male inmates significantly more likely | p < 0.001 |
| Drug/Alcohol | Male inmates significantly less likely | p < 0.001 |
| Other | No significant association | p > 0.05 |

### Logistic Regression — Age Group × Cause of Death

| Cause | Finding | Significance |
|-------|---------|-------------|
| Medical | Likelihood increases with age (30+) | p < 0.01 |
| Suicide | More common in younger groups (10–40) | p < 0.01 |
| Drug/Alcohol | Concentrated in ages 20–39; drops at 60+ | p < 0.01 |
| Other | Highest in ages 80–99 | p < 0.05 |

### State-Level Highlights

| Metric | Top States |
|--------|-----------|
| Highest total deaths | California (1,209), Texas (493), Florida (199) |
| Highest mortality rate (per 100K ADP) | Oklahoma (219.1), West Virginia (215.9), Maryland (196.1) |

---

## Visualizations

The analysis produces 7 visualizations:

- **Annual death trends**: Line plot of deaths per year grouped by cause (medical, suicide, drug/alcohol, other)
- **Deaths by race**: Bar chart of death frequency across racial groups
- **Gender proportion**: Pie chart of male vs. female vs. other/unknown
- **Age group distribution**: Bar chart of deaths across 10-year age bins
- **Cause × age group**: Faceted bar charts showing age distribution per cause of death
- **Deaths by state**: Column chart of total deaths per state (2008–2019)
- **Mortality rate by state**: Horizontal bar chart of deaths per 100,000 ADP

---

## Tech Stack

- **Language**: R
- **Data Wrangling**: tidyverse, dplyr, purrr
- **Visualization**: ggplot2, usmap
- **Statistical Modeling**: broom (logistic regression summaries)
- **Data Source**: Reuters Investigates — Deaths in U.S. Jails
