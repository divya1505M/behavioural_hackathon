Early Detection of Academic Burnout and Dropout Risk

GitHub Top Language: Python
Project Type: Machine Learning and Statistical Modeling
Domain: Educational Data Analytics

Project Overview

This project focuses on the early detection of academic disengagement, burnout risk, and dropout probability using behavioral analytics and psychological modeling.

It combines machine learning techniques with statistical modeling to simulate realistic student behavioral data and identify early academic risk signals. The objective is to shift from reactive academic monitoring toward predictive, data-driven early warning systems.

Project Objectives

Grounded in behavioral psychology and educational analytics, this study examines:

How LMS activity, attendance trends, submission behavior, and sentiment influence academic disengagement

Whether academic disengagement increases burnout and dropout risk

Whether academic resilience moderates (buffers) the impact of disengagement on burnout

The broader goal is to design an interpretable and scalable early-risk detection framework that institutions can adapt for real-world academic monitoring.

Dataset and Workflow

Since real institutional data was unavailable, a dataset of 1,000 students was simulated to replicate realistic academic behavior patterns.

The project follows a structured machine learning pipeline including:

Feature construction

Handling missing values

Outlier treatment

Categorical balancing

Moderation modeling

Classification and regression modeling

Cross-validation

Behavioral visualization

Final performance results:

Burnout classification accuracy ≈ 80%

Dropout regression R² ≈ 0.60

Data Simulation

A synthetic dataset was constructed with behavioral and psychological features including:

LMS login frequency

Submission delay (in days)

Attendance decline percentage

Activity irregularity score

Sentiment score

Academic resilience score

A composite metric called the academic_disengagement_index was created using weighted normalization of behavioral variables.

Burnout and dropout probabilities were generated using sigmoid functions with controlled noise to maintain predictive complexity.

To simulate real-world data conditions, 10% missing values were injected before outcome computation.

Handling Missing Values

Three approaches were evaluated:

Dropping columns with excessive missing values
This approach was avoided unless missing data exceeded 40%, to prevent information loss.

Median imputation
Used for continuous variables to preserve distribution stability.

Realistic simulation logic
Missing values were injected before generating outcome variables to maintain causal integrity.

Feature Engineering

Academic Disengagement Index
Constructed as a weighted composite of:

Attendance decline (positive contribution)

Submission delay (positive contribution)

Activity irregularity (positive contribution)

LMS login frequency (negative contribution)

Sentiment score (negative contribution)

Interaction Term (Moderation Variable)
An interaction feature was created:

disengagement × resilience

This allowed testing whether resilience buffers the impact of disengagement on burnout.

Burnout Categorization
Burnout probability was segmented using quantile-based binning to ensure balanced classification classes.

Statistical Modeling
Objective 1: Behavioral Inputs → Disengagement

Multiple Linear Regression
R² = 0.703

All behavioral predictors were statistically significant, indicating strong explanatory power for disengagement.

Objective 2: Disengagement → Burnout and Dropout

Burnout
Disengagement showed a significant positive effect.

Dropout
Disengagement alone was not statistically significant when modeled independently.

Objective 3: Moderation Analysis

Hierarchical regression was conducted:

Model A: Disengagement

Model B: + Resilience

Model C: + Interaction term

R² improved from 0.08 to 0.491.
The interaction term was statistically significant.

Conclusion: Academic resilience significantly buffers burnout under high disengagement conditions.

Machine Learning Modeling
Burnout Classification

Models implemented:

Logistic Regression

Random Forest

XGBoost

Evaluation Metrics:

Accuracy ≈ 80%

F1 Score ≈ 0.80

Confusion Matrix

5-Fold Cross Validation

Dropout Regression

Models implemented:

Linear Regression

Gradient Boosting Regressor

Evaluation Metrics:

R² ≈ 0.60

RMSE

MAE

Visualizations

The project includes:

Correlation heatmap

Feature importance plot

ROC curve

Disengagement vs burnout scatter plot

Burnout distribution histogram

These visualizations support both predictive validation and behavioral interpretation.

Why Moderation Analysis Matters

Unlike purely predictive models, this project integrates psychological theory into machine learning.

Academic resilience reduces the negative impact of disengagement on burnout. Two students with identical disengagement levels may experience different burnout outcomes depending on their resilience capacity.

This elevates the project from standard classification modeling to theory-driven behavioral analytics.

Practical Applications

LMS-integrated early warning systems

Academic risk dashboards

Resilience-focused intervention planning

Institutional retention strategies

Technology Stack

Python

Pandas

NumPy

Scikit-learn

Statsmodels

XGBoost

Matplotlib

Seaborn

Future Scope

Integration with real institutional LMS datasets

Incorporation of GPA and examination performance

Time-series engagement modeling

Real-time dashboard deployment

Cross-university validation studies
