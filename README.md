Target Corporation Quarterly Revenue Analysis

Overview

This project analyzes and predicts Target Corporation's quarterly revenue using historical financial data and an ordinary least squares (OLS) regression model.

The analysis examines two major patterns in Target's revenue:

Long-term revenue growth over time

Seasonal differences between fiscal quarters, particularly the recurring fourth-quarter holiday peak

The model was trained on the first 75% of the observations and evaluated on the remaining 25% to measure how accurately it predicts more recent quarterly revenue.

Project Objective

The purpose of this project is to answer the following questions:

Has Target's quarterly revenue generally increased over time?

How strongly does the fourth quarter affect revenue?

Does first-quarter revenue differ from the middle quarters?

How accurately can a trend-and-seasonality regression model predict future observations?

Dataset

The notebook uses the qSales_2024.csv dataset and filters the records to Target Corporation using the ticker symbol TGT.

The Target dataset contains:

93 quarterly observations

A period from January 2001 to January 2024

Fiscal-quarter information

Quarterly sales/revenue values

Company and reporting metadata

The CSV file must be placed in the same directory as the notebook before running the analysis.

Methodology

1. Data Preparation

The analysis:

Imports the quarterly sales dataset

Filters the data for Target Corporation

Converts reporting dates to a datetime format

Sorts the observations chronologically

Creates a sequential time variable

2. Exploratory Analysis

A line chart is used to visualize Target's quarterly revenue over time. The graph shows both long-term growth and recurring seasonal peaks.

3. Feature Engineering

Two dummy variables are created:

q4_dummy_variable: equals 1 for fiscal fourth-quarter observations

q1_dummy_variable: equals 1 for fiscal first-quarter observations

Fiscal quarters two and three form the model's reference category.

4. Training and Testing Split

Because this is time-series data, the observations are divided chronologically rather than randomly:

Training set: first 75%

Testing set: final 25%

This prevents future observations from being used to train a model that is evaluated on earlier periods.

5. Regression Model

The following OLS regression model is estimated:

Quarterly Revenue =
Intercept
+ (Time Trend × Time)
+ (Q4 Effect × Q4 Dummy)
+ (Q1 Effect × Q1 Dummy)
+ Error

The model is created using Python's statsmodels library.

Model Results

The estimated coefficients are:

Variable

Estimated Coefficient

Interpretation

Intercept

9,399.40

Estimated baseline revenue at the beginning of the trend

Time

139.15

Quarterly revenue increases by approximately 139.15 units per period

Q4 dummy

4,472.62

Fourth-quarter revenue is approximately 4,472.62 units higher than Q2 and Q3, holding time constant

Q1 dummy

-232.80

First-quarter revenue is approximately 232.80 units lower than Q2 and Q3, holding time constant

The training model explains approximately 89.5% of the variation in Target's quarterly revenue.

Model Performance

The model was evaluated using Mean Absolute Percentage Error (MAPE):

MAPE = 11.97%

This means the model's testing-period predictions differed from actual quarterly revenue by approximately 12.0% on average.

Key Findings

Target's quarterly revenue demonstrates a clear long-term upward trend.

Fiscal fourth-quarter revenue is substantially higher than revenue in the middle quarters.

The fourth-quarter effect is consistent with increased holiday-season sales.

First-quarter revenue is slightly lower than second- and third-quarter revenue after controlling for time.

The model captures the historical trend and seasonality well but underpredicts several later observations.

Recent revenue growth appears faster than the linear trend estimated from the earlier training data.

Visualizations

The notebook produces two main charts:

Target Revenue Over TimeDisplays the company's historical quarterly revenue and seasonal pattern.

Actual vs. Predicted RevenueCompares the model's predictions with actual revenue during the testing period.

Technologies Used

Python

Pandas

NumPy

Statsmodels

Matplotlib

Jupyter Notebook / Google Colab

Repository Structure

.
├── QauntFolio_Target_Corp_Revenue_Analysis.ipynb
├── qSales_2024.csv
└── README.md

How to Run the Project

1. Clone the repository

git clone <your-repository-url>
cd <your-repository-folder>

2. Install the required libraries

pip install pandas numpy statsmodels matplotlib jupyter

3. Add the dataset

Place qSales_2024.csv in the repository's main folder.

4. Open the notebook

jupyter notebook QauntFolio_Target_Corp_Revenue_Analysis.ipynb

Run each cell in order.

Limitations

This model only uses a linear time trend and two fiscal-quarter dummy variables. It does not directly account for factors such as:

Inflation

Store openings and closures

E-commerce growth

Economic conditions

Consumer spending

Pricing changes

Inventory availability

Profit margins

Structural changes following the COVID-19 pandemic

The model is therefore most useful as a simple trend-and-seasonality forecasting tool rather than a complete valuation model.

Potential Improvements

Future versions of the project could:

Include dummy variables for all relevant seasonal patterns

Compare linear and nonlinear time trends

Add macroeconomic and company-specific variables

Test ARIMA, exponential smoothing, or machine-learning models

Account for structural breaks in recent years

Forecast future quarters with prediction intervals

Compare Target's revenue pattern with other major retailers

Evaluate performance using RMSE and MAE in addition to MAPE

Author

Vikas Sandhu

This project was completed as part of the QuantFolio Solutions financial analytics portfolio.
