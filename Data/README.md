# Data Acquisition and Preparation Instructions

**Important:** The raw EPA data files are not included in this repository. You must download the five PM2.5 CSV files (2021–2025) from the EPA AirData website using the instructions below before beginning the data pre-processing steps.

## 1. Data Source

This project uses publicly available air quality measurements from the U.S. Environmental Protection Agency (EPA) Air Quality System (AQS).

**EPA AirData Download Page:**
[https://aqs.epa.gov/aqsweb/airdata/download_files.html#AQI](https://aqs.epa.gov/aqsweb/airdata/download_files.html#AQI)

The dataset contains daily PM2.5 measurements collected between January 1, 2021, and December 31, 2025, at the Albemarle Monitoring Site in Virginia.

## 2. Download the Data

1. Open the EPA AirData download page linked above
2. Locate the section titled **Daily Data**
3. Find the **Particulates** category
4. Under **PM2.5 FRM/FEM Mass (88101)**, download the annual ZIP files for:
   - 2021: `daily_88101_2021.zip`
   - 2022: `daily_88101_2022.zip`
   - 2023: `daily_88101_2023.zip`
   - 2024: `daily_88101_2024.zip`
   - 2025: `daily_88101_2025.zip`
5. Extract the CSV file from each ZIP folder
6. Keep the five CSV files together in a working folder so they can be combined during pre-processing

**Important:** Download the daily files for parameter code 88101, not the hourly files or the non-FRM/FEM PM2.5 files.

## 3. Identify the Monitoring Site

The project focuses on the Albemarle Monitoring Site, identified by the following AQS site information:

- State Code: `51` (Virginia)
- County Code: `003` (Albemarle County)
- Site Number: `0001`
- Full AQS Site ID: `51-003-0001`

After combining the annual files, filter the dataset to retain only records from this monitoring site.

## 4. Data Pre-Processing Requirements

Apply the following filters and decisions to the combined dataset:

1. **Parameter Code:** Retain PM2.5 measurements with parameter code `88101`
2. **Monitoring Site:** Retain only AQS Site `51-003-0001`
3. **Primary Occurrence Code (POC):**
   - Use EPA corrected POC `23` records before August 2023
   - Use POC `3` records beginning in August 2023
4. **Sample Duration:** Retain records with a sample duration of `1` HOUR
5. **Daily Measurement:** Use the daily Arithmetic Mean as the PM2.5 concentration
6. **Measurement Coverage:** Retain dates with at least 18 of the 24 possible hourly measurements. Dates with fewer than 18 measurements should be treated as missing.
7. **Event Type:** If both event-included and event-excluded daily averages are available for a date, use the event-included average

Preserve the date, daily PM2.5 concentration, observation coverage, event type, and measurement method information during pre-processing.

## 5. Missing Dates

Create a complete daily date range from January 1, 2021, through December 31, 2025.

Identify dates without a valid PM2.5 measurement and represent their concentrations as missing values rather than removing the dates from the time series.

Document the number of measured and missing dates in the cleaned dataset.

## 6. Expected Cleaned Dataset

After pre-processing, the cleaned dataset should contain one row per calendar date and include the following information:

- date: Calendar date of the measurement
- pm25_average: Daily average PM2.5 concentration
- observation_count: Number of hourly measurements recorded
- observation_percentage: Percentage of the 24 possible hourly measurements recorded
- event_type: Event status associated with the measurement
- measurement_method: Measurement method information

The final dataset should cover the full five-year period, including dates with missing PM2.5 values.
