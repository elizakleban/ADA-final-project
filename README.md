# COGENT Gestational Duration Analysis

## Project Description

This repository includes the R Markdown code used to clean data from the COGENT trial,
build a gestational duration analysis dataset, and analyze it. COGENT (Improving
Cognition and Gestational Duration With Targeted Nutrition, NCT05949190) is a
randomized controlled trial in Pujehun and Kono Districts, Sierra Leone, testing
whether a ready-to-use supplementary food with added fish oil (DHA and EPA) and choline
lengthens gestation in undernourished pregnant women compared with the same food
without them. 1,659 women were enrolled.

The trial is still blinded, so this project compares two dummy groups made by randomly
splitting the six blinded allocation codes into two groups. Results by dummy group are
not trial results.

The trial data are not public and are not included in this repository.

## Files Included

The full COGENT data pipeline has the scripts below, run in this order. Only the
files marked (included) are in this repository. The others are part of the study's
data cleaning but are not included for this class project.

### Cleaning (`02_cleaning/scripts`)
- `01_import.Rmd`: Reads the blinded single and double entry Access databases into R,
checks that no treatment colors appear, and saves a dated R copy of each database
- `02_reconcile.Rmd`: Compares the single and double entry databases form by form and
lists every value that differs, so it can be checked against the paper clinic cards
and corrected in Access
- `03_build_change_log.Rmd`: Builds a log of every correction made to the databases
- `04_convert_variables.Rmd` (included): Converts dates, ultrasound gestational age,
measurements and background variables from text to dates and numbers

### Data management (`03_data_management/scripts`)
- `01_build_ga_analysis_dataset.Rmd` (included): Builds the gestational duration
analysis dataset

### Analysis (`04_analysis/scripts`)
- `01_ga_analysis.Rmd` (included): Runs the analysis and creates the tables and figures

### Other
- `README.md` (included): This file

## Project Folder Structure

The data and scripts are kept in a WashU Box folder called `COGENT_data`, which is only
available to the study team. Each step reads only from the folder before it.
`01_raw_data`: Dated R copies of the blinded Access databases, made by `01_import.Rmd`.
Corrections are made in Access and a new dated copy is made, so earlier copies stay
as they were.
`02_cleaning`: Cleaning scripts, their outputs (import summaries and reconciliation
files), the cleaning and change logs, and the converted data (`cleaned_data`)
`03_data_management`: The data management script and the gestational duration
analysis dataset (`analysis_datasets`)
`04_analysis`: The analysis script and its outputs (tables and figures)
`05_reference`: The data dictionary and other reference documents
`COGENT_data.Rproj`: The RStudio project file, which sets the file paths

## What the Code Does

- Converts variables to the right format (for example, ultrasound gestational age from
weeks + days to days)
- Links the antenatal, postpartum, infant and background records for each woman
- Calculates gestational duration as gestational age at the first ultrasound plus the
days from the ultrasound to delivery
- Flags each exclusion for the modified intention-to-treat (mITT) population:
miscarriage, stillbirth, maternal death, withdrawal, loss to follow-up, twin
pregnancy, enrollment after 30+0 weeks, and no ultrasound
- Creates Table 1 (characteristics at enrollment of all enrolled women, by group)
- Compares gestational duration between groups with the Wilcoxon-Mann-Whitney test and
Hodges-Lehmann estimate (unadjusted) and ordinal logistic regression adjusted for
maternal age and number of previous pregnancies, and checks the model assumptions
- Creates Table 2 (gestational duration by group), Figure 2 (histograms of
gestational duration by group), and the counts for the CONSORT flow diagram
- Table 1, Table 2 and Figure 2 are saved in `04_analysis/outputs`.

## How to Run the Code

The code needs the COGENT data, which are not included here, so it can only be run by
the study team. It was run in R version 4.4.1.

1) Place the scripts in the matching folders of the `COGENT_data` Box folder
2) Open `COGENT_data.Rproj` in RStudio, so file paths start from the project folder
3) Install any missing packages: here, gtsummary, flextable, rms
4) Knit the files in this order, checking the file names in each file's Settings chunk:
`04_convert_variables.Rmd`, then `01_build_ga_analysis_dataset.Rmd`, then
`01_ga_analysis.Rmd`

## Author

Name: Eliza Kleban
Course: Advanced Data Analysis (PHCC 6009)
Date: November 30, 2026
