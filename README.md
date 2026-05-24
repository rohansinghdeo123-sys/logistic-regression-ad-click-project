# Logistic Regression Project: Advertisement Click Prediction

This is a course-based practice project completed as part of my Python for Data Science and Machine Learning learning journey.

The goal of this project is to build a logistic regression model that predicts whether a user will click on an online advertisement based on user behavior and demographic features.

## Project Overview

The dataset contains advertising and user behavior information such as:

- Daily time spent on site
- Age
- Area income
- Daily internet usage
- Gender indicator
- Timestamp
- Advertisement click outcome

The notebook follows a standard classification workflow:

- Importing and inspecting the dataset
- Exploratory data analysis with Seaborn and Matplotlib
- Visualizing feature relationships by ad-click outcome
- Dropping non-numeric text columns
- Engineering timestamp-based features
- Splitting the data into training and testing sets
- Training a logistic regression model
- Evaluating predictions with precision, recall, F1-score, and accuracy

## Model Evaluation

The model achieved the following results on the test set:

| Metric | Class 0 | Class 1 |
| --- | ---: | ---: |
| Precision | 0.97 | 0.99 |
| Recall | 0.99 | 0.97 |
| F1-score | 0.98 | 0.98 |

Overall accuracy: 0.98

## Key Learnings

This project helped me practice the complete workflow for a binary classification problem, including exploratory analysis, feature preparation, model training, and classification metric interpretation.

I also used a Scikit-Learn pipeline with `StandardScaler` and `LogisticRegression(max_iter=1000)` to keep the model training cleaner and avoid convergence warnings.

## Files

- `02-Logistic Regression Project - LinkedIn Ready.ipynb`: completed and polished Jupyter notebook
- `advertising.csv`: dataset used in the notebook
- `requirements.txt`: Python libraries used in the project

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

## Note

This is a learning project based on a course exercise. I am sharing it to document my progress and demonstrate my understanding of logistic regression, classification metrics, and model evaluation.
