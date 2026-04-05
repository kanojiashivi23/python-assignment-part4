# Student Performance Analysis & Prediction

This project was created as part of a Python assignment on **Data Visualization and Machine Learning**.

The goal of this assignment is to explore a dataset containing student academic performance, create meaningful visualizations, and build a machine learning model that predicts whether a student will **pass or fail**.

The dataset includes scores in multiple subjects, attendance percentage, study hours per day, and the final pass/fail result.

The project demonstrates a full data science workflow using:

- Pandas
- Matplotlib
- Seaborn
- Scikit-learn


## Repository Structure

python-assignment-part4/

├── part4_visualization_ml.ipynb  
├── students.csv  
├── plot1_bar.png  
├── plot2_histogram.png  
├── plot3_scatter.png  
├── plot4_boxplot.png  
├── plot5_line.png  
├── plot6_seaborn_bar.png  
├── plot7_seaborn_scatter.png  
├── plot8_feature_importance.png  
└── README.md


##  Dataset

The dataset **students.csv** contains academic performance information for **15 students**.

Columns included:

- name
- math
- science
- english
- history
- pe
- attendance_pct
- study_hours_per_day
- passed

The **passed column** is the target variable.

- 1 → Pass  
- 0 → Fail  

The dataset is intentionally small so that each row can be easily inspected and understood while learning the workflow.


## Task 1 — Data Exploration with Pandas

### Student Performance Analysis & Prediction

This project was created as part of a Python assignment on **Data Visualization and Machine Learning**.

The goal of this assignment is to explore a dataset containing student academic performance, create meaningful visualizations, and build a machine learning model that predicts whether a student will **pass or fail**.

The dataset includes scores in multiple subjects, attendance percentage, study hours per day, and the final pass/fail result.

The project demonstrates a full data science workflow using:

- Pandas
- Matplotlib
- Seaborn
- Scikit-learn


## Repository Structure

python-assignment-part4/

├── part4_visualization_ml.ipynb  
├── students.csv  
├── plot1_bar.png  
├── plot2_histogram.png  
├── plot3_scatter.png  
├── plot4_boxplot.png  
├── plot5_line.png  
├── plot6_seaborn_bar.png  
├── plot7_seaborn_scatter.png  
├── plot8_feature_importance.png  
└── README.md


## Dataset

The dataset **students.csv** contains academic performance information for **15 students**.

Columns included:

- name
- math
- science
- english
- history
- pe
- attendance_pct
- study_hours_per_day
- passed

The **passed column** is the target variable.

- 1 → Pass  
- 0 → Fail  

The dataset is intentionally small so that each row can be easily inspected and understood while learning the workflow.


## Task 1 — Data Exploration with Pandas

The dataset was loaded using pandas.

```python
df = pd.read_csv("students.csv")

The first five rows were displayed using:
df.head()

Dataset Shape and Data Types
The dataset structure was inspected using:
df.shape
df.dtypes
This shows the number of rows and columns and the type of data stored in each column

### Summary Statistics
Basic statistics were generated using:
df.describe()

This includes:

Mean
Minimum value
Maximum value
Standard deviation

for all numeric columns.

Pass / Fail Distribution
The number of students who passed and failed was calculated using:
df['passed'].value_counts()

Average Subject Scores for Passing vs Failing Students

Average scores for each subject were calculated separately for students who passed and those who failed.

Subjects analysed:

math
science
english
history
pe

This helps compare the academic performance between passing and failing students.

Student with Highest Overall Average

A temporary column was created to calculate each student's overall average across the five subjects.

subject_cols = ['math','science','english','history','pe']
df['avg_score'] = df[subject_cols].mean(axis=1)

Using this column, the student with the highest average score was identified.

## Task 2 — Data Visualization with Matplotlib

Several visualizations were created using Matplotlib to better understand the patterns in the dataset.

Before creating the plots, the average score column was added:

df['avg_score'] = df[subject_cols].mean(axis=1)

Each plot includes:

A descriptive title
Labelled axes
A legend where applicable
Plot 1 — Bar Chart

Average score per subject across all students.

X-axis → Subject name
Y-axis → Average score

Saved as:

plot1_bar.png

Plot 2 — Histogram

Distribution of math scores.

5 bins were used
A vertical dashed line was added to represent the mean math score

Saved as:

plot2_histogram.png

Plot 3 — Scatter Plot

Relationship between study hours per day and average score.

X-axis → study_hours_per_day
Y-axis → avg_score

Points were coloured based on pass/fail status.

Two groups were plotted separately:

Students who passed
Students who failed

Saved as:

plot3_scatter.png

Plot 4 — Box Plot

Distribution of attendance percentage for passing and failing students.

This allows comparison between the attendance patterns of the two groups.

Saved as:

plot4_boxplot.png

Plot 5 — Line Plot

Math and Science scores were plotted for each student.

X-axis → student name
Y-axis → score

Two separate lines were used:

Math scores
Science scores

Student names were rotated to improve readability.

Saved as:

plot5_line.png

## Task 3 — Data Visualization with Seaborn

Two additional visualizations were created using Seaborn.

Seaborn simplifies many statistical plots and produces cleaner visuals with fewer lines of code.

Plot 6 — Seaborn Bar Plot

Average math and science scores were compared for students who passed and failed.

Two subplots were created:

One for math
One for science

Saved as:

plot6_seaborn_bar.png

Plot 7 — Seaborn Scatter Plot with Regression

A scatter plot showing:

X-axis → attendance_pct
Y-axis → avg_score

Points were coloured based on pass/fail status.

Regression lines were added for both groups.

Saved as:

plot7_seaborn_scatter.png

Experience Using Seaborn vs Matplotlib

While working on the visualizations, I noticed that Seaborn makes it easier to create attractive statistical plots with fewer lines of code.

Matplotlib required more manual configuration for styling and formatting, but it provided greater control over customization.

Using both libraries helped me understand when to use each tool effectively.

## Task 4 — Machine Learning with Scikit-learn

A machine learning model was built to predict whether a student will pass or fail.

Step 1 — Preparing the Data

Features used:

math
science
english
history
pe
attendance_pct
study_hours_per_day

Target variable:

passed

The data was split into training and testing sets:

train_test_split(test_size=0.2, random_state=42)

Feature scaling was applied using StandardScaler to normalize the input features.

Step 2 — Training the Model

A Logistic Regression model was trained using the scaled training data.

The training accuracy was printed to evaluate how well the model learned from the training dataset.

Step 3 — Model Evaluation

Predictions were made on the test dataset.

The following information was displayed:

Student name
Actual label
Predicted label
Whether the prediction was correct

Because the dataset is small (15 students), the test set contains only 3 students, so accuracy values may vary.

Step 4 — Feature Importance

Model coefficients were extracted to determine which features influence predictions the most.

A horizontal bar chart was created showing feature importance.

Green bars → Features pushing predictions toward Pass
Red bars → Features pushing predictions toward Fail

Saved as:

plot8_feature_importance.png

Step 5 — Predicting for a New Student

A new hypothetical student was created with custom feature values.

The trained model predicted whether this student would Pass or Fail, along with the prediction probability.

Conclusion

This assignment demonstrates a complete mini data science workflow:

Data exploration using Pandas
Data visualization using Matplotlib and Seaborn
Building a predictive model using Scikit-learn

Even with a small dataset, the project shows how factors such as subject scores, attendance, and study hours can influence academic performance predictions.

### The assignment helped build practical experiance  with common tools used in real- world data analysis and machine learning



