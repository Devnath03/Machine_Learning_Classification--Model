
# Advanced Student Exam Classification Project

## Overview
This repository provides a comprehensive workflow for building, training, and evaluating classification models to predict student exam outcomes. The project leverages machine learning techniques, specifically Decision Tree Classifiers, to analyze student performance data and predict whether a student will pass or fail based on study habits and attendance.

## Contents
- **Decision_Tree.ipynb**: Jupyter notebook with complete code for data preprocessing, model training, evaluation, and prediction using scikit-learn.
- **Student_Exam.csv**: Dataset containing student features and exam results.
- **README.md**: Project documentation and usage guide.

## Dataset Description
`Student_Exam.csv` contains the following columns:
- `Hours Studied`: Number of hours a student studied.
- `Attendance (%)`: Student's attendance percentage.
- `Homework Completed`: Whether homework was completed (`Yes`/`No`).
- `Pass`: Target variable indicating exam result (`Yes`/`No`).

## Workflow
1. **Data Loading & Exploration**
   - Load the dataset using pandas.
   - Explore data shape, null values, and feature types.
2. **Preprocessing**
   - Encode categorical variables using LabelEncoder.
   - Split features (`Hours Studied`, `Attendance (%)`, `Homework Completed`) and target (`Pass`).
   - Train-test split for model validation.
3. **Model Training**
   - Train a Decision Tree Classifier on the training set.
4. **Evaluation**
   - Predict on the test set.
   - Calculate accuracy and display confusion matrix.
5. **Prediction**
   - Predict exam outcome for new/unseen student data.

## Usage Instructions
1. **Requirements**
   - Python 3.x
   - Jupyter Notebook
   - pandas, numpy, scikit-learn

2. **Run the Notebook**
   - Open `Decision_Tree.ipynb` in Jupyter Notebook.
   - Execute cells sequentially to reproduce the workflow.

3. **Custom Predictions**
   - Modify the test array in the last cell to predict outcomes for different student profiles:
     ```python
     test = np.array([[hours_studied, attendance, homework_completed]])
     model.predict(test)
     ```

## Model Details
- **Algorithm**: Decision Tree Classifier
- **Features Used**: Hours Studied, Attendance (%), Homework Completed
- **Target**: Pass/Fail
- **Metrics**: Accuracy, Confusion Matrix

## Example Results
- **Accuracy**: Calculated using `accuracy_score` from scikit-learn
- **Confusion Matrix**: Visualizes true/false positives and negatives

## Extending the Project
- Try other classification algorithms (e.g., Random Forest, Logistic Regression)
- Add more features (e.g., quiz scores, participation)
- Visualize decision boundaries and feature importances
- Deploy as a web app for interactive predictions

## License
This project is for educational purposes. Feel free to use and modify for your own learning or research.
