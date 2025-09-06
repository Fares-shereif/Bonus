# Titanic Data Science Assignment
Fares shereif
22011586

## Overview
This updated project performs a complete data science workflow on the Titanic dataset, including data cleaning, enhanced exploratory data analysis (EDA) with additional visualizations, data transformation, supervised learning with three classifiers (Logistic Regression, Decision Tree, Random Forest), model comparison, reflection, and prediction on new data. The analysis is implemented in a Jupyter Notebook (`data_science_assignment.ipynb`).

## Dataset
The Titanic dataset is sourced from Kaggle and is available at:
- [Titanic Dataset](https://www.kaggle.com/datasets/yasserh/titanic-dataset)

Alternatively, a direct link to a CSV version of the dataset for convenience:
- [Titanic CSV](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

## Requirements
To run the notebook, install the following Python packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Instructions to Run
1. Ensure you have Jupyter Notebook installed. If not, install it using:
   ```bash
   pip install jupyter
   ```
2. Clone or download this repository to your local machine.
3. Open a terminal and navigate to the project directory.
4. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open `data_science_assignment.ipynb` in the Jupyter interface.
6. Run all cells in the notebook to execute the analysis.

## Notebook Structure
- **Data Cleaning**: Handles missing values, encodes categorical variables, and removes irrelevant columns.
- **EDA**: Includes summary statistics, correlation heatmap, and four visualizations (age distribution, fare vs. age, survival rate by sex, survival by class) with professional colors.
- **Data Transformation**: Scales numerical features and splits data into training/test sets.
- **Supervised Learning**: Trains and evaluates three classifiers, plots confusion matrices and feature importances/coefficients.
- **Model Comparison**: Displays a table of model accuracies.
- **Reflection**: Discusses key findings, model performance, and potential improvements.
- **Prediction on New Data**: Preprocesses and predicts survival for a sample new passenger using all models.
