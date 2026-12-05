# Scripts and Code Guide

## Overview

This folder contains the Python scripts and Jupyter notebooks used to complete the PM2.5 forecasting analysis. The files are organized to follow the major stages of the project from data pre-processing to final model evaluation.

You should complete the steps in the order listed below and refer to the project rubric for detailed instructions.

## 1. Data Pre-Processing

**Files:**

- `preprocessing_without_interpolation.ipynb`
- `preprocessing_with_interpolation.ipynb`

These notebooks prepare the EPA data for analysis. They combine the annual datasets, filter the Albemarle Monitoring Site measurements, apply the measurement-selection criteria, and create a complete daily time series.

The notebooks also demonstrate two approaches to handling missing measurements:

- Leaving missing values blank
- Forward filling missing values using the previous recorded measurement

Compare the resulting datasets and consider how each approach affects forecasting performance.

## 2. Model Training and Validation

**Files:**

- `model_training.py`
- `validation_models.py`

These scripts train and compare ARIMA and SARIMA forecasting models.

The training and validation process uses:

- Training period: 2021–2023
- Validation period: 2024

The scripts evaluate candidate models using Mean Absolute Error (MAE). The validation results are used to select the forecasting model.

`validation_models.py` is a helper module imported by `model_training.py`. It should not be run separately.

## 3. Model Diagnostics

**File:** `model_diagnostics.py`

This script examines the selected model's performance and forecasting errors. It produces diagnostic information and visualizations to help identify patterns in model errors and potential limitations.

## 4. Final Model Refit

**File:** `refit_selected_model.py`

This script refits the selected forecasting model using the combined 2021–2024 data. The selected model settings remain fixed after the validation stage.

## 5. Final Evaluation

**File:** `evaluation.py`

This script evaluates the final model using the 2025 test period. It generates next-day predictions and compares model performance against the persistence baseline, which assumes tomorrow's PM2.5 concentration will equal today's.

The final evaluation reports:

- Model MAE
- Baseline MAE
- Percentage improvement over the baseline
- Actual versus predicted PM2.5 concentrations

## 6. Software Requirements

The original project was tested using Python 3.14.7 and specific versions of its Python libraries.

Refer to the original project's `requirements.txt` file for the tested package versions and installation instructions.

**Original Project 2 Repository:**
[https://github.com/nguyena221/DS4002-project2](https://github.com/nguyena221/DS4002-project2)

**Important:** Some scripts depend on the original project's folder structure and data files. Follow the instructions in the repository before running the scripts. Do not assume that copying an individual script into a different folder structure will make it run without changes.
