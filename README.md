# 🩺 Early Stage Diabetes Risk Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting the risk of early-stage diabetes using Machine Learning techniques. It uses the Early Stage Diabetes Risk Prediction dataset to analyze patient symptoms and identify patterns associated with diabetes.

Three Machine Learning classification algorithms are implemented and evaluated to compare their predictive performance.

## 🎯 Objectives

- Predict early-stage diabetes risk based on patient symptoms and demographic information.
- Perform data preprocessing and feature selection.
- Implement and compare different Machine Learning algorithms.
- Improve model performance through hyperparameter tuning.
- Evaluate models using multiple performance metrics.

## 📊 Dataset Description

**Dataset:** Early Stage Diabetes Risk Prediction

The dataset contains:
- 520 records
- 16 input features
- 1 target variable (`Class`)

The features include:
- Age
- Gender
- Polyuria
- Polydipsia
- Sudden weight loss
- Weakness
- Polyphagia
- Genital thrush
- Visual blurring
- Itching
- Irritability
- Delayed healing
- Partial paresis
- Muscle stiffness
- Alopecia
- Obesity

**Target Variable:** `Class` (Positive / Negative)

## ⚙️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- IPyWidgets

## 🔄 Data Preprocessing

The following preprocessing techniques were implemented:

- Handling categorical variables.
- One-Hot Encoding.
- Feature scaling using StandardScaler.
- Stratified train-test splitting (80:20).
- Feature selection using SelectKBest and Mutual Information.
- Preprocessing pipelines to avoid data leakage.

## 🤖 Machine Learning Algorithms

### 1. K-Nearest Neighbors (KNN)
Classifies a new data point based on the nearest neighboring data points.

### 2. Decision Tree Classifier
Uses a tree-like structure of decision rules to classify diabetes risk.

### 3. Gaussian Naive Bayes
Uses Bayes' theorem and probability distributions for classification.

## 🔍 Model Optimization

Hyperparameter tuning was performed using GridSearchCV to identify suitable model configurations.

A Majority Voting Ensemble was also explored to combine predictions from multiple classifiers.

## 📈 Model Performance

### Initial Model Accuracy

| Algorithm | Accuracy |
|---|---:|
| K-Nearest Neighbors | 91.35% |
| Decision Tree | 96.10% |
| Gaussian Naive Bayes | 88.08% |

### Tuned Model F1-Scores

| Algorithm | Tuned F1-Score |
|---|---:|
| K-Nearest Neighbors | 97.19% |
| Decision Tree | 96.66% |
| Gaussian Naive Bayes | 90.62% |

## 📊 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Specificity
- ROC-AUC
- Balanced Accuracy
- Matthews Correlation Coefficient (MCC)
- Confusion Matrix
- ROC Curve

Repeated Stratified Cross-Validation was also used to examine model performance across different data splits.

## 📂 Project Structure

```text
Diabetes-Risk-Prediction-ML/
│
├── Diabetes_Prediction_ML_Final_Project.ipynb
├── diabetes_data_upload.csv
├── README.md
├── requirements.txt
│
└── images/
    ├── confusion_matrix.png
    ├── roc_curve.png
    └── model_comparison.png
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open Google Colab.
3. Upload the `.ipynb` notebook.
4. Upload the dataset if it is not already available.
5. Install the required libraries if necessary.
6. Run all notebook cells sequentially.

## 💡 Key Learnings

- Data preprocessing and feature engineering.
- Applying classification algorithms.
- Hyperparameter optimization.
- Model evaluation and comparison.
- Understanding classification performance metrics.
- Building an interactive prediction interface.

## 🔮 Future Enhancements

- Explore additional Machine Learning algorithms.
- Improve model generalization.
- Develop a web-based diabetes risk prediction application.
- Integrate real-time prediction capabilities.

## ⚠️ Disclaimer

This project is developed for educational and academic purposes. Its predictions are not a substitute for professional medical diagnosis or advice.

## 👩‍💻 Project Information

**Project Title:** Early Stage Diabetes Risk Prediction Using Machine Learning

**Domain:** Artificial Intelligence and Machine Learning

**Platform:** Google Colab

**Language:** Python

---

⭐ If you find this project interesting, feel free to explore the notebook and its implementation.

**Early Detection Through Machine Learning!** 🩺
