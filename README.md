# Titanic Survival Prediction Project

This repository contains an end-to-end data science project focused on predicting passenger survival on the Titanic using machine learning.

## Project Overview
The goal of this project is to correctly predict whether a passenger survived the Titanic shipwreck based on various features such as age, sex, passenger class, and ticket fare.

**Best Result:** 79.425% Accuracy (Top 12% on Kaggle)

## Workflow Steps Covered
1. **Data Understanding**: Analyzing the shape and structure of the data using histograms and box plots.
2. **Data Cleaning**: Handling missing values and preparing data for modeling.
3. **Data Exploration (EDA)**: Investigating interesting themes such as survival rates by class, gender, and age.
4. **Feature Engineering**: Creating new meaningful variables to improve model performance.
5. **Data Preprocessing**: Scaling and encoding variables before feeding them to the model.
6. **Basic Model Building**: Establishing baselines using foundational algorithms.
7. **Model Tuning**: Hyperparameter optimization to squeeze out better performance.
8. **Ensemble Model Building**: Combining multiple models for robust predictions.

## Repository Contents
- `titanic.ipynb`: The main Jupyter Notebook containing all the analysis, data visualizations, and machine learning code.
- `train.csv`: The training dataset containing historical Titanic passenger data along with the survival labels.
- `test.csv`: The test dataset used to generate predictions.
- `gender_submission.csv`: A sample submission file showing the correct format.
- `requirements.txt`: Python packages needed to run this project.

## How to Run
1. Clone this repository to your local machine.
2. Install the required dependencies using:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `titanic.ipynb` using Jupyter Notebook or Jupyter Lab:
   ```bash
   jupyter notebook titanic.ipynb
   ```
4. Run the cells to step through the data exploration, training, and prediction phases.

## Technologies Used
- Python
- Pandas, NumPy
- Seaborn, Matplotlib
- Scikit-Learn
