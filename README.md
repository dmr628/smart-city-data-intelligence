# Smart City Data Intelligence & Analytics Platform

## Project Overview

This project focuses on analyzing urban air quality data using Python and data analytics techniques.

The main objective is to explore air pollution patterns, identify relationships between different pollutants, and generate insights that can support environmental monitoring and smart city planning.

## Project Objectives

- Analyze air pollution trends over time.
- Investigate relationships between different air pollutants.
- Identify monthly changes in air quality.
- Explore environmental data to support data-driven urban decision-making.

## Dataset

The project uses the Air Quality UCI Dataset.

- Original observations: 9,471 rows
- Features after preprocessing: 14 columns
- Time period: March 2004 – April 2005
- Data frequency: Hourly measurements

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Preprocessing

- Removed unnecessary columns.
- Converted invalid sensor readings (-200) into missing values.
- Removed completely empty rows.
- Converted date and time columns into datetime format.
- Removed the NMHC(GT) column due to its high missing-value percentage.
- Aggregated hourly measurements into daily averages.
- Applied time-based interpolation to remaining missing values.

## Exploratory Data Analysis (EDA)

The analysis includes:

- Daily carbon monoxide (CO) trends.
- Monthly average CO concentration.
- Correlation analysis between air quality variables.
- Daily trends of CO, NO2, and NOx pollutants.

## Key Findings

- CO concentrations showed noticeable fluctuations throughout the observation period.
- Monthly CO averages were relatively high during October and November 2004.
- NO2 and NOx levels increased noticeably after August 2004.
- Strong positive correlations were observed between several air quality variables.

## Visualizations

The project includes visual analyses such as:

- Daily CO concentration trends.
- Monthly average CO concentration.
- Air quality correlation heatmap.
- Daily pollutant trends for CO, NO2, and NOx.

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.

Install dependencies using:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Project Structure

```text
smart-city-data-intelligence/
│
├── AirQualityUCI.csv
├── smart_city_analysis.ipynb
└── README.md
```

## Future Improvements

- Develop an interactive air quality dashboard.
- Explore machine learning models for air quality prediction.
- Investigate seasonal and hourly pollution patterns.
- Integrate real-time environmental data.
## Visualizations

### Average Monthly CO Concentration

![Monthly CO Concentration](images/monthly_co_concentration.png)