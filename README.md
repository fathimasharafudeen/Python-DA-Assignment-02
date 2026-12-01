# Python DA Assignment 2: Data Visualization

## Overview
This assignment is about cleaning a real-world dataset and visualizing it using **Matplotlib**, **Pandas plotting** and **Seaborn**. The analysis is done on the built-in Seaborn **`taxis`** dataset, which contains New York City taxi trip records (pickup time, distance, fare, tip, payment method, pickup borough and zone, and more).

## Requirements
- Python 3.8 or higher
- pandas
- matplotlib
- seaborn
- Jupyter Notebook / JupyterLab / Google Colab

Install the libraries with:

```bash
pip install pandas matplotlib seaborn
```

> Note: `sns.load_dataset("taxis")` downloads the data from the internet, so an active internet connection is needed the first time.

## How to Run
1. Download or clone this repository.
2. Open the notebook file (`.ipynb`) in Jupyter Notebook or Google Colab.
3. Run all cells from top to bottom (`Kernel > Restart & Run All`).

## Contents

### 1. Loading the Dataset
The `taxis` dataset is loaded using `sns.load_dataset("taxis")`.

### 2. Handling Missing Values
| Step | Approach |
|------|----------|
| Check | `df.isnull().sum()` to find columns with missing data |
| Impute | Mode used for categorical columns (`payment`, `dropoff_zone`, `dropoff_borough`) |
| Remove | Rows with missing `pickup_borough` / `pickup_zone` are dropped, as these columns are critical for grouping and colouring |
| Verify | Re-check that no missing values remain |

### 3. Visualizations using Matplotlib / Pandas Plot
| Chart | Description |
|-------|-------------|
| Line chart | Fare over time (pickup converted to datetime) |
| Bar chart | Total fare for each pickup borough |
| Pie chart | Share of trips by payment method |
| Histogram | Distribution of trip distance (30 bins) |
| Box plot | Tip amount for each pickup borough |

### 4. Visualizations using Seaborn
| Chart | Description |
|-------|-------------|
| Count plot | Number of trips in each pickup borough |
| Scatter plot | Distance vs fare, coloured by pickup borough |
| Heatmap | Correlation between distance, fare, tip, tolls and total |
| Pair plot | Pairwise relationships of distance, fare, tip and total, coloured by pickup zone (top 5 zones, for readability) |
| Violin plot | Fare distribution for each payment method |

## Key Concepts Used
- Missing value detection with `isnull()` and handling with `fillna()` and `dropna()`
- Converting columns with `pd.to_datetime()`
- Grouping and aggregation with `groupby()`
- Plotting with `plt.plot()`, `plt.pie()`, `plt.hist()`, `df.boxplot()` and `df.plot(kind='bar')`
- Seaborn plots: `countplot`, `scatterplot`, `heatmap`, `pairplot`, `violinplot`
- Correlation matrix with `.corr()`

## Key Observations
- Distance and fare show a strong positive correlation: longer trips cost more.
- Most trips are concentrated in a few pickup boroughs.
- Credit card is the most common payment method.
- Fare and total are very highly correlated, since total is mostly made up of fare.

> Update these points to match what you see in your own plots.

## Project Structure
```
.
├── README.md
├── Python_DA_Assignment_2.ipynb
└── Python_DA_Assignment_2_-_Data_Visualization.pdf
```

## Author
Your Name
