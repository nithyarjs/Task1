# Task 1 - Data Cleaning and Preprocessing

## Objective
Clean a raw dataset by identifying missing values, duplicates, inconsistent text, date formats, column names and data types.

## Dataset
**Netflix Movies and TV Shows** (7,787 rows in the 20-Apr-2021 TidyTuesday snapshot).

Source CSV: https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2021/2021-04-20/netflix_titles.csv  
Dataset documentation: https://github.com/rfordatascience/tidytuesday/tree/main/data/2021/2021-04-20

This is a public community dataset snapshot based on the Netflix titles dataset; it is not a live Netflix catalogue.

## Tools
- Python 3
- Pandas

## Files
- `cleaning.py` - complete cleaning script; downloads the raw CSV on first run.
- `netflix_titles_raw.csv` - downloaded source data (created when the script runs).
- `netflix_titles_cleaned.csv` - cleaned output (created when the script runs).
- `cleaning_summary.txt` - generated summary of changes and missing-value counts.

## How to run
1. Install Python 3.
2. Open a terminal in this folder.
3. Install the dependency: `pip install pandas`
4. Run: `python cleaning.py`
5. The script downloads the source CSV if it is not already present, cleans it, and saves the cleaned CSV and summary in this folder.

Internet access is needed only for the first run if the raw CSV is not already present.

## Cleaning steps
1. Inspect dataset dimensions, missing values and duplicate rows.
2. Normalize headers to lowercase snake_case and trim whitespace.
3. Remove exact duplicates and duplicate `show_id` records.
4. Standardize `type` as `Movie` / `TV Show` and country names to title case.
5. Fill missing director, cast, country, rating and duration with `Unknown`.
6. Remove rows with missing titles.
7. Convert `date_added` to datetime and `release_year` to nullable integer.
8. Extract numeric duration and its unit into separate columns.
9. Export the cleaned dataset and a text summary.

**Data-quality note:** Missing `date_added` values are left blank because the actual dates cannot be known safely. The script does not fabricate values.
