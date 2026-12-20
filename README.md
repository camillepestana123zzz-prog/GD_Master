# Hazard anticipation in the Green Dino driving simulator

**MSc Psychology · Human Factors and Engineering Psychology · University of Twente**

How do drivers adjust their speed when a pedestrian becomes visible near a crossing? This exploratory pilot study examines whether those responses change with practice and whether the measurements support individual learning curves.

Participants repeated Lesson 15 for up to 12 trials across three sessions. Each trial included a pedestrian crossing section and a railway crossing section. The analyses relate changes in driving behaviour to self-reported mental fatigue.

## Reading the analyses

Open any file below to inspect the R code. The numbers give the order for running the analyses in Quarto.

| Step | File | What it does |
| --- | --- | --- |
| 01 | [Data preparation](analysis/01_data_preparation.qmd) | Aligns coded hazard encounters with simulator samples, reconstructs velocity at approximately 10 Hz and checks recording coverage. |
| 02 | [Driving performance](analysis/02_driving_performance.qmd) | Examines speed regulation, driving errors and fluency. Compares automatic detection of deceleration with manual review at pedestrian crossings. |
| 03 | [Questionnaires](analysis/03_questionnaires.qmd) | Describes participant characteristics, models ordinal fatigue ratings and relates fatigue to trial-level driving performance. |
| 04 | ECG and heart rate variability | Planned. The ECG analysis will be added separately. |

### How the files connect

Step 01 produces one record per hazard encounter, a continuous velocity profile for each usable encounter and trial-level summaries. Step 02 uses these files to examine individual trajectories. It saves one row per participant and trial in `Driving_Performance.rds`. Step 03 joins that file to the questionnaire ratings by participant and trial.

| Measure | Interpretation |
| --- | --- |
| Relative response delay | Percentage of the encounter that elapsed before sustained deceleration. The trial summary assigns zero to responses already underway at first visibility. |
| Peak deceleration | Strongest deceleration during a qualifying response. |
| Deceleration variance | Variation in deceleration within a response. |
| Response proportion | Fraction of encounters with a detected onset or deceleration already underway. |

## Running the analyses locally

The public repository contains code and documentation. Reproducing the results requires access to the private study files. Participant records, trial mappings, manual corrections, fitted models and rendered reports are excluded.

1. Open the `analysis` folder in RStudio with R and Quarto installed. Install the required packages once.

   ```r
   install.packages(c("tidyverse", "knitr", "scales", "brms"))
   ```

2. Place the trusted local configuration at `~/GD_private.R` or set the `GD_CONFIG` environment variable to its full path. Keep it outside the repository. It defines local folders, the participant roster, recording corrections, course and lesson mappings, example selections and questionnaire file patterns.
3. Render steps 01 and 02 in order. Use a private working copy for rendering. The resulting Word documents can contain participant-level information.
4. For the first run of step 03, supply the saved fatigue model or run the model-fitting chunk in section 3.5 manually before rendering the questionnaire document. Fitting the model requires a working Stan toolchain. Later renders load the saved fit.

### Required private inputs

| Step | Files |
| --- | --- |
| 01 | Each participant’s coded events file and simulator sample exports in the original participant folder structure. |
| 02 | Prepared data from step 01, `Driving_Error_Occurrences.csv`, the validation key and manual ratings in `Response_Validation/`, and verified corrections in `Automatic_Response_Review/`. |
| 03 | Three questionnaire exports, the fatigue model and the trial summaries from step 02. |

The validation checks reflect the original pilot sample. A different dataset may require changes to the expected counts and recording corrections.

## Updating the repository

Keep the numbered filenames stable so that GitHub records changes in one place. Add the reviewed ECG source as `analysis/04_ecg.qmd` and update the table above when it is ready. Check the source text and filenames for identifiers before each upload. The local Git ignore rules do not screen files uploaded through the website.
