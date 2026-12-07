# 🩺 Disease Prediction Using Symptoms

A Machine Learning project that predicts disease categories based on symptoms using a **Decision Tree Classifier** implemented with Python and Scikit-learn.

## 📌 Project Overview

The Disease Prediction Using Symptoms project aims to build a multi-class classification model that identifies possible disease categories based on the symptoms provided as input.

The project covers the complete machine learning workflow, including data cleaning, exploratory data analysis, feature engineering, model training, evaluation, and visualization.

## 🎯 Project Objectives

- Analyze disease and symptom data.
- Perform data cleaning and preprocessing.
- Explore symptom distributions and disease categories.
- Convert categorical symptom information into numerical features.
- Implement a Decision Tree Classification model.
- Evaluate model performance using classification metrics.
- Identify important symptom features using feature importance.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning |
| MultiLabelBinarizer | Symptom encoding |
| Decision Tree Classifier | Disease classification |
| Joblib | Model serialization |

## 📂 Dataset Information

The project uses a disease-symptom dataset containing disease labels and associated symptoms.

The dataset includes the following files:

- `dataset.csv` – Main disease and symptom dataset.
- `Symptom-severity.csv` – Symptom severity information.
- `symptom_Description.csv` – Disease descriptions.
- `symptom_precaution.csv` – Disease precaution information.

### Dataset Summary

| Description | Details |
|---|---:|
| Original records | 4,920 |
| Columns | 18 |
| Disease categories | 41 |
| Symptom columns | 17 |
| Records after duplicate removal | 304 |
| Unique symptom features | 131 |

## ⚙️ Project Workflow

### 1. Data Loading and Exploration

- Loaded the dataset using Pandas.
- Examined dataset dimensions, column names and data types.
- Identified missing values and unique disease categories.
- Analyzed the distribution of diseases.

### 2. Data Cleaning

- Removed unnecessary whitespace from symptom values.
- Identified and removed exact duplicate disease-symptom combinations.
- Examined missing symptom values.
- Standardized inconsistent symptom names.
- Checked for conflicting symptom combinations.

After duplicate removal, 304 unique records remained.

### 3. Exploratory Data Analysis

Performed analysis to understand:

- Disease distribution.
- Missing values in symptom columns.
- Frequency of commonly occurring symptoms.
- Number of symptoms associated with each record.

### 4. Feature Engineering

Used `MultiLabelBinarizer` to convert symptom lists into multi-hot encoded numerical features.

- `1` represents symptom presence.
- `0` represents symptom absence.

The resulting feature matrix contained 131 symptom features.

### 5. Train-Test Split

The dataset was divided into training and testing sets.

- Training records: 243
- Testing records: 61
- Test size: 20%
- Random state: 42
- Stratification: Applied using disease labels.

The encoder was fitted on the training data and used to transform the testing data.

### 6. Model Training

Implemented a Decision Tree Classifier using Scikit-learn.

Initial model configuration:

- Criterion: Entropy
- Random state: 42

The model was trained using encoded symptom features and corresponding disease labels.

### 7. Model Evaluation

Evaluated the model using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 8. Hyperparameter Tuning

Compared different `max_depth` values using 3-fold stratified cross-validation.

The tested values were 2, 3, 4, 5, 6, 8, 10 and unlimited depth.

The highest mean cross-validation accuracy was 59.26% with unlimited depth.

A model with `max_depth=10` was also evaluated.

### 9. Feature Importance

Extracted feature importance scores from the original Decision Tree model to identify the symptoms that contributed most to its decision-making process.

The top features included:

1. Loss of appetite
2. Fatigue
3. Vomiting
4. Malaise
5. Joint pain

A bar chart was generated to visualize the 15 most important symptom features.

### 10. Decision Tree Visualization

Visualized the first three levels of the trained Decision Tree using Scikit-learn's `plot_tree()` function to understand the model's decision-making structure.

## 📊 Model Performance

### Original Decision Tree Model

| Evaluation Metric | Result |
|---|---:|
| Training Accuracy | 100.00% |
| Testing Accuracy | 52.46% |
| Macro F1-score | 0.44 |
| Weighted F1-score | 0.51 |

### Tuned Decision Tree Model

| Evaluation Metric | Result |
|---|---:|
| Training Accuracy | 92.59% |
| Testing Accuracy | 50.82% |

### Model Comparison

The original model achieved higher testing accuracy than the depth-10 tuned model.

Limiting the tree depth reduced training accuracy but did not improve test performance.

The original model also showed a substantial difference between training and testing accuracy, indicating overfitting.

## 📁 Project Structure

```text
Disease-Prediction-Using-Symptoms/
│
├── Disease_Prediction.ipynb
├── Disease_Prediction.html
├── Project_Documentation.docx
├── README.md
├── requirements.txt
│
├── disease_prediction_model.pkl
├── symptom_encoder.pkl
│
└── Dataset/
    ├── dataset.csv
    ├── Symptom-severity.csv
    ├── symptom_Description.csv
    └── symptom_precaution.csv
```

*Note: Include the model, encoder and dataset files only if you have actually added them to the repository. The notebook and HTML filenames can be adjusted to match your uploaded files.*

## 🚀 How to Run the Project

### Option 1: Google Colab

1. Clone or download this GitHub repository.
2. Open Google Colab: https://colab.research.google.com/
3. Upload `Disease_Prediction.ipynb`.
4. Upload the required dataset files when prompted by the notebook.
5. Execute the notebook cells in sequence.

### Option 2: Run Locally

Clone the repository:

```bash
git clone https://github.com/your-username/Disease-Prediction-Using-Symptoms.git
```

Navigate to the project directory:

```bash
cd Disease-Prediction-Using-Symptoms
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run `Disease_Prediction.ipynb` cell by cell after placing the dataset files in the expected location.

## 📦 Requirements

The main Python libraries used are:

```text
pandas
numpy
scikit-learn
matplotlib
joblib
jupyter
nbconvert
```

## 🔮 Future Enhancements

- Experiment with additional classification algorithms.
- Explore larger and more diverse datasets.
- Improve model generalization through better validation and preprocessing.
- Develop an interactive symptom-input interface for educational demonstration.
- Compare model performance using multiple evaluation metrics.



---

⭐ If you find this project useful, feel free to explore the notebook and its implementation.
