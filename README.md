# Heart Disease Classification 🫀

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.12%2B-orange.svg)](https://www.tensorflow.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.2%2B-F7931E.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A comprehensive machine learning project comparing multiple classification algorithms to predict heart disease presence using the UCI Cleveland Clinic dataset.

## 📋 Project Overview

This project implements and compares **6 different machine learning algorithms** for binary classification of heart disease:
- Logistic Regression (Baseline)
- K-Nearest Neighbors (KNN)
- Support Vector Machines (SVM)
- Decision Trees
- Random Forest
- Artificial Neural Networks (ANN)

The project also explores dimensionality reduction using **Principal Component Analysis (PCA)** to optimize model performance.

## 📊 Dataset

**Source**: [UCI Heart Disease - Cleveland Clinic (Kaggle)](https://www.kaggle.com/datasets/aavigan/cleveland-clinic-heart-disease-dataset)

**Details**:
- 303 patient observations
- 14 clinical features
- Binary target: presence/absence of heart disease

### Features
| Feature | Description | Type |
|---------|-------------|------|
| age | Age in years | Numeric |
| sex | Gender (1=male, 0=female) | Categorical |
| cp | Chest pain type (4 values) | Categorical |
| trestbps | Resting blood pressure (mm Hg) | Numeric |
| chol | Serum cholesterol (mg/dl) | Numeric |
| fbs | Fasting blood sugar > 120 mg/dl | Categorical |
| restecg | Resting ECG results | Categorical |
| thalach | Maximum heart rate achieved | Numeric |
| exang | Exercise induced angina | Categorical |
| oldpeak | ST depression induced by exercise | Numeric |
| slope | Slope of peak exercise ST segment | Categorical |
| ca | Number of major vessels (0-3) | Numeric |
| thal | Thalassemia type | Categorical |
| num | **Target**: Disease presence (0/1) | Label |

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/khubaib-devs/heart-disease-classification.git
cd heart-disease-classification
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the Jupyter notebook:
```bash
jupyter notebook notebooks/IML_Final_Project_0597.ipynb
```

## 📁 Project Structure

```
heart-disease-classification/
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
├── .gitignore                        # Git ignore rules
├── data/
│   └── processed_cleveland.csv       # Dataset
├── notebooks/
│   └── IML_Final_Project_0597.ipynb  # Main analysis notebook
└── docs/
    └── ML_Project.pdf                # Detailed project report
```

## 🔬 Methodology

### 1. Exploratory Data Analysis (EDA)
- Missing value analysis and handling
- Statistical summaries and distributions
- Correlation analysis
- Target variable distribution (class balance)

### 2. Data Preprocessing
- Feature scaling using StandardScaler
- One-hot encoding for multi-level categorical variables
- Train-test split (80/20)
- PCA for dimensionality reduction (95% variance retention)

### 3. Model Implementation
All models implemented with:
- Hyperparameter tuning
- Cross-validation
- Consistent random seeds for reproducibility

### 4. Evaluation Metrics
- Accuracy
- Precision & Recall
- Positive/Negative Predictive Values
- Confusion Matrices
- ROC-AUC Curves
- Training time analysis

## 📈 Key Results

> **Note**: Detailed results, confusion matrices, and model comparisons are available in the [project report](docs/ML_Project.pdf) and the Jupyter notebook.

### Model Performance Summary
| Algorithm | Accuracy | Precision | Recall | Training Time |
|-----------|----------|-----------|--------|---------------|
| Logistic Regression | - | - | - | - |
| KNN | - | - | - | - |
| SVM | - | - | - | - |
| Decision Tree | - | - | - | - |
| Random Forest | - | - | - | - |
| Neural Network | - | - | - | - |

*Run the notebook to see complete results and visualizations.*

## 💡 Key Findings

- **Feature Importance**: Analysis of which clinical features are most predictive
- **PCA Impact**: Effect of dimensionality reduction on model performance
- **Algorithm Comparison**: Trade-offs between accuracy, interpretability, and computational cost
- **Recommended Model**: [To be determined based on your results]

## 📚 Documentation

For detailed implementation details, hyperparameters, and in-depth analysis, refer to:
- [Project Report (PDF)](docs/ML_Project.pdf)
- [Jupyter Notebook](notebooks/IML_Final_Project_0597.ipynb)

## 🛠️ Technologies Used

- **Python 3.8+**
- **Data Analysis**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Machine Learning**: scikit-learn
- **Deep Learning**: TensorFlow/Keras
- **Environment**: Jupyter Notebook

## 📝 Course Information

**Course**: Introduction to Machine Learning  
**Institution**: [Your University]  
**Semester**: [Your Semester]  
**Project Type**: Individual Academic Project

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Khubaib**
- GitHub: [@khubaib-devs](https://github.com/khubaib-devs)
- LinkedIn: https://www.linkedin.com/in/khubaibsaleem/

## 🙏 Acknowledgments

- UCI Machine Learning Repository for the dataset
- Cleveland Clinic Foundation for data collection
- Course instructors for project guidance

---

*This project was completed as part of an academic course on Introduction to Machine Learning. All code is original work.*
