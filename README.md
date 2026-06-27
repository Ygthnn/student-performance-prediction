# Student Performance Prediction

A machine-learning regression project that predicts a student's Performance Index using academic and lifestyle-related variables.

## Project Overview

The purpose of this project is to analyze the factors associated with student performance and compare different regression models for predicting a student's Performance Index.

The project includes:

* Data inspection and cleaning
* Exploratory data analysis
* Data visualization
* Feature and target separation
* Model training
* Model evaluation
* Feature importance analysis
* Individual student score prediction

## Dataset

The dataset was obtained from Kaggle:

**Student Performance – Multiple Linear Regression**

The original dataset contains 10,000 observations and six columns.

### Features

| Feature                          | Description                                                    |
| -------------------------------- | -------------------------------------------------------------- |
| Hours Studied                    | Number of hours studied                                        |
| Previous Scores                  | Student's previous academic score                              |
| Extracurricular Activities       | Whether the student participates in extracurricular activities |
| Sleep Hours                      | Average number of sleep hours                                  |
| Sample Question Papers Practiced | Number of practice papers completed                            |

### Target

| Target            | Description                           |
| ----------------- | ------------------------------------- |
| Performance Index | The student's final performance score |

## Project Structure

```text
student-performance-prediction/
│
├── data/
│   └── Student_Performance.csv
│
├── notebooks/
│   └── student_performance_analysis.ipynb
│
├── images/
├── requirements.txt
├── README.md
└── .gitignore
```

## Data Cleaning

The dataset was inspected for missing and duplicate values.

* Original observations: 10,000
* Missing values: 0
* Duplicate rows: 127
* Final observations after duplicate removal: 9,873

The `Extracurricular Activities` column was converted from categorical values into numerical values:

* No = 0
* Yes = 1

Column names were also converted to lowercase and spaces were replaced with underscores.

## Exploratory Data Analysis

Several graphs were created to examine the relationships between the input variables and student performance.

The analysis showed that:

* Previous scores have the strongest relationship with the Performance Index.
* Hours studied also have a clear positive relationship with performance.
* Sleep hours, practice papers, and extracurricular activities have weaker relationships with the target.
* Students participating in extracurricular activities had a slightly higher average Performance Index.

### Correlation with Performance Index

| Feature                          | Correlation |
| -------------------------------- | ----------: |
| Previous Scores                  |      0.9151 |
| Hours Studied                    |      0.3753 |
| Sleep Hours                      |      0.0504 |
| Sample Question Papers Practiced |      0.0434 |
| Extracurricular Activities       |      0.0261 |

## Models

Three regression models were trained:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

The dataset was divided into:

* 80% training data
* 20% testing data

A fixed random state of 42 was used to make the results reproducible.

## Evaluation Metrics

The models were evaluated using:

* Mean Absolute Error
* Root Mean Squared Error
* R² score

Lower MAE and RMSE values indicate better performance. An R² score closer to 1 indicates that the model explains more of the variation in the target variable.

## Model Results

| Model             |    MAE |   RMSE |     R² |
| ----------------- | -----: | -----: | -----: |
| Linear Regression | 1.6470 | 2.0751 | 0.9884 |
| Random Forest     | 1.8988 | 2.3726 | 0.9849 |
| Decision Tree     | 2.4082 | 3.0345 | 0.9753 |

## Best Model

Linear Regression achieved the best performance.

It produced:

* The lowest MAE
* The lowest RMSE
* The highest R² score

The model explains approximately 98.84% of the variation in the Performance Index.

This suggests that the relationships in this dataset are largely linear.

## Linear Regression Coefficients

| Feature                          | Coefficient |
| -------------------------------- | ----------: |
| Hours Studied                    |      2.8510 |
| Previous Scores                  |      1.0184 |
| Extracurricular Activities       |      0.5738 |
| Sleep Hours                      |      0.4721 |
| Sample Question Papers Practiced |      0.1887 |

The coefficients represent the estimated change in the predicted Performance Index caused by a one-unit increase in each feature while the other variables remain constant.

For example, one additional hour studied is associated with an increase of approximately 2.85 points in the predicted Performance Index.

## Random Forest Feature Importance

| Feature                          | Importance |
| -------------------------------- | ---------: |
| Previous Scores                  |     0.8468 |
| Hours Studied                    |     0.1420 |
| Sample Question Papers Practiced |     0.0052 |
| Sleep Hours                      |     0.0047 |
| Extracurricular Activities       |     0.0013 |

Previous scores were the most important feature in the Random Forest model, followed by hours studied.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/Ygthnn/student-performance-prediction.git
```

Enter the project directory:

```bash
cd student-performance-prediction
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
notebooks/student_performance_analysis.ipynb
```

## Example Prediction

The project includes a function for predicting the Performance Index of a new student.

```python
predicted_score = predict_student_performance(
    hours_studied=7,
    previous_scores=80,
    extracurricular_activities="Yes",
    sleep_hours=7,
    practice_papers=5
)

print("Predicted Performance Index:", predicted_score)
```

## Conclusion

This project successfully compared three regression algorithms for predicting student performance.

Linear Regression was the most accurate model, achieving an R² score of 0.9884. Previous academic scores and hours studied were the strongest predictors of performance.

The results show statistical associations within this dataset and should not be interpreted as proof that these variables directly cause academic performance.

## Future Improvements

Possible future improvements include:

* Hyperparameter tuning for the tree-based models
* Cross-validation
* Testing additional regression algorithms
* Adding a web interface using Streamlit
* Saving the trained model for future predictions
* Testing the model on real-world student data