# House Price Prediction using Multiple Linear Regression

## Project Overview

This project focuses on predicting median house values using Machine Learning, specifically Multiple Linear Regression.

The model uses the California Housing dataset and considers several factors, including geographical location, median income, housing age, total rooms, total bedrooms, population, households, and ocean proximity.

The main objective is to understand and implement the complete Machine Learning workflow, from data collection and exploratory data analysis to preprocessing, model training, and evaluation.

## Problem Statement

House prices are influenced by multiple factors. Understanding the relationship between these factors and house values can help build predictive models.

This project develops a regression model to estimate median house values based on available housing and geographical features.

## Dataset

- **Dataset:** California Housing Dataset
- **Total Records:** 20,640
- **Input Features:** 9
- **Target Variable:** `median_house_value`
- **Problem Type:** Supervised Learning – Regression

### Features

| Feature | Description |
|---|---|
| longitude | Geographic longitude |
| latitude | Geographic latitude |
| housing_median_age | Median age of houses |
| total_rooms | Total number of rooms |
| total_bedrooms | Total number of bedrooms |
| population | Population of the area |
| households | Number of households |
| median_income | Median income of the area |
| ocean_proximity | Proximity to the ocean |
| median_house_value | Target variable |

**Dataset Source:** [California Housing Dataset](https://github.com/akmand/datasets)

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Collection
- Loaded the California Housing dataset.
- Examined the dataset structure and dimensions.

### 2. Data Understanding
- Analyzed data types and statistical summaries.
- Identified missing values and categorical features.
- Checked for duplicate records.

### 3. Exploratory Data Analysis (EDA)
- Univariate and bivariate analysis.
- Distribution plots and boxplots.
- Correlation heatmap.
- Analysis of median income versus house values.
- Analysis of categorical features.

### 4. Data Preprocessing
- Handled missing values using median imputation.
- Applied One-Hot Encoding to categorical features.
- Applied StandardScaler for feature scaling.
- Split the dataset into training and testing sets.

### 5. Model Development
Implemented Multiple Linear Regression in two ways:

- **NumPy:** Implemented regression using the least-squares method.
- **Scikit-learn:** Trained the model using `LinearRegression()`.

### 6. Model Evaluation
Evaluated model performance using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 7. Residual Analysis
- Actual versus predicted values.
- Residuals versus predicted values.
- Residual distribution.
- Investigation of large prediction errors and target-value capping.

### 8. Machine Learning Pipeline
A preprocessing and model-training pipeline using `Pipeline` and `ColumnTransformer` is being developed.

## Model Performance

The following results were obtained using the NumPy and Scikit-learn implementations.

| Evaluation Metric | Training | Testing |
|---|---:|---:|
| MAE | 49,594.84 | 50,670.49 |
| MSE | 4,683,203,783.50 | 4,908,290,571.35 |
| RMSE | 68,433.94 | 70,059.19 |
| R² Score | 0.6497 | 0.6254 |

The model achieved an R² score of approximately 0.6254 on the test dataset.

The NumPy and Scikit-learn implementations produced nearly identical results.

## Key Learnings

- Understanding Multiple Linear Regression mathematically.
- Implementing regression from scratch using NumPy.
- Handling missing values and categorical variables.
- Understanding feature scaling.
- Evaluating regression models using different metrics.
- Interpreting regression coefficients.
- Understanding residuals and regression assumptions.
- Building reusable Machine Learning workflows.

## Project Structure

```text
House-Price-Prediction/
│
├── dataset/
├── notebooks/
├── models/
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd House-Price-Prediction
```

3. Create a virtual environment:

```bash
python3 -m venv .venv
```

4. Activate the environment:

```bash
source .venv/bin/activate
```

5. Install dependencies:

```bash
pip install -r requirements.txt
```

6. Open Jupyter Notebook:

```bash
jupyter notebook
```

7. Run the notebooks in sequential order.

## Future Improvements

- Build a complete Scikit-learn preprocessing pipeline.
- Experiment with Ridge and Lasso Regression.
- Compare Linear Regression with Decision Tree and Random Forest Regressors.
- Perform hyperparameter tuning.
- Improve prediction performance through feature engineering.
- Save the trained model and build a house-price prediction application.

## Author

Machine Learning project developed as part of hands-on learning and practical implementation of regression algorithms.
