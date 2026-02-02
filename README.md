# Phenotypic Horizon and Boundary-Aware Deployment

This repository contains code to reproduce the analyses for the study:

> When Medical AI Fails at the Extremes: Boundary-Aware Deployment for Safe Global Use

## Data
- Development cohort: KNHANES (2008–2011)
- External validation cohort: NHANES (1999–2006)
- Raw data are not publicly available due to data use agreements.

## Environment
- R version: 4.5.0
- Key packages: xgboost, ranger, caret

## Reproducibility
Scripts should be run in the following order:
1. scripts/01_preprocessing.R
2. scripts/02_model_training.R
3. scripts/03_evaluation.R

## Disclaimer
This code is provided for research reproducibility only and is not intended for clinical use.
