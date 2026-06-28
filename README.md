# CHARLS Hearing Prevalence Analysis

This repository contains analysis code for the manuscript:

**Prevalence and Population Burden of Self-Reported Hearing Problems among Middle-Aged and Older Adults in China: A Nationally Representative Study**

The analysis uses 2018 data from the China Health and Retirement Longitudinal Study (CHARLS). The CHARLS source data are not included in this repository because the authors are not permitted to redistribute the original data files.

## Repository Contents

- `CHARLS_051626.Rmd`  
  Main R Markdown analysis script. This is the primary file for reproducing the manuscript tables, survey-weighted prevalence estimates, population burden estimates, regression models, and sensitivity analysis.

- `charls_hearing_analysis.ipynb`  
  Supplemental notebook to reproduce the manuscript figures.

## Data Requirement

Before running the analysis, download the CHARLS 2018 data from the official CHARLS website as a registered user, then place the required `.dta` files in a local folder named:

```text
CHARLS2018r/
```

The R Markdown script expects this folder to sit beside `CHARLS_051626.Rmd`.

Required files:

```text
CHARLS2018r/Demographic_Background.dta
CHARLS2018r/Health_Status_and_Functioning.dta
CHARLS2018r/Sample_Infor.dta
CHARLS2018r/Weights.dta
```

## R Requirements

The main R Markdown file requires:

```r
install.packages(c("dplyr", "survey", "haven", "ggplot2", "rmarkdown"))
```

To render PDF output, a LaTeX installation is also required. For HTML output, `rmarkdown` and Pandoc are required.

## Running the Analysis

From R or RStudio, open and knit:

```text
CHARLS_051626.Rmd
```

Or run from the R console:

```r
rmarkdown::render("CHARLS_051626.Rmd")
```

The script reads from `CHARLS2018r/` and writes derived manuscript outputs to:

```text
outputs/manuscript_results/
```

These outputs are generated from the analysis code and can be regenerated locally.

Do not commit rendered reports such as `CHARLS_051626.pdf`; they are generated analysis outputs, not reproducibility code.

## Analysis Overview

The main R Markdown workflow:

1. Loads CHARLS health, demographic, sample information, and weight files.
2. Merges records by `ID`, `householdID`, and `communityID`.
3. Drops records missing hearing-problem status or birth year.
4. Restricts the analytic sample to adults aged 45 years or older.
5. Estimates survey-weighted hearing-problem prevalence and population burden.
6. Produces manuscript table outputs, regression models, and sensitivity analysis.

## Repository and Data Privacy

This repository is intended to share reproducible analysis code only. The raw CHARLS data and locally generated analysis outputs are not included.

The following files and folders are intentionally excluded from version control:

- `CHARLS2018r/`
- raw `.dta` data files
- generated outputs in `outputs/`
- rendered reports such as `CHARLS_051626.pdf`
- local R workspace files such as `.RData` and `.Rhistory`

## Data Availability Statement

CHARLS data are publicly available to registered users through the China Health and Retirement Longitudinal Study. Users must obtain the data directly from CHARLS and comply with the CHARLS data-use agreement.
