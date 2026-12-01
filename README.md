# CHARLS hearing-problem prevalence analysis

This repository contains the R Markdown analysis for *Prevalence and Population Burden of Self-Reported Hearing Problems among Middle-Aged and Older Adults in China*. It reconstructs hearing-problem status from the 2018 questionnaire routing, applies the individual cross-sectional survey weights, and accounts for county-level clustering.

## Data and software

Use your registered CHARLS account to obtain the original Stata files. Keep the four Wave 4 (2018) files together in one directory: `Demographic_Background.dta`, `Health_Status_and_Functioning.dta`, `Sample_Infor.dta`, and `Weights.dta` (versionID 20200914). The analysis also requires `PSU.dta` from Wave 2 (2013, versionID 20151118) for residence and region. Keep the survey data in a separate local directory. [Wave 4 download](https://charls.charlsdata.com/pages/data/2018-charls-wave4/en.html) · [Wave 2 download](https://charls.charlsdata.com/pages/data/2013-charls-wave2/en.html)

The archived analysis used R 4.5.1, rmarkdown 2.29, knitr 1.50, dplyr 1.1.4, haven 2.5.5, survey 4.4-8, ggplot2 3.5.2, and Pandoc 3.10. To install missing R packages, run `install.packages(c("rmarkdown", "knitr", "dplyr", "haven", "survey", "ggplot2"))`. RStudio includes Pandoc. For a standalone R installation, make Pandoc available to rmarkdown.

## Run

In R, set the working directory to the folder containing `CHARLS_hearing.Rmd`. Substitute absolute paths to your own data in the following command.

```r
Sys.setenv(
  CHARLS_DATA_DIR = "/path/to/2018-files",
  CHARLS_PSU_FILE = "/path/to/2013-files/PSU.dta"
)
rmarkdown::render("CHARLS_hearing.Rmd", envir = new.env())
```

The analysis creates `CHARLS_hearing.html` and exports aggregate CSV tables and 300-dpi TIFF and PNG figures under `outputs/revision_results/`. Each rerun writes to the same output paths. The primary sample contains 17,776 adults aged 45 or older, with 3,730 classified cases. Weighted prevalence is 19.7% (95% CI 18.3–21.2%).

The report includes the primary Archer–Lemeshow group-mean diagnostic (`table4_group_mean_fit.csv`). The additional county-clustered CCHS diagnostic reported in the reviewer response is in `reviewer_response_cchs_gof.csv`. The 2018 population benchmark for adults aged 65 and older and the comparison with the Xu two-item definition are in `external_population_65.csv` and `xu_two_item_prevalence.csv`, respectively. All four CSVs are under `outputs/revision_results/tables/`.
