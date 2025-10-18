# Road Accident Risk Prediction

A machine learning project for predicting accident risk on different types of roads using various environmental and road characteristics.

## Competition

This project was developed for the **Kaggle Playground Series - Season 5, Episode 10** competition.

**Competition Link:** https://www.kaggle.com/competitions/playground-series-s5e10/overview

**Dataset Link:** https://www.kaggle.com/competitions/playground-series-s5e10/data

## Project Overview

The goal is to predict the likelihood of accidents on roads based on features such as:
- **Road characteristics**: road type, number of lanes, curvature, speed limit
- **Environmental conditions**: weather, lighting, time of day
- **Infrastructure**: road signs presence, public/private road
- **Context**: holiday status, school season
- **Historical data**: number of previously reported accidents

## Methodology

### 1. Data Analysis
- Exploratory data analysis (EDA) to understand feature distributions
- Correlation analysis between features and target variable
- Visualization of categorical and numerical features

### 2. Feature Engineering
- Interaction features (e.g., speed × curvature)
- Binary risk indicators (night driving, bad weather)
- Lane density normalization
- Combined risk factor calculation

### 3. Model Development
Multiple regression models were trained and compared:
- Linear Regression & Ridge Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- **XGBoost** (best performer)
- LightGBM

### 4. Model Optimization
- Hyperparameter tuning using RandomizedSearchCV
- Cross-validation for robust evaluation
- Feature importance analysis

## Technologies Used

- **Python 3**
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn, XGBoost, LightGBM
- **Preprocessing**: StandardScaler, OneHotEncoder

## Project Structure

```
predicting-road-accident-risk/
├── data/
│   ├── train.csv              # Training dataset
│   ├── test.csv               # Test dataset
│   └── sample_submission.csv  # Submission format
├── train1.ipynb               # Main analysis notebook
└── README.md                  # Project documentation
```

## Key Features

- Comprehensive EDA with visualizations
- Advanced feature engineering techniques
- Multiple model comparison
- Hyperparameter optimization
- Feature importance analysis
- Submission file generation

## Results

The final model uses an optimized XGBoost regressor with engineered features to predict accident risk scores between 0 and 1, where higher values indicate greater risk.

## Usage

1. Load the data from the `data/` folder
2. Run the `train1.ipynb` notebook sequentially
3. The notebook will generate a `submission.csv` file ready for Kaggle submission

## Future Improvements

- Advanced ensemble methods
- Deep learning approaches
- More sophisticated feature interactions
- Additional external data sources

---

*Competition: Kaggle Playground Series S5E10*
