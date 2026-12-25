# Heart Disease Prediction Using Machine Learning

## Project Overview

This project focuses on predicting the presence of heart disease using machine learning classification algorithms based on patients' medical attributes.

The objective is to analyze patient data, identify relevant patterns, compare different classification models, and select a suitable model for heart disease prediction.

**Domain:** Healthcare

## Dataset Description

The dataset was provided in two CSV files:

- `values.csv` – Contains patients' medical information.
- `labels.csv` – Contains the target variable.

Both files were merged using the common `patient_id` column.

**Dataset Summary:**
- Total records: 180
- Total columns: 15
- Input features: 13
- Target variable: `heart_disease_present`
- Target classes:
  - `0` – No heart disease
  - `1` – Heart disease present

## Project Workflow

1. **Data Collection:** Downloaded and loaded the dataset from the provided source.
2. **Data Preparation:** Merged the two CSV files using `patient_id`.
3. **Exploratory Data Analysis:** Analyzed feature distributions, missing values, duplicates, and relationships between features.
4. **Data Preprocessing:**
   - StandardScaler for numerical features.
   - OneHotEncoder for the categorical `thal` feature.
   - ColumnTransformer for handling different feature types.
5. **Train-Test Split:** Split the dataset into 80% training and 20% testing data using stratified sampling.
6. **Model Building:** Implemented eight classification algorithms.
7. **Hyperparameter Tuning:** Used GridSearchCV with five-fold cross-validation for selected models.
8. **Model Evaluation:** Compared models using accuracy, precision, recall, F1-score, and confusion matrices.
9. **Model Selection:** Selected Gradient Boosting as the final candidate model.
10. **Model Saving:** Saved the complete preprocessing and model pipeline using Joblib.

## Machine Learning Algorithms

The following classification algorithms were implemented:

- Logistic Regression
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Naive Bayes
- Gradient Boosting
- LightGBM

## Model Performance

| Metric | Gradient Boosting |
|---|---:|
| Accuracy | 91.67% |
| Precision | 84.21% |
| Recall | 100% |
| F1-score | 91.43% |

Gradient Boosting was selected because it achieved the joint-highest accuracy, the highest recall, and the highest F1-score among the evaluated models.

It correctly identified all 16 actual heart disease cases in the test dataset.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- Joblib
- Jupyter Notebook / Google Colab

## Model Saving and Prediction

The complete preprocessing and Gradient Boosting pipeline was saved using Joblib.

The saved pipeline was loaded and tested with a new patient record to demonstrate prediction.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/heart-disease-prediction-ml.git
   ```

2. Navigate to the project directory:

   ```bash
   cd heart-disease-prediction-ml
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Run the notebook cells in sequence.

Download and extract the dataset using the source link provided in the project notebook.

## Project Limitations

- The dataset contains only 180 records.
- Model evaluation was performed on a test set of 36 records.
- Further evaluation using larger and independent datasets is required to assess generalization.

## Disclaimer

This project is developed for educational and learning purposes. The model is a decision-support prototype and must not be used as a substitute for professional medical diagnosis or treatment.
