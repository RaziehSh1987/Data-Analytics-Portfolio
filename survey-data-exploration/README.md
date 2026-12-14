# Global Developer Survey — Data Exploration

## Overview

This introductory exploratory data analysis (EDA) project uses Python and Pandas to explore a worldwide developer survey. It demonstrates dataset inspection, categorical-to-numerical transformation, descriptive statistics, and unique-value analysis.

## Tools and Technologies

- Python 3
- Pandas
- Jupyter Notebook

## Analysis Workflow

1. Load the survey CSV using `pd.read_csv()`.
2. Preview the first five rows using `df.head()`.
3. Inspect the original dataset dimensions using `df.shape`.
4. Map categorical age ranges to representative numeric values using `map()`.
5. Calculate the approximate mean age using `mean()`.
6. Count unique country values and check for missing values using `nunique()` and `isna()`.

## Key Results

| Metric | Reported result |
| --- | ---: |
| Survey records | 65,457 |
| Original columns | 114 |
| Approximate mean age | 32.68 years |
| Unique country values (original method) | 186 |

The mean age is an estimate based on representative values for age ranges, not exact individual ages. The reported country count was calculated using `len(set(df['Country']))` and should be verified with `nunique()` to exclude missing values.

## Project File

- [Survey_Data_Exploration.ipynb](./Survey_Data_Exploration.ipynb) — analysis code and recorded numerical outputs.

## How to Run

1. Install the required packages:

   ```bash
   pip install pandas notebook
   ```

2. Obtain the original survey CSV and place it alongside the notebook, or update `file_path` in the notebook.
3. Open the notebook in Jupyter and run all cells.

The original CSV is not included. The recorded outputs were supplied from the lab and have not been independently reproduced; the first-five-row preview requires running the notebook with the dataset.

## Skills Demonstrated

- Data loading and inspection
- Exploratory data analysis
- Categorical data transformation
- Descriptive statistics
- Missing-value awareness
- Unique-value analysis

## Acknowledgments

Completed as an educational data exploration lab. The survey data belongs to its original provider.
