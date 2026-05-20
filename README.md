# UNESCO Brazil Education Indicators Analysis

A data analysis project exploring Brazilian education indicators from the UNESCO Institute for Statistics (UIS) database using Python and interactive visualizations.

## Project Overview

This project analyzes educational attainment and development indicators in Brazil over multiple years using UNESCO SDG-related datasets.

The analysis focuses on:
- Average values over time
- Sum of indicators by year
- Number of records (Count)
- 50th Percentile (Median)

Interactive charts were created using Plotly to better visualize trends and patterns in the data.

---

## Technologies Used

- Python
- Pandas
- Plotly
- Google Colab / Jupyter Notebook

---

## Dataset Source

UNESCO Institute for Statistics (UIS)

The dataset contains educational indicators related to:
- Educational attainment
- School completion rates
- SDG education metrics
- Longitudinal educational data for Brazil

---

## Features

- Data cleaning and preprocessing
- Aggregation by year
- Statistical analysis
- Interactive visualizations
- Time-series analysis

---

## Example Metrics Analyzed

### Average by Year
Shows the average educational indicator values over time.

### Sum by Year
Displays the total accumulated values for each year.

### Count by Year
Represents the number of records available per year.

### 50th Percentile (Median)
Highlights the median value distribution across years.

---

## Sample Code

```python
df_stats = df.groupby("YEAR")["VALUE"].agg(
    Average="mean",
    Sum="sum",
    Count="count",
    Percentile_50=lambda x: x.quantile(0.50)
).reset_index()
```

---

## Visualization Example

```python
fig = px.line(
    df_stats,
    x="YEAR",
    y="Average",
    markers=True,
    title="Average by Year"
)
```

---

## Skills Demonstrated

- Data Analysis
- Exploratory Data Analysis (EDA)
- Data Aggregation
- Statistical Metrics
- Interactive Data Visualization
- Educational Data Analysis
- SDG/UNESCO Data Interpretation

---

## Author

Van Lee Pereira  
International Relations Graduate | Data Analytics Enthusiast | Python & SDG Data Analysis  

LinkedIn:  
https://www.linkedin.com/in/van-lee-pereira-90077b40/
