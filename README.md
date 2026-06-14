# Monthly Business Summary

## Overview
This project analyzes monthly business data using Python and pandas. It loads a CSV file, creates a proper date column, calculates profit from revenue and cost, summarizes the data by month, creates charts, and exports a clean summary file.

## Objective
The goal of this project is to understand monthly business performance by answering questions such as:
- How does revenue change month to month?
- How does cost compare to revenue?
- What is the monthly profit trend?
- Which month performed best?

## Dataset
The dataset used in this project is a simple CSV file containing monthly business figures.

### Main columns
- `Month`
- `Year`
- `Revenue`
- `Cost`

### File
- `monthly_data.csv`

## Tools Used
- Python
- pandas
- matplotlib
- Git
- GitHub

## Project Workflow
This project follows a simple end-to-end analyst workflow:

1. Load the CSV file into pandas.
2. Inspect the data.
3. Create a proper `Date` column from `Year` and `Month`.
4. Calculate `Profit` using `Revenue - Cost`.
5. Group and summarize the data by month.
6. Create charts to visualize business performance.
7. Export the summary as a CSV file.

## Key Calculations
### Profit formula
```python
df["Profit"] = df["Revenue"] - df["Cost"]
```

### Date creation
```python
df["Date"] = pd.to_datetime(df["Year"].astype(str) + "-" + df["Month"].astype(str) + "-01")
```

## Key Findings
Replace these with your actual findings after you run the project.

Example:
- Revenue increased overall across the five months.
- Profit stayed positive in every month.
- Month 5 had the highest revenue.
- The profit trend line showed gradual improvement over time.

## Visualizations
This project includes:
- A **line chart** for monthly profit trend.
- A **bar chart** for revenue by month.

You can add screenshots of your charts here later if you want.

## Project Files
- `monthly_data.csv` — raw input data
- `monthly_business_analysis.py` — main Python analysis script
- `monthly_summary.csv` — exported summary output
- `README.md` — project documentation

## How to Run the Project

### 1. Install required libraries
```bash
pip install pandas matplotlib
```

### 2. Run the Python script
```bash
python monthly_business_analysis.py
```

## Example Output
The exported summary file should contain:
- `Month`
- `Revenue`
- `Cost`
- `Profit`

## What This Project Demonstrates
This project demonstrates:
- CSV handling with pandas
- Datetime creation and conversion
- Calculated columns
- Grouping and aggregation
- Data visualization
- Exporting outputs for reporting

## Possible Improvements
Some ways to improve this project in the future:
- Add more months of data
- Include category or region breakdowns
- Compare year-over-year performance
- Add SQL analysis alongside pandas
- Build an interactive dashboard version

## Repository Purpose
This repository is part of a beginner data analyst portfolio and is designed to show practical Python data analysis skills in a simple, clear, and reproducible way.