# 🧬 Cancer Treatment Recommendation System Using Machine Learning

## 📌 Project Overview

The **Cancer Treatment Recommendation System** is a Machine Learning-based academic case study designed to analyze synthetic cancer patient data and predict recorded treatment labels based on patient characteristics.

Oncologists face immense challenges in diagnosing and determining suitable treatment options for cancer patients due to the complexity and vast amount of medical data involved.

This case study explores how Machine Learning techniques can support healthcare data analysis by identifying patterns in patient information and generating treatment-label predictions.

The system uses patient age, cancer type, and cancer stage as input features to predict possible treatment labels using multiple Machine Learning classification algorithms.

**Note:** This is an academic case study inspired by the healthcare decision-support problem definition. It is not an official IBM product or a clinically validated medical system.

---

## 🎯 Problem Definition

Oncologists face immense challenges in diagnosing and determining the best treatment options for cancer patients due to the complexity and vast amount of medical data involved. IBM aimed to support these medical professionals by providing a tool that could offer evidence-based, personalized treatment recommendations.

This case study explores the application of Machine Learning to analyze patient characteristics and predict treatment labels from synthetic patient records.

## 🎯 Project Objectives

- Analyze synthetic cancer patient data.
- Perform data cleaning and preprocessing.
- Explore patient age, cancer types, and cancer stages.
- Analyze frequently recorded cancer treatments.
- Apply different Machine Learning classification algorithms.
- Compare algorithm performance using evaluation metrics.
- Identify the best-performing model in the experiment.
- Generate the top three predicted treatment labels.
- Develop an interactive patient prediction interface.

---

## 📂 Project Structure

```text
Cancer_Treatment_Recommendation_System/
│
├── README.md
│
├── data/
│   ├── cancer_synthetic_dataset.xlsx
│   └── cancer_synthetic_dataset.csv
│
├── notebooks/
│   └── Cancer_Treatment_Analysis.ipynb
│
├── results/
│   ├── age_distribution.png
│   ├── cancer_type_distribution.png
│   ├── cancer_stage_distribution.png
│   └── treatment_distribution.png
│
├── documentation/
│   └── Cancer_Case_Study.pdf
│
├── presentation/
│   └── Cancer_Treatment_Presentation.pptx
│
└── requirements.txt
```

---

## 📊 Dataset Description

The project uses a synthetic cancer patient dataset containing **200 records and 6 attributes**.

### Dataset Attributes

| Attribute | Description |
|---|---|
| Synthetic Patient ID | Unique synthetic patient identifier |
| Age | Patient age |
| Type of Cancer | Type of cancer |
| Stage of Cancer | Cancer stage |
| Treatment | Recorded treatment label |
| Record Type | Indicates whether the data is synthetic |

### Dataset Statistics

| Parameter | Value |
|---|---:|
| Total Records | 200 |
| Total Attributes | 6 |
| Unique Cancer Types | 18 before cleaning |
| Treatment Classes | 36 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Training Records | 160 |
| Testing Records | 40 |

**Dataset Source:** Synthetic Demo Data sheet from the provided Excel dataset.

**Important:** The dataset contains synthetic data only. It does not contain real patient medical records.

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab / Jupyter Notebook |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Dataset Formats | Excel, CSV |
| Interactive Interface | IPyWidgets |

---

## ⚙️ Project Workflow

### 1. Data Collection

Load the synthetic cancer patient dataset from an Excel file.

### 2. Dataset Inspection

- Check dataset dimensions.
- Identify column names and data types.
- Check missing values.
- Identify duplicate records.
- Generate statistical summaries.

### 3. Data Cleaning and Preprocessing

- Remove duplicate records.
- Remove duplicate patient IDs.
- Standardize cancer names.
- Standardize cancer stage names.
- Remove unnecessary spaces.
- Convert age into numerical format.

### 4. Exploratory Data Analysis (EDA)

Analyze the dataset to understand:

- Patient age distribution.
- Distribution of cancer types.
- Distribution of cancer stages.
- Frequently recorded treatments.

### 5. Feature Selection

**Input Features (X):**

- Age
- Type of Cancer
- Stage of Cancer

**Target Variable (Y):**

- Treatment

### 6. Data Encoding and Transformation

- StandardScaler for numerical features.
- OneHotEncoder for categorical features.
- ColumnTransformer for combining preprocessing operations.

### 7. Train-Test Split

The dataset is divided into:

- 80% Training Data (160 records).
- 20% Testing Data (40 records).

### 8. Machine Learning Algorithms

Four classification algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Support Vector Machine (SVM)

### 9. Model Evaluation

The algorithms are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score

### 10. Best Model Selection

Based on the current experimental results, Logistic Regression achieved the highest accuracy and was selected as the final model.

### 11. Treatment Prediction

The selected model generates the top three predicted treatment labels based on patient input features.

### 12. Interactive Patient Prediction System

An interactive interface allows users to enter:

- Patient Age
- Gender
- Cancer Type
- Cancer Stage

The system displays the top three predicted treatment labels with their model-estimated probabilities.

**Note:** Gender is collected for display purposes only. It is not available in the original dataset and is not used by the model.

---

## 📈 Algorithm Performance Comparison

The following results were obtained during the current experiment.

| Algorithm | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 95.0% | 91.7% | 90.7% | 90.8% |
| Decision Tree | 92.5% | 87.4% | 88.9% | 88.0% |
| Random Forest | 92.5% | 87.4% | 88.9% | 88.0% |
| SVM | 90.0% | 80.7% | 82.1% | 81.2% |

**Best Performing Algorithm:** Logistic Regression

**Accuracy:** 95%

These results are based on a single train-test split and are not evidence of clinical effectiveness or reliable medical treatment recommendations.

---

## 🏆 Top 3 Treatment Predictions

The final model generates the three highest-scoring treatment labels for a given patient input.

### Example Prediction

| Rank | Predicted Treatment | Model-Estimated Probability |
|---|---|---:|
| 1 | FOLFIRI (Irinotecan, 5 FU, Leucovorin) | 56.78% |
| 2 | FOLFOX (Oxaliplatin, 5 FU) | 8.17% |
| 3 | Dasatinib | 7.43% |

The percentages represent model-estimated probabilities for the synthetic dataset labels. They do not represent treatment effectiveness or the probability of clinical success.

---

## 💻 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/MailaAkhil/Cancer_Treatment_Recommendation_System.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Cancer_Treatment_Recommendation_System
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Project

Open the following notebook:

`notebooks/Cancer_Treatment_Analysis.ipynb`

Execute the notebook cells sequentially.

---

## 📁 Project Resources

| Resource | Description |
|---|---|
| Case Study Notebook | Complete Python implementation |
| Excel Dataset | Original synthetic dataset |
| CSV Dataset | Dataset in CSV format |
| Results | EDA graphs and visualizations |
| Documentation | Detailed case study report |
| Presentation | Project presentation |

---

## 🌟 Expected Outcomes

- Understanding synthetic cancer patient data through EDA.
- Identifying patterns in recorded treatment labels.
- Comparing different Machine Learning classification algorithms.
- Selecting the best-performing experimental model.
- Generating top-three treatment-label predictions.
- Demonstrating an interactive Machine Learning prediction system.

---

## 🔮 Future Enhancements

- Use larger and properly validated datasets.
- Include additional clinically relevant patient features.
- Improve model generalization through cross-validation.
- Explore advanced Machine Learning algorithms.
- Develop an interactive web application using Flask or Streamlit.
- Integrate validated clinical evidence and expert review.
- Perform fairness, calibration, and external validation studies.

---

## 👥 Project Team

This project was collaboratively developed by a team of five members.

| S.No | Team Member | Role |
|---:|---|---|
| 1 | Akhil Maila | Team Lead |
| 2 | G. Anil | Team Member |
| 3 | B. Aravind | Team Member |
| 4 | C. Charan | Team Member |
| 5 | V. Benjamin Raj | Team Member |

**Team Lead:** Akhil Maila

**GitHub:** [MailaAkhil](https://github.com/MailaAkhil)

All five team members collaboratively contributed to the development and completion of this academic case study.

---

## ⚠️ Medical Disclaimer

This project is developed strictly for educational and academic purposes.

- The dataset contains synthetic patient information.
- Predictions are based on patterns in synthetic treatment labels.
- The model is not clinically validated.
- Predicted treatments must not be used for actual medical decisions.
- Treatment decisions must always be made by qualified healthcare professionals.

---

## 📜 License

This project is intended for educational and academic purposes.
---
