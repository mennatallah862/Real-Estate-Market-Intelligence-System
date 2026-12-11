# Real Estate Market Intelligence System

## Project Overview

The **Real Estate Market Intelligence System** is a data-driven project designed to analyze residential housing market patterns in California using Data Mining, Machine Learning, and Interactive Visualization.

The system explores geographical and economic factors associated with housing values, identifies residential market segments, and develops predictive models to support preliminary real estate market analysis and business decision-making.

## Business Problem

Real estate businesses need reliable insights to understand differences between residential areas and identify potential market opportunities.

This project addresses this need by analyzing housing data, discovering market patterns, predicting median housing values, and presenting the results through an interactive dashboard.

## Dataset

- **Dataset:** California Housing Dataset
- **Records:** 20,640
- **Original Features:** 8 independent features and 1 target variable.
- **Target Variable:** Median House Value.

The dataset contains geographical, demographic, and economic information about California residential areas.

**Note:** The observations represent geographical areas, not individual properties.

## Project Methodology – KDD Process

The project follows the main stages of the Knowledge Discovery in Databases (KDD) process:

1. **Data Selection:** Selecting the California Housing Dataset.
2. **Data Preprocessing:** Exploring data quality, handling missing values, and preparing the dataset.
3. **Data Transformation:** Feature engineering, encoding, scaling, and dimensionality reduction.
4. **Data Mining:** Applying regression, classification, and clustering algorithms.
5. **Pattern Evaluation:** Evaluating model performance and interpreting discovered patterns.
6. **Knowledge Presentation:** Presenting insights and results through visualizations and an interactive dashboard.

## Machine Learning Tasks

### 1. Regression

Several regression models were evaluated to predict median housing values.

The evaluated models included:
- Linear Regression
- Decision Tree Regressor
- Tuned Decision Tree
- Random Forest
- Tuned Random Forest
- XGBoost

**Best Model: XGBoost**

- R²: 0.8316
- MAE: 30,983.11
- RMSE: 46,976.95

### 2. Classification

The target variable was transformed into three market-value categories:

- Low Value
- Medium Value
- High Value

The evaluated models included Decision Tree, Tuned Decision Tree, KNN, and Naive Bayes.

**Best Model: Tuned Decision Tree**

- Accuracy: 75.51%
- Macro F1-score: 0.7567

### 3. Clustering

K-Means clustering was applied to identify residential market segments.

PCA was used for dimensionality reduction, retaining 97.53% of the explained variance using five components.

The final clustering analysis identified two main residential market segments with different geographical and economic characteristics.

## Interactive Dashboard

An interactive dashboard was developed using Gradio and Plotly to present the project's analytical results.

The dashboard includes:

- Market Overview
- Housing Value Distribution
- Geographical Analysis
- Regression Model Comparison
- Classification Performance
- Market Segmentation
- Business Recommendations

## Key Business Insights

- Geographical location and ocean proximity are associated with differences in median housing values.
- Median household income is an important predictive feature.
- The identified clusters reveal different residential market characteristics.
- XGBoost achieved the strongest regression performance.
- The Tuned Decision Tree achieved the strongest classification performance.

## Business Recommendations

The system can support real estate businesses by:

- Comparing residential areas using economic and geographical indicators.
- Identifying market segments for further investigation.
- Using predictive analytics to support preliminary housing market analysis.
- Exploring potential opportunities before conducting detailed investment assessments.
- Supporting data-driven decisions through interactive visualizations.

## Technologies & Tools

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- XGBoost
- PCA
- K-Means
- Gradio
- Plotly
- Google Colab
- GitHub

## Project Limitations

- The dataset represents geographical areas rather than individual properties.
- Predictions estimate median housing values, not actual property selling prices.
- The dataset may not reflect current market conditions.
- Rental income, maintenance costs, taxes, financing, and property-level details are not included.

Therefore, the system is intended for preliminary market analysis and decision support, not guaranteed investment recommendations or professional property valuation.

## Conclusion

This project demonstrates how Data Mining and Machine Learning can transform real estate data into useful market intelligence.

By combining predictive modeling, market segmentation, and interactive visualization, the system provides an analytical foundation for understanding residential market patterns and supporting more informed business decisions.

---

**Project Type:** Data Mining & Machine Learning  
**Domain:** Real Estate Analytics  
**Dataset:** California Housing Dataset
