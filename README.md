# 🏥 30-Day Patient Readmission Prediction

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-Healthcare%20Analytics-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/TOOL-Python-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AREA-Machine%20Learning-16A34A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-Completed-success?style=for-the-badge" />
</p>

<p align="center">
  <i>Using machine learning to explore and predict patient readmission risk.</i>
</p>

---

## 📌 Project Overview

The 30-Day Patient Readmission Prediction Case Study focuses on using data analytics and machine learning to understand patient readmissions.

Patient readmission occurs when a patient returns to a hospital after being discharged. Understanding the factors associated with readmission can help healthcare providers identify patients who may require additional attention and support.

In this project, I worked with a healthcare dataset to explore patient information, prepare the data and develop machine learning models to predict whether a patient would be readmitted within 30 days.

The project demonstrates how machine learning can be applied to healthcare data to support better analysis and informed decision-making.

## 🎯 Project Objectives

The main objectives of this project were to:

- 🏥 Explore and understand the patient dataset.
- 🔍 Perform Exploratory Data Analysis (EDA).
- 🧹 Inspect and prepare the data for machine learning.
- ⚖️ Examine the distribution of readmission classes.
- ✂️ Split the dataset into training and testing sets.
- 🔢 Encode categorical variables into numerical values.
- 📏 Prepare features for machine learning.
- 🤖 Apply machine learning algorithms.
- 📊 Evaluate model performance.

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| 🐍 Python | Programming and data analysis |
| 🐼 Pandas | Data manipulation and preparation |
| 🔢 NumPy | Numerical operations |
| 📊 Matplotlib | Data visualisation |
| 📈 Seaborn | Exploratory data analysis visualisations |
| 🤖 Scikit-learn | Machine learning and model evaluation |
| 🧱 Databricks | Development environment |
| 🐙 GitHub | Project documentation and version control |

## 📂 Dataset Overview

The dataset contained **3,000 patient records**.

### Dataset Information

| Description | Result |
|---|---:|
| Total records | 3,000 |
| Missing values | 0 |
| Readmission: No | 2,134 |
| Readmission: Yes | 866 |

The dataset contained two target classes:

- **No:** Patients who were not readmitted within 30 days.
- **Yes:** Patients who were readmitted within 30 days.

### 🎯 Target Variable

The target variable was used to identify whether a patient experienced readmission within 30 days.

The prediction task was treated as a binary classification problem because the outcome had two possible classes: Yes or No.

## 🔎 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the structure and characteristics of the dataset before building machine learning models.

The analysis included:

- Checking the number of rows and columns.
- Inspecting data types.
- Checking for missing values.
- Exploring the distribution of the target variable.
- Understanding the balance between readmitted and non-readmitted patients.
- Identifying patterns and relationships in the available data.

The dataset contained no missing values, which meant that missing-value treatment was not required during the initial preparation stage.

## ⚙️ Data Preparation

Before building the machine learning models, I prepared the dataset to ensure that it was suitable for analysis.

The preparation process included:

### 1. Train-Test Split

The dataset was divided into two separate groups:

- **Training data:** Used to train the machine learning model.
- **Testing data:** Used to evaluate how well the model performs on unseen data.

The split was:

| Dataset | Records |
|---|---:|
| Training set | 2,400 |
| Testing set | 600 |

### 2. Encoding Categorical Variables

Machine learning algorithms require numerical inputs.

Categorical variables were therefore converted into numerical representations through encoding.

The encoded training dataset contained 10 features.

### 3. Feature Preparation

The features were prepared for machine learning to ensure that the algorithms could work with the available information.

### 4. Class Distribution

The target variable contained more patients who were not readmitted than patients who were readmitted.

| Class | Records | Approximate Percentage |
|---|---:|---:|
| No Readmission | 2,134 | 71.1% |
| Readmission | 866 | 28.9% |

This class distribution was important to consider when evaluating model performance.

## 🤖 Machine Learning

The project introduced machine learning classification techniques to predict patient readmission.

### K-Nearest Neighbours (KNN)

K-Nearest Neighbours is a supervised machine learning algorithm that classifies a new observation based on the classes of its closest neighbouring observations.

In this project, KNN was explored as a classification approach for predicting whether a patient would be readmitted within 30 days.

The algorithm compares patient records based on their feature values and uses nearby observations to make a prediction.

### Model Development Workflow

1. Prepare the dataset.
2. Separate the features and target variable.
3. Split the data into training and testing sets.
4. Encode categorical variables.
5. Prepare the features for modelling.
6. Train the KNN model.
7. Generate predictions.
8. Evaluate the model.

## 📊 Model Evaluation

Model evaluation is an important part of machine learning because it helps determine how well a model performs on unseen data.

The following evaluation measures are relevant to this classification problem:

- **Accuracy:** Measures the overall percentage of correct predictions.
- **Precision:** Measures how many predicted readmissions were actually readmissions.
- **Recall:** Measures how many actual readmissions the model correctly identified.
- **F1-Score:** Balances precision and recall.
- **Confusion Matrix:** Shows correct and incorrect predictions for each class.

For healthcare readmission prediction, recall is particularly important because identifying patients who may be readmitted can help healthcare providers consider additional support.

*Note: Actual model evaluation scores should be added after confirming the final results from the notebook.*

## 💡 Business and Healthcare Value

Predicting patient readmission risk can provide useful information for healthcare organisations.

Potential benefits include:

- Identifying patients who may need additional support after discharge.
- Helping healthcare teams understand readmission patterns.
- Supporting better patient follow-up planning.
- Providing information that may assist healthcare resource planning.
- Supporting data-driven healthcare decisions.

Machine learning predictions should support, not replace, professional clinical judgement.

## 📁 Project Structure

The following is a suggested GitHub repository structure:

```text
30-Day-Readmission-Case-Study/
│
├── README.md
│
├── notebooks/
│   └── Patient_Readmission_Analysis
│
├── data/
│   └── dataset.csv
│
└── images/
    └── readmission_visualisations.png
```

*Note: Update the file and folder names to match the actual contents of your repository. Do not upload confidential patient information.*

## 🎓 Skills Demonstrated

Through this project, I developed and demonstrated skills in:

- 🧹 Data cleaning and preparation.
- 🔎 Exploratory Data Analysis.
- 🐍 Python programming.
- 🐼 Data manipulation using Pandas.
- 📊 Data visualisation.
- 🔢 Categorical encoding.
- ✂️ Train-test splitting.
- 🤖 Machine learning classification.
- 📈 Model evaluation.
- 🏥 Applying data science to healthcare problems.

## 🏁 Conclusion

The 30-Day Patient Readmission Prediction Case Study provided practical experience in applying data analytics and machine learning to a healthcare problem.

Through data exploration, preparation and machine learning, I developed an understanding of how patient information can be used to investigate readmission patterns and build predictive classification models.

This project strengthened my understanding of the machine learning workflow, particularly data preparation, classification and model evaluation.

---

## 👩‍💻 Project Author

**Toy Mogohlwane**

*Turning data into insights that matter.* 💙


