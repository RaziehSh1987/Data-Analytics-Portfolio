# World Happiness Report 2016 — Data Analysis & Interactive Dashboard

## Project Overview

This AI-assisted data analytics project explores economic, social, and health-related factors associated with happiness across 157 countries and 10 regions using the World Happiness Report 2016 dataset. The project was completed as part of IBM's *Generative AI: Enhance your Data Analytics Career* course on Coursera.

## Objectives

- Clean data, correct data types, and handle missing numerical values using column means.
- Explore relationships between happiness and economic, health, and social factors.
- Compare happiness scores across geographical regions.
- Build interactive visualizations and an HTML dashboard.
- Communicate analytical findings through data storytelling.

## Tools and Technologies

Python, Pandas, NumPy, Plotly, Jupyter Notebook, HTML, CSS, Generative AI, and prompt engineering.

## Project Files

| File | Description |
| --- | --- |
| `world_happiness_analysis.ipynb` | Data preparation, exploratory analysis, visualizations, dashboard generation, and storytelling |
| `2016_cleaned.csv` | Cleaned dataset with 157 rows, 13 columns, and no missing values |
| `dashboard.html` | Interactive HTML dashboard with four visualizations |

## Visualizations

1. Grouped bar chart of GDP and health contributions for the top 10 happiest countries (notebook).
2. Pearson correlation heatmap of happiness-related factors.
3. Scatter plot of GDP contribution versus happiness score, colored by region.
4. Pie chart comparing mean country-level happiness scores across regions.
5. World choropleth map of GDP contributions with health-related information in hover tooltips.

The HTML dashboard includes visualizations 2–5.

## Key Findings

| Factor | Pearson correlation with happiness score |
| --- | ---: |
| Economy (GDP per Capita) | 0.790 |
| Health (Life Expectancy) | 0.759 |
| Family / social support | 0.739 |
| Freedom | 0.567 |
| Trust (Government Corruption) | 0.402 |
| Generosity | 0.157 |

Australia and New Zealand had the highest unweighted regional average happiness score (7.32), followed by North America (7.25) and Western Europe (6.69). Sub-Saharan Africa had the lowest (4.14).

## How to Run

Install the dependencies:

```bash
pip install pandas numpy plotly requests seaborn notebook
```

Open `world_happiness_analysis.ipynb` in Jupyter Notebook or JupyterLab and run all cells. The notebook downloads the original course dataset from the IBM Skills Network URL, so internet access is required for that step. It generates the cleaned CSV and the HTML dashboard.

Alternatively, download `dashboard.html` and open it in a web browser. The map may require an internet connection to load geographic boundary data.

## Limitations

- The analysis uses 2016 country-level data and cannot establish causality or individual-level demographic relationships.
- GDP and health columns represent contributions to the happiness score, not raw GDP in dollars or life expectancy in years.
- Because these factors are components of the report's explanatory model, correlations should not be interpreted as independent causal evidence.
- Missing numerical values are imputed with column means, which may affect the analysis.
- Regional averages are unweighted across countries; pie-chart percentages are shares of summed regional means, not shares of happy people.

## Data Source and Acknowledgments

- [World Happiness Report dataset (Kaggle)](https://www.kaggle.com/datasets/unsdsn/world-happiness/data), listed as CC0 Public Domain.
- [Modified 2016 dataset for IBM Skills Network guided project](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMSkillsNetwork-AI0272EN-SkillsNetwork/labs/dataset/2016.csv).
- Guided learning project: IBM, *Generative AI: Enhance your Data Analytics Career* (Coursera).

Generative AI was used to assist in generating Python code and the analytical narrative. The course materials and notebook template remain subject to their respective copyright and usage terms.
