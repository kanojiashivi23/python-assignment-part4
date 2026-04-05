## Student Performance Analysis & Prediction

This project is part of my Python Assignment — Part 4, where I worked on analyzing student performance data, creating visualizations, and building a machine learning model to predict whether a student will pass or fail.

The goal of this assignment was not just to get accurate predictions, but to understand the complete data workflow — from exploration to visualization to model building.

📁 Project Structure
python-assignment-part4/
├── part4_visualization_ml.ipynb
├── students.csv
├── plot1_bar.png
├── plot2_histogram.png
├── plot3_scatter.png
├── plot4_box.png
├── plot5_line.png
├── plot6_seaborn_bar.png
├── plot7_seaborn_scatter.png
├── plot8_feature_importance.png
└── README.md
📌 Dataset

The dataset contains performance data of 15 students with the following features:

Academic scores: Math, Science, English, History, PE
Attendance percentage
Study hours per day
Target variable:
1 → Pass
0 → Fail
🔍 Task 1 — Data Exploration
Loaded dataset using pandas
Checked structure using .head(), .shape, .dtypes
Generated summary statistics using .describe()
Counted pass vs fail students
Compared subject-wise averages for passing and failing students
Identified the student with highest overall average score
📊 Task 2 — Data Visualization (Matplotlib)

# Created and saved the following plots:

Bar chart — Average score per subject
Histogram — Distribution of math scores
Scatter plot — Study hours vs average score
Box plot — Attendance comparison (Pass vs Fail)
Line plot — Math vs Science scores per student
📈 Task 3 — Data Visualization (Seaborn)
Bar plots comparing Math & Science scores for Pass vs Fail
Scatter plot of Attendance vs Average Score with regression lines

💡 Observation:
Seaborn made it easier to create visually appealing and statistical plots, while Matplotlib required more manual control and setup.

🤖 Task 4 — Machine Learning
Model Used:
Logistic Regression
Steps:
Selected features and target variable
Split data into training (80%) and testing (20%)
Applied feature scaling using StandardScaler
Trained the model
Evaluated using accuracy score
Output:
Training accuracy
Test accuracy
Predictions for each test student with correctness
📌 Feature Importance
Extracted model coefficients
Sorted features based on impact
Visualized using a horizontal bar chart

👉 Positive values increase the probability of passing
👉 Negative values increase the probability of failing

🎯 Bonus

Predicted result for a new student based on input features and displayed prediction probability.

📊 Key Insights
Study hours and attendance strongly influence performance
Academic scores across subjects contribute differently
Due to the small dataset, model accuracy may vary
🚀 Conclusion

This project helped me understand:

Real-world data analysis workflow
Importance of visualization in insights
Basics of machine learning model building
🙌 Author

Shivangi Kanojia

Just copy this into your README.md and click Commit changes ✅
