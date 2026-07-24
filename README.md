\# Student Performance Analysis and Exam Score Prediction



\## Project Overview



This project investigates how different study habits and lifestyle factors are related to students' exam performance. I used Exploratory Data Analysis (EDA) to identify patterns in the dataset and then trained a Linear Regression model to predict exam scores based on student-related features.



\## Dataset



The dataset contains information for \*\*1,000 students\*\*, including:



\* Age

\* Gender

\* Study hours per day

\* Social media usage

\* Netflix usage

\* Part-time job status

\* Attendance percentage

\* Sleep hours

\* Diet quality

\* Exercise frequency

\* Parental education level

\* Internet quality

\* Mental health rating

\* Extracurricular participation

\* Exam score



\## Technologies Used



\* Python

\* Pandas

\* NumPy

\* Matplotlib

\* Seaborn

\* Scikit-learn

\* Google Colab



\## Project Workflow



The project was completed in the following steps:



1\. Loaded and explored the dataset.

2\. Checked for missing values and cleaned the data.

3\. Filled missing values in the parental education column.

4\. Encoded categorical variables using Label Encoding.

5\. Performed Exploratory Data Analysis (EDA) using different visualizations.

6\. Selected the input features and target variable.

7\. Split the dataset into training and testing sets.

8\. Trained a Linear Regression model.

9\. Evaluated the model using MAE, MSE, and R² Score.

10\. Analyzed feature importance using the model coefficients.



\## Exploratory Data Analysis



The following visualizations were created during the analysis:



\* Correlation Heatmap

\* Correlation with Exam Score

\* Study Hours vs Exam Score

\* Sleep Hours vs Exam Score

\* Social Media Usage vs Exam Score

\* Mental Health Rating Distribution

\* Diet Quality vs Exam Score

\* Gender vs Exam Score

\* Part-Time Job vs Exam Score

\* Attendance Percentage vs Exam Score

\* Actual vs Predicted Exam Scores



\## Key Findings



Some observations from the analysis include:



\* Study hours per day showed the strongest positive relationship with exam scores.

\* Mental health rating had a moderate positive relationship with exam performance.

\* Sleep hours and attendance showed weak positive relationships with exam scores.

\* Social media usage and Netflix viewing showed weak negative relationships with exam scores.

\* The Linear Regression model achieved good predictive performance on the testing data.



\## Machine Learning Model



A \*\*Linear Regression\*\* model was trained to predict students' exam scores.



\### Model Performance



\* \*\*Mean Absolute Error (MAE):\*\* 4.17

\* \*\*Mean Squared Error (MSE):\*\* 26.41

\* \*\*R² Score:\*\* 0.897



The Linear Regression model achieved an \*\*R² score of 0.897\*\*, meaning it explained approximately \*\*89.7% of the variation\*\* in exam scores for this dataset.



\## Repository Structure



\* Student\_Wellbeing\_Academic\_Performance\_Analysis.ipynb

\* student\_habits\_performance.csv

\* feature\_importance.csv

\* README.md

\* images/



\## About This Project



I created this project to practice data analysis and machine learning using Python. It gave me the opportunity to work through the full process of cleaning a dataset, exploring relationships between variables, building a prediction model, and evaluating its performance.



