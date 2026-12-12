# Task 1: Data Cleaning and Preprocessing

## 1. Project Overview
This project focuses on cleaning and preprocessing the Netflix Movies and TV Shows dataset using Python and Pandas. The objective is to improve data quality by identifying and handling missing values, duplicate records, inconsistent text, date formats, column names, and data types.

## 2. Objective
- Identify and handle missing values.
- Remove duplicate records.
- Standardize inconsistent text values.
- Normalize column names.
- Convert columns into appropriate data types.
- Extract useful information from duration values.
- Generate a cleaned dataset and cleaning summary.

## 3. Dataset Information
**Dataset:** Netflix Movies and TV Shows

**Source:** TidyTuesday – 20 April 2021

**Number of Records:** 7,787 rows (raw snapshot)

**Dataset Link:**  
https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2021/2021-04-20/netflix_titles.csv

**Documentation:**  
https://github.com/rfordatascience/tidytuesday/tree/main/data/2021/2021-04-20

*Note: This is a historical community dataset snapshot, not a live Netflix catalogue.*

## 4. Technologies Used
- Python 3
- Pandas
- Google Colab

## 5. Data Cleaning Steps
1. Inspected dataset dimensions and missing values.
2. Standardized column names into lowercase snake_case.
3. Removed exact duplicate rows and duplicate show IDs.
4. Standardized content types as Movie and TV Show.
5. Converted country names into title case.
6. Replaced missing director, cast, country, rating, and duration values with "Unknown".
7. Removed records with missing titles.
8. Converted date_added into datetime format and release_year into nullable integer format.
9. Extracted numeric duration and duration unit into separate columns.
10. Exported the cleaned dataset and generated a cleaning summary.

**Data Quality Note:** Missing date_added values were kept blank because the actual dates could not be determined reliably.

## 6. Project Files
| File Name | Description |
|---|---|
| `cleaning.py` | Python data cleaning script |
| `netflix_titles_raw.csv` | Original dataset |
| `netflix_titles_cleaned.csv` | Cleaned dataset |
| `cleaning_summary.txt` | Summary of cleaning operations |

*The CSV and summary files are generated when the cleaning script is executed.*

## 7. How to Run
1. Open Google Colab.
2. Create a new Python notebook.
3. Install Pandas:
   `!pip install pandas`
4. Load the Netflix dataset using Pandas.
5. Execute the data cleaning steps.
6. Export the cleaned CSV and summary files.

## 8. Expected Outcome
The project produces a cleaned and structured Netflix dataset with improved consistency and data quality. The cleaned data can be used for further analysis and visualization.

## 9. Conclusion
This task provided practical experience in data cleaning and preprocessing using Python and Pandas. It helped develop an understanding of missing-value handling, duplicate removal, data standardization, data type conversion, and dataset preparation.

---

**Internship Task:** 1 – Data Cleaning and Preprocessing  
**Domain:** Data Analytics
