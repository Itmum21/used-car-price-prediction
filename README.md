# Used Car Price Prediction

## Project Overview
A data analytics and machine learning project investigating the relationship between vehicle mileage, model, and used car prices.

## Objectives
- Identify factors influencing used car prices.
- Analyze pricing patterns through data visualization.
- Develop and compare machine learning models.
- Evaluate predictive performance against a baseline.

## Dataset
- 75 used vehicles
- Ford Focus, Honda Civic, and Toyota Camry
- Independent variables: Mileage and vehicle model
- Dependent variable: Price (USD)

## Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Methodology
- Data preprocessing
- Exploratory data analysis
- Categorical variable encoding
- 80/20 training and testing split
- Linear Regression
- Random Forest Regression
- Baseline model comparison

## Model Performance

| Model | R² | MAE |
|---|---:|---:|
| Baseline | -0.1847 | $6,061.64 |
| Linear Regression | -0.2729 | $6,133.88 |
| Random Forest | -0.5781 | $6,730.62 |

## Key Findings
Linear Regression outperformed Random Forest, but neither model exceeded the baseline. The results highlight the limitations of predicting vehicle prices using only mileage and vehicle model.

## Future Improvements
- Expand the dataset.
- Include vehicle age, condition, and trim.
- Implement cross-validation.
- Explore additional predictive features.

## How to Run
Open the Jupyter notebook in this repository and select Open in Colab. Run all cells to reproduce the analysis and visualizations.

## Author
Mohammed Itmum Emtiaz

Finance, Artificial Intelligence & Business Analytics

University of South Florida
