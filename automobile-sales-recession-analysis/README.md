# Automobile Sales Analysis During Economic Recessions

An exploratory data analysis and interactive dashboard project built with Python, Pandas, Matplotlib, Seaborn, Plotly and Dash.

## Project Overview

This project investigates how economic recessions affect automobile sales for XYZAutomotives, a fictional automotive company. The objective is to transform historical sales and economic indicators into clear visual insights that support business decision-making.

The project was developed as the final assignment of IBM's **Data Visualization with Python** course on Coursera.

## Business Questions

- How do automobile sales change during recessions compared with non-recession periods?
- Which vehicle categories are more resilient during economic downturns?
- How do advertising expenditure, seasonality, consumer confidence and vehicle prices relate to sales?
- How do GDP and unemployment vary alongside automobile sales?
- How can an interactive dashboard make these patterns accessible to stakeholders?

## Dataset

The [automobile sales dataset](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/d51iMGfp_t0QpO30Lym-dw/automobile-sales.csv) is provided by IBM Skills Network. It is synthetic and intended for educational analysis, not actual market forecasting.

The assignment identifies recession periods in 1980, 1981–1982, 1991, 2000–2001, late 2007–mid-2009 and February–April 2020.

| Variable | Description |
|---|---|
| `Date` | Month-end observation date |
| `Year`, `Month` | Time attributes |
| `Recession` | 1 = recession; 0 = non-recession |
| `Automobile_Sales` | Number of vehicles sold |
| `GDP` | GDP per capita in USD |
| `unemployment_rate` | Monthly unemployment rate |
| `Consumer_Confidence` | Synthetic consumer confidence index |
| `Seasonality_Weight` | Seasonal sales weight; 1 represents neutral seasonality |
| `Price` | Average vehicle price |
| `Advertising_Expenditure` | Company advertising expenditure |
| `Vehicle_Type` | Vehicle category |
| `Competition` | Market competition indicator |

Vehicle categories: SuperMiniCar, SmallFamilyCar, MediumFamilyCar, ExecutiveCar and Sports.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming and analysis |
| Pandas | Filtering, grouping and aggregation |
| Matplotlib | Static charts and customization |
| Seaborn | Statistical and comparative visualizations |
| Plotly Express | Interactive charts |
| Dash | Web dashboard, layout and callbacks |
| Jupyter Notebook | Exploratory analysis and documentation |

## Part 1 — Exploratory Data Analysis

The analysis uses filtering, `groupby()`, `mean()`, `sum()`, `agg()` and `reset_index()` to prepare data for visualization.

| Task | Visualization | Analytical purpose |
|---|---|---|
| 1.1 | Line chart | Track average automobile sales by year |
| 1.2 | Dual-series line chart | Compare advertising expenditure and sales in non-recession periods |
| 1.3 | Grouped bar chart | Compare average sales by vehicle type and economic condition |
| 1.4 | Side-by-side line charts | Compare GDP trends during recession and non-recession periods |
| 1.5 | Bubble chart | Explore monthly sales and seasonality weights outside recessions |
| 1.6 | Scatter plots | Explore consumer confidence and vehicle price relationships with recession sales |
| 1.7 | Pie chart | Compare advertising expenditure shares across economic conditions |
| 1.8 | Pie chart | Examine advertising expenditure by vehicle type during recessions |
| 1.9 | Line chart | Explore unemployment and sales by vehicle type during recessions |

### 1.1 — Annual automobile sales

Average sales by year, with recession annotations.

![1.1 — Annual automobile sales](./images/01_yearly_sales.png)

### 1.2 — Advertising and sales

Average annual advertising expenditure and sales outside recessions. The trends sometimes align, but use different units.

![1.2 — Advertising and sales](./images/02_advertising_sales.png)

### 1.3 — Sales by economic period

Average sales are lower during recessions.

![1.3 — Sales by economic period](./images/03a_economic_period.png)

### 1.3 — Sales by vehicle type

Sales decline across all vehicle categories during recessions; SuperMiniCar has the highest recession average.

![1.3 — Sales by vehicle type](./images/03b_vehicle_types.png)

### 1.4 — GDP comparison

Separate line charts show GDP fluctuations across economic conditions.

![1.4 — GDP comparison](./images/04_gdp.png)

### 1.5 — Seasonality

Monthly sales outside recessions, with bubble size representing seasonality weight.

![1.5 — Seasonality](./images/05_seasonality.png)

### 1.6 — Consumer confidence

Scatter plot exploring the relationship between confidence and sales during recessions.

![1.6 — Consumer confidence](./images/06a_confidence.png)

### 1.6 — Vehicle price

Scatter plot exploring price and sales during recessions.

![1.6 — Vehicle price](./images/06b_price.png)

### 1.7 — Advertising by economic period

Total advertising expenditure is higher outside recessions; totals do not adjust for different period lengths.

![1.7 — Advertising by economic period](./images/07_advertising_period.png)

### 1.8 — Advertising by vehicle type

Share of total recession advertising expenditure by vehicle category.

![1.8 — Advertising by vehicle type](./images/08_advertising_vehicle.png)

### 1.9 — Unemployment and sales

Sales vary by unemployment rate and vehicle type, with notable spikes rather than a uniformly decreasing trend.

![1.9 — Unemployment and sales](./images/09_unemployment.png)

### Example: Comparing vehicle sales across economic conditions

```python
sales = df.groupby(['Recession', 'Vehicle_Type'])['Automobile_Sales'].mean().reset_index()
sns.barplot(data=sales, x='Recession', y='Automobile_Sales', hue='Vehicle_Type')
plt.xticks([0, 1], ['Non-Recession', 'Recession'])
plt.show()
```

## Part 2 — Interactive Dashboard

The **Automobile Sales Statistics Dashboard** provides two report modes through interactive dropdown menus.

### Recession Period Statistics

- Average automobile sales by recession year (line chart).
- Average sales by vehicle type (bar chart).
- Advertising expenditure share by vehicle type (pie chart).
- Average sales by unemployment rate and vehicle type (bar chart).

*Dashboard screenshot not included in this recovered package. Run the dashboard source to view this report.*

### Yearly Statistics

- Average yearly automobile sales across the full dataset (line chart).
- Total monthly automobile sales (line chart).
- Average sales by vehicle type for the selected year (bar chart).
- Total advertising expenditure by vehicle type for the selected year (pie chart).

*Dashboard screenshot not included in this recovered package. Run the dashboard source to view this report.*

### How the Dashboard Works

| Dash component | Function |
|---|---|
| `dash.Dash(__name__)` | Initializes the application |
| `html.Div()` | Organizes dashboard components |
| `html.H1()` | Displays the dashboard title |
| `dcc.Dropdown()` | Allows report and year selection |
| `dcc.Graph()` | Displays interactive Plotly figures |
| `@app.callback()` | Registers reactive functions |
| `Input()` | Identifies properties that trigger updates |
| `Output()` | Identifies properties to update |

The year dropdown is enabled only when **Yearly Statistics** is selected. Selecting a report type or year triggers the output callback, which prepares the relevant data and returns the charts.

```python
@app.callback(
    Output('select-year', 'disabled'),
    Input('dropdown-statistics', 'value')
)
def update_input_container(selected_statistics):
    return selected_statistics != 'Yearly Statistics'
```

## Key Findings

- Average sales are substantially lower during recessions across all five vehicle categories.
- SuperMiniCar records the highest average sales during recession periods, suggesting smaller vehicles may be more resilient in this synthetic dataset.
- ExecutiveCar and Sports are the two lowest-selling categories in both economic conditions.
- Advertising expenditure and sales sometimes move together during non-recession periods, but their trends are not consistently aligned.
- GDP fluctuates in both economic conditions; the plots alone do not establish a causal relationship with sales.

## Business Implications

The findings suggest that an automotive business could investigate smaller-vehicle demand during downturns, monitor economic indicators when planning inventory, and evaluate advertising effectiveness by vehicle category. These are hypotheses for further investigation, not validated recommendations based on real market data.

## Repository Structure

```text
automobile-sales-recession-analysis/
├── README.md
├── DV0101EN_labs_v6_Final Project_DV0101EN-Final-Assign-Part1.ipynb
├── DV0101EN-Final-Assign-Part-2-Questions.py
└── images/
    └── 11 notebook chart images
```

[View the analysis notebook](./DV0101EN_labs_v6_Final%20Project_DV0101EN-Final-Assign-Part1.ipynb) · [View the dashboard source](./DV0101EN-Final-Assign-Part-2-Questions.py)

## Installation and Usage

Install the dependencies:

```bash
pip install pandas numpy matplotlib seaborn plotly dash more-itertools jupyter folium
```

Run the dashboard from the `automobile-sales-recession-analysis` folder:

```bash
python DV0101EN-Final-Assign-Part-2-Questions.py
```

Open `http://127.0.0.1:8050` in a browser. Select a report type and, for yearly statistics, a year. Internet access is required by the supplied code to load the dataset.

## Limitations and Future Improvements

- The data is synthetic, so the findings cannot be generalized to real automobile markets.
- Visual relationships do not establish causation.
- The current dashboard code aggregates monthly sales across all years. A future improvement is to use the selected year's filtered data for the monthly chart, as specified in the assignment.
- The year dropdown could be generated dynamically from available dataset years.
- Additional improvements could include responsive layouts, KPI cards and statistical correlation analysis.

## Skills Demonstrated

Data wrangling, exploratory data analysis, time-series visualization, categorical comparison, data storytelling, interactive dashboard development, reactive programming and communication of business insights.

## Acknowledgments

IBM Skills Network and Coursera — Data Visualization with Python. This educational portfolio project is based on the course's final assignment and supplied synthetic dataset.
