# Target Corporation Quarterly Revenue Analysis

## Overview

This project analyzes and predicts **Target Corporation's quarterly revenue** using historical financial data and an Ordinary Least Squares regression model.

The analysis focuses on two major patterns in Target's revenue:

* Long-term revenue growth over time
* Seasonal differences between fiscal quarters, especially the recurring fourth-quarter holiday peak

The model was trained using the first 75% of the observations and tested using the remaining 25% to evaluate how accurately it predicts more recent quarterly revenue.

## Project Objective

The purpose of this project is to answer the following questions:

1. Has Target's quarterly revenue generally increased over time?
2. How strongly does the fourth quarter affect revenue?
3. Does first-quarter revenue differ from the middle quarters?
4. How accurately can a trend-and-seasonality regression model predict future observations?

## Dataset

The notebook uses the `qSales_2024.csv` dataset and filters the records for Target Corporation using the ticker symbol `TGT`.

The Target dataset contains:

* 93 quarterly observations
* Data from January 2001 to January 2024
* Fiscal-quarter information
* Quarterly sales and revenue values
* Company and reporting metadata

The CSV file must be placed in the same folder as the notebook before running the analysis.

## Methodology

### 1. Data Preparation

The analysis performs the following steps:

* Imports the quarterly sales dataset
* Filters the dataset for Target Corporation
* Converts reporting dates into datetime format
* Sorts the observations chronologically
* Creates a sequential time variable

### 2. Exploratory Data Analysis

A line graph is created to visualize Target's quarterly revenue over time.

The visualization shows:

* Long-term revenue growth
* Recurring seasonal revenue changes
* Significant fourth-quarter revenue peaks
* Faster revenue growth during more recent years

### 3. Feature Engineering

Two dummy variables are created:

* `q4_dummy_variable`: equals 1 when the observation is from the fourth fiscal quarter and 0 otherwise
* `q1_dummy_variable`: equals 1 when the observation is from the first fiscal quarter and 0 otherwise

Fiscal quarters two and three are used as the reference category.

### 4. Training and Testing Split

Because the project uses time-series data, the observations are split chronologically instead of randomly.

* Training set: first 75% of observations
* Testing set: final 25% of observations

This approach prevents future observations from being used to train a model that is evaluated on earlier periods.

### 5. Regression Model

The project uses an Ordinary Least Squares regression model.

The estimated model is:

```text
Quarterly Revenue =
Intercept
+ Time Trend
+ Fourth-Quarter Effect
+ First-Quarter Effect
+ Error
```

The regression model is created using Python's `statsmodels` library.

## Model Results

The estimated regression coefficients are shown below:

| Variable          | Estimated Coefficient | Interpretation                                                                                                              |
| ----------------- | --------------------: | --------------------------------------------------------------------------------------------------------------------------- |
| Intercept         |              9,399.40 | Estimated baseline quarterly revenue at the beginning of the time trend                                                     |
| Time              |                139.15 | Quarterly revenue increases by approximately 139.15 units during each period                                                |
| Q4 Dummy Variable |              4,472.62 | Fourth-quarter revenue is approximately 4,472.62 units higher than second- and third-quarter revenue, holding time constant |
| Q1 Dummy Variable |               -232.80 | First-quarter revenue is approximately 232.80 units lower than second- and third-quarter revenue, holding time constant     |

The regression model explains approximately **89.5% of the variation** in Target's quarterly revenue within the training dataset.

## Model Performance

The model was evaluated using Mean Absolute Percentage Error.

```text
MAPE = 11.97%
```

This means the model's predicted quarterly revenue differed from the actual quarterly revenue by approximately **12% on average** during the testing period.

## Key Findings

* Target's quarterly revenue demonstrates a clear long-term upward trend.
* Target's fourth-quarter revenue is substantially higher than revenue during the other fiscal quarters.
* The fourth-quarter increase is likely connected to increased consumer spending during the holiday season.
* First-quarter revenue is slightly lower than second- and third-quarter revenue after controlling for the time trend.
* The regression model captures Target's historical trend and seasonal patterns reasonably well.
* The model underpredicts several observations during the later testing period.
* Target's recent revenue growth appears to be faster than the linear trend estimated using the earlier training data.

## Visualizations

The notebook produces two main visualizations.

### Target Revenue Over Time

This graph displays Target's historical quarterly revenue and shows the company's long-term growth and seasonal revenue patterns.

### Actual Revenue vs. Predicted Revenue

This graph compares the model's predicted revenue with Target's actual revenue during the testing period.

The graph helps identify periods where the model underpredicts or overpredicts quarterly revenue.

## Technologies Used

* Python
* Pandas
* NumPy
* Statsmodels
* Matplotlib
* Jupyter Notebook
* Google Colab

## Repository Structure

```text
Target-Corporation-Revenue-Analysis/
│
├── QauntFolio_Target_Corp_Revenue_Analysis.ipynb
├── qSales_2024.csv
└── README.md
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install the Required Libraries

```bash
pip install pandas numpy statsmodels matplotlib jupyter
```

### 3. Add the Dataset

Place the `qSales_2024.csv` file inside the main project folder.

### 4. Open the Notebook

```bash
jupyter notebook QauntFolio_Target_Corp_Revenue_Analysis.ipynb
```

Run each notebook cell in order.

## Limitations

This model only includes a linear time trend and two fiscal-quarter dummy variables.

It does not directly account for factors such as:

* Inflation
* Economic conditions
* Consumer spending
* Store openings and closures
* E-commerce growth
* Pricing changes
* Inventory availability
* Profit margins
* Company strategy
* Structural changes following the COVID-19 pandemic

The model should therefore be viewed as a basic trend-and-seasonality forecasting model rather than a complete corporate valuation or financial forecasting model.

## Potential Improvements

Future versions of this project could:

* Compare linear and nonlinear time trends
* Add additional economic and company-specific variables
* Include inflation-adjusted revenue
* Test ARIMA and exponential-smoothing models
* Test machine-learning forecasting models
* Account for structural changes in recent years
* Generate future revenue forecasts
* Add confidence and prediction intervals
* Compare Target's revenue with other major retailers
* Evaluate model performance using RMSE and MAE
* Include interactive visualizations

## Author

**Vikas Sandhu**

This project was completed as part of the **QuantFolio Solutions financial analytics portfolio**.
