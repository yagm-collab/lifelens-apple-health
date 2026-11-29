# LifeLens

*Decoding Personal Behavior Through Apple Health Data*

**Course Name:** DSA 210

## Project Overview

LifeLens is a personal data science project that investigates the relationships between daily physical activity, walking biomechanics, and behavioral patterns using my own Apple Health data.

The dataset consists of approximately 339,219 records across 14 different health and mobility categories.

Rather than focusing only on conventional activity metrics such as daily step count and calorie expenditure, this project explores how physical activity is associated with walking asymmetry, walking speed, step length, and other biomechanical measurements.

The project combines statistical analysis, data visualization, time series analysis, and machine learning to discover, explain, and predict personal behavioral patterns.

## Motivation

Our smartphones continuously collect large amounts of personal health data. However, these measurements are often presented as isolated statistics rather than meaningful relationships.

I wanted to investigate whether my own historical health data could reveal behavioral patterns that I might not otherwise notice in my daily life.

In particular, I am interested in understanding whether accumulated physical activity is associated with changes in my walking mechanics and whether historical behavioral patterns can be used to predict future activity.

## Main Research Question

How can personal Apple Health data be used to discover, explain, and predict patterns in physical activity, walking biomechanics, and daily behavior?

## Research Questions

1. Do physical activity levels differ between weekdays and weekends?

2. Is headphone audio exposure associated with walking speed?

3. Does step length increase with walking speed?

4. Is cumulative daily step count associated with increased walking asymmetry?

5. Does walking asymmetry vary with walking speed?

6. Is stair-climbing activity associated with walking asymmetry?

7. Does walking asymmetry differ across periods of the day?

8. Can distinct daily behavioral profiles be discovered using unsupervised learning?

9. Can historical activity data predict next-day step count?

10. Have my physical activity patterns undergone structural changes over time?

11. Can walking asymmetry be predicted using activity and biomechanical measurements?

## Hypotheses

1. **H₀:** Mean daily step count does not differ between weekdays and weekends.

    **H₁:** Mean daily step count differs between weekdays and weekends.

2. **H₀:** There is no association between headphone audio exposure and walking speed.

    **H₁:** There is an association between headphone audio exposure and walking speed.

3. **H₀:** There is no positive association between walking speed and step length.

    **H₁:** Walking speed is positively associated with step length.

4. **H₀:** There is no positive association between cumulative daily step count and walking asymmetry.

    **H₁:** A higher cumulative daily step count is associated with increased walking asymmetry.

5. **H₀:** There is no association between walking speed and walking asymmetry.

    **H₁:** Walking asymmetry varies with walking speed.

6. **H₀:** There is no positive association between stair-climbing activity and walking asymmetry.

    **H₁:** Greater stair-climbing activity is associated with increased walking asymmetry.

7. **H₀:** Walking asymmetry does not differ between morning, afternoon, and evening.

    **H₁:** Walking asymmetry differs across at least two periods of the day.

8. **Exploratory Research Question:** Can distinct and stable daily behavioral profiles be identified using unsupervised machine learning?

9. **H₀:** Machine learning models do not outperform baseline models in predicting next-day step count.

    **H₁:** Machine learning models outperform baseline models in predicting next-day step count.

10. **H₀:** There are no structural changes in physical activity patterns over time.

    **H₁:** There is at least one structural change in physical activity patterns over time.

11. **H₀:** Physical activity and biomechanical features do not improve walking asymmetry predictions compared with a baseline model.

    **H₁:** Physical activity and biomechanical features improve walking asymmetry predictions compared with a baseline model.

## Dataset

The dataset used in this project was obtained directly from my personal Apple Health export. It contains historical measurements of physical activity, walking biomechanics, energy expenditure, and headphone audio exposure collected through my personal phone. The dataset covers the period from November 2018 to November 2026, with sparse recording coverage in 2021–2022 and partial coverage in 2023. The full historical dataset is retained. The primary analysis uses records from January 2024 onward through the last available record in November 2026. Historical summaries use the full period, and sensitivity analyses compare results with the 2023–2026 and full historical periods. This choice is based on recording coverage rather than hypothesis outcomes.

### Dataset Overview

- **Data Source:** Apple Health

- **Data Ownership:** Personal data

- **Total Records:** 339,219

- **Total Available Data Categories:** 14

- **Selected Data Categories for Analysis:** 9

- **Original File Format:** XML

- **Processed File Format:** CSV

### Available Data Categories

| **Feature** | **Number of Records** |
| --- | --- |
| Basal Energy Burned | 60,327 |
| Headphone Audio Exposure | 45,264 |
| Step Count | 43,250 |
| Walking and Running Distance | 41,875 |
| Walking Speed | 33,935 |
| Walking Step Length | 33,932 |
| Active Energy Burned | 31,181 |
| Walking Double Support Percentage | 28,321 |
| Walking Asymmetry | 16,565 |
| Floors Climbed | 4,153 |
| Headphone Audio Notifications | 338 |
| Walking Steadiness | 76 |
| Height | 1 |
| Body Mass | 1 |

### Feature Selection

Although the original dataset contains 14 different data categories, 9 primary categories have been selected for analysis based on their relevance to the research questions and hypotheses.

The remaining five categories (Basal Energy Burned, Headphone Audio Notifications, Walking Steadiness, Height, and Body Mass) are excluded from the primary analysis due to limited relevance or insufficient observations.

This selection allows the project to focus on the relationships between physical activity, walking biomechanics, and daily behavioral patterns.

## Methodology

The project follows a structured data science workflow consisting of data preprocessing, exploratory data analysis, statistical hypothesis testing, machine learning, and interactive visualization.

### 1. Data Preprocessing

- Data extraction from Apple Health XML files

- Conversion of raw data into CSV format

- Missing value and duplicate record detection

- Timestamp and measurement unit standardization

- Temporal alignment of different data categories

- Daily and hourly data aggregation

- Feature engineering and outlier analysis

### 2. Exploratory Data Analysis (EDA)

- Daily, weekly, and monthly physical activity patterns

- Statistical distributions of walking biomechanics

- Correlation analysis between selected variables

- Activity heatmaps and time series visualizations

- Detection of unusual behavioral patterns

- Long-term changes in physical activity

### 3. Statistical Hypothesis Testing

Each research question will be investigated using appropriate statistical or computational methods.

| Research Question | Planned Analysis Method |
| --- | --- |
| 1. Weekday vs. Weekend Activity | Statistical Comparison of Daily Step Counts |
| 2. Audio Exposure and Walking Speed | Spearman Correlation and Regression |
| 3. Walking Speed and Step Length | Correlation and Linear Regression |
| 4. Cumulative Step Count and Walking Asymmetry | Multiple Regression |
| 5. Walking Speed and Asymmetry | Linear and Nonlinear Regression |
| 6. Stair Climbing and Asymmetry | Multiple Regression |
| 7. Time of Day and Asymmetry | Repeated Measures Analysis |
| 8. Hidden Behavioral Profiles (Exploratory) | K-Means Clustering, PCA, and Cluster Stability Analysis |
| 9. Next-Day Step Count Prediction | Supervised Machine Learning and Baseline Comparison |
| 10. Long-Term Behavioral Changes | Time Series Analysis and Change Point Detection |
| 11. Walking Asymmetry Prediction | Supervised Machine Learning and Baseline Comparison |

Statistical significance will be evaluated using a significance level of 0.05, with appropriate multiple testing corrections, confidence intervals, and effect sizes.

Temporal dependencies and repeated observations will be considered throughout the analysis.

### 4. Machine Learning

Both supervised and unsupervised machine learning techniques will be explored.

| **Model** | **Purpose** |
| --- | --- |
| Baseline Models | Reference prediction performance |
| Linear Regression | Activity and asymmetry prediction |
| Random Forest | Nonlinear prediction |
| XGBoost | Advanced predictive modeling |
| K-Means Clustering | Behavioral profile discovery |
| PCA | Dimensionality reduction |
| Isolation Forest | Anomaly detection |

Predictive models will be evaluated using chronological data splits to prevent data leakage.

### 5. Model Evaluation

- Mean Absolute Error (MAE)

- Root Mean Squared Error (RMSE)

- R² Score

- Silhouette Score

- Cluster Stability

- Feature Importance

### 6. Interactive Visualization

An interactive dashboard will be developed to present physical activity trends, walking biomechanics, statistical findings, behavioral profiles, and machine learning predictions.

## Technologies & Tools

| **Technology** | **Purpose** |
| --- | --- |
| Python | Core programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| SciPy | Statistical hypothesis testing |
| Statsmodels | Statistical modeling and regression |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive visualization |
| Scikit-learn | Machine learning |
| XGBoost | Predictive modeling |
| Jupyter Notebook | Data analysis and experimentation |
| Git & GitHub | Version control and documentation |
| GitHub Pages | Interactive project presentation |

## Expected Outcomes

The project aims to:

- Discover meaningful patterns in daily physical activity.

- Investigate relationships between accumulated physical activity and walking biomechanics.

- Examine the association between headphone audio exposure and walking behavior.

- Identify factors associated with walking asymmetry.

- Discover distinct daily behavioral profiles through unsupervised learning.

- Evaluate the predictability of future physical activity and walking asymmetry.

- Identify long-term behavioral changes and unusual activity patterns.

- Present research findings through an interactive and accessible dashboard.

The project ultimately aims to transform raw personal health data into meaningful behavioral insights through statistical analysis and machine learning.

## Limitations

- The dataset represents a single individual, limiting the generalizability of the findings.

- Apple Health measurements may contain inaccuracies, missing values, or inconsistent recording frequencies.

- Different data categories may not have complete temporal overlap.

- Physical activity measurements may depend on device usage.

- External factors such as weather, academic workload, and environmental conditions are not directly measured.

- Physical fatigue is not directly recorded in the dataset.

- Statistical associations do not necessarily imply causation.

- Machine learning performance depends on the quality and temporal coverage of the available data.

- Sparse recording coverage in 2021–2022 and partial coverage in 2023 may affect long-term trend analysis and time series modeling. Missing days are not treated as zero activity.

## Project Timeline

| Period | Planned Tasks |
| --- | --- |
| November 24–30 | Project planning, repository setup, and initial documentation |
| December 1–6 | Data cleaning, validation, and preprocessing |
| December 7–13 | Exploratory data analysis and visualization |
| December 14–20 | Statistical hypothesis testing |
| December 21–27 | Machine learning and model evaluation |
| December 28 – January 3 | Interactive dashboard development |
| January 4–9 | Final analysis, documentation, and quality control |
| January 10 | Final project submission |

## Author

**Yağmur Sarı - 35648**

Sabancı University
