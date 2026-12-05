# Analyzing-school-education-data-using-Python-and-Machine-Learning
This project focuses on analyzing school education data using Python and Machine Learning techniques. It explores student attendance, academic performance, school infrastructure, and Mid-Day Meal (MDM) procurement to identify meaningful patterns and insights.
The project uses five different datasets containing school information, student attendance, test scores, infrastructure facilities, and meal procurement records. These datasets are cleaned, processed, integrated, and analyzed using Python libraries.

Additionally, five machine learning classification algorithms are implemented to classify schools into High Attendance and Low Attendance categories based on school-level information.

🎯 Project Objectives

Analyze student attendance patterns across different schools and districts.

Identify monthly and district-wise attendance trends.

Analyze student test score distributions.

Examine the availability of school infrastructure facilities.

Analyze Mid-Day Meal procurement quantities.

Clean and integrate multiple datasets with different file formats.

Identify data quality issues and missing values.

Build a school-level High/Low attendance classification model.

Compare the performance of five machine learning algorithms.

Evaluate models using accuracy, precision, recall, and F1-score.

🛠️ Technologies & Libraries Used

Technology

Purpose

Python

Main programming language

Pandas

Data manipulation and preprocessing

NumPy

Numerical operations

Matplotlib

Data visualization

Seaborn

Statistical visualization

Scikit-learn

Machine learning and model evaluation

JSON

Reading JSON dataset

ZIPFILE

Reading files directly from ZIP archive

📂 Dataset Information

The project uses the Track 4 Education Dataset, which contains five different files in CSV, JSON, and Excel formats.

Dataset Files

File Name

Format

Description

track4_school_master.csv

CSV

School details and basic information

track4_student_attendance.csv

CSV

Daily student attendance records

track4_test_scores.json

JSON

Student academic performance

track4_school_infrastructure.csv

CSV

Availability of school facilities

track4_mid_day_meal_procurement.xlsx

Excel

Mid-Day Meal procurement records

The datasets are linked using a common school_id field.

⚙️ Project Workflow

1. Data Loading

Imported all five datasets directly from a ZIP archive.

Used Pandas to read CSV and Excel files.

Used JSON to load test score records.

Inspected dataset structure, columns, and data types.

2. Data Cleaning & Preprocessing

Standardized school IDs.

Cleaned inconsistent text values.

Removed duplicate records.

Handled missing and invalid values.

Converted date columns into proper datetime format.

Identified impossible attendance records.

Flagged full attendance records on Sundays.

Converted infrastructure availability into binary values (0 and 1).

Standardized meal procurement quantities.

Converted test scores into percentages.

3. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand different aspects of school education.

The project includes the following visualizations:

Distribution of Student Attendance Rates.

Monthly Average Student Attendance.

Average Attendance Rate by District.

Distribution of Standardized Test Scores.

School Infrastructure Availability.

Total Mid-Day Meal Procurement by Grain.

4. Machine Learning Implementation

A school-level dataset was created by calculating average attendance for each school.

Schools were classified into two categories:

High Attendance: Schools with average attendance above or equal to the median threshold.

Low Attendance: Schools with average attendance below the median threshold.

Five classification algorithms were implemented:

Logistic Regression

K-Nearest Neighbors (KNN)

Gaussian Naive Bayes

Decision Tree Classifier

Support Vector Machine (SVM)

5. Model Evaluation

The machine learning models were evaluated using the following performance metrics:

Accuracy Score

Precision Score

Recall Score

F1-Score

Confusion Matrix

Classification Report

A common train-test split and preprocessing pipeline were used for fair comparison.

📊 Results & Key Insights

Exploratory Data Analysis Findings

Average student attendance remained around 80–81% across most districts.

Monthly attendance showed fluctuations in later months.

Drinking water was the most available school facility, at approximately 87%.

Playground availability was the lowest, at approximately 54%.

Rice was the most procured grain, with approximately 8.1 million kg.

Standardized test scores showed multiple peaks around 55%, 65%, and 75%.

Machine Learning Model Comparison

The following values are approximate readings from the model comparison chart.

Algorithm

Accuracy

Precision

Recall

F1-Score

Naive Bayes

59%

58%

63%

60%

Decision Tree

55%

55%

65%

59%

SVM

54%

53%

63%

58%

Logistic Regression

53%

53%

56%

54%

KNN

51%

51%

60%

55%

Best Performing Model: Gaussian Naive Bayes achieved the highest approximate accuracy of 59%.

The results indicate that the available school-level attributes and infrastructure features have limited predictive power for attendance classification. Further improvements require additional relevant features and more rigorous model evaluation.
