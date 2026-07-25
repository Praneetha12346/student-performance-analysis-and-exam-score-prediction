# Student Performance Analysis and Exam Score Prediction

## Project Overview

This project investigates how different study habits and lifestyle factors are related to students' exam performance. The analysis includes data cleaning, exploratory data analysis (EDA), visualization, and a Linear Regression model to predict exam scores based on student-related features.

## Dataset

The dataset contains information for **1,000 students**, including:

- Age
- Gender
- Study hours per day
- Social media usage
- Netflix usage
- Part-time job status
- Attendance percentage
- Sleep hours
- Diet quality
- Exercise frequency
- Parental education level
- Internet quality
- Mental health rating
- Extracurricular participation
- Exam score

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

The project was completed through the following steps:

1. Loaded and explored the dataset.
2. Checked for missing values and cleaned the data.
3. Filled missing values in the parental education level column.
4. Encoded categorical variables using Label Encoding.
5. Performed Exploratory Data Analysis (EDA).
6. Created multiple visualizations to examine relationships between variables.
7. Selected the input features and target variable.
8. Split the dataset into training and testing sets.
9. Trained a Linear Regression model.
10. Evaluated the model using MAE, MSE, and R² Score.
11. Analyzed feature importance using model coefficients.

## Exploratory Data Analysis

The following visualizations were created during the analysis:

- Correlation Heatmap
- Study Hours vs Exam Score
- Sleep Hours vs Exam Score
- Social Media Usage vs Exam Score
- Mental Health Rating Distribution
- Diet Quality vs Exam Score
- Gender vs Exam Score
- Part-Time Job vs Exam Score
- Attendance Percentage vs Exam Score
- Actual vs Predicted Exam Scores

## Key Findings

Some observations from the analysis include:

- Study hours per day showed the strongest positive relationship with exam scores.
- Mental health rating had a moderate positive relationship with exam performance.
- Exercise frequency and sleep hours showed positive relationships with exam scores.
- Social media usage and Netflix viewing showed negative relationships with exam scores.
- The Linear Regression model achieved strong predictive performance on the testing data.

## Machine Learning Model

A **Linear Regression** model was trained to predict students' exam scores.

### Model Performance

- **Mean Absolute Error (MAE):** 4.17
- **Mean Squared Error (MSE):** 26.41
- **R² Score:** 0.897

The model achieved an **R² score of 0.897**, indicating that it explained approximately **89.7% of the variation** in exam scores for this dataset.

## Repository Structure

- Student_Wellbeing_Academic_Performance_Analysis.ipynb
- student_habits_performance.csv
- feature_importance.csv
- Visualization images (.png)
- README.md

## About This Project

I created this project to practice the complete data analysis workflow using Python. It involved cleaning real-world data, performing exploratory data analysis, creating visualizations, building a machine learning model, and interpreting the results. The project also strengthened my practical skills in data analysis, statistical interpretation, and predictive modeling.

## Conclusion

This project analyzes how study habits and lifestyle factors influence students' academic performance. Through data cleaning, exploratory data analysis, visualization, and machine learning, the project identifies key factors associated with exam scores and demonstrates the complete data analysis workflow using Python.
