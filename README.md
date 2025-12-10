# Salifort Motors Employee Retention Analysis

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![scikit--learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-orange)
![Status](https://img.shields.io/badge/Status-Complete-success)

**Predicting Employee Turnover Risk Using Machine Learning**

A comprehensive data analytics project using the PACE framework to predict employee retention and provide actionable insights for HR strategy.

---

## 📊 Project Overview

Salifort Motors is experiencing employee retention challenges. This project analyzes HR data to:
- Identify key factors driving employee turnover
- Build predictive models to estimate turnover risk
- Provide data-driven recommendations for retention strategies

**Key Results:**
- **98.3% accuracy** in predicting employee turnover
- **93.1% recall** - successfully identifying 93% of at-risk employees
- **0.99 AUC** - excellent model discrimination
- Satisfaction level emerged as the dominant predictor (35.2% feature importance)

---

## 🎯 Business Impact

### Risk Factors Identified
1. **Low Satisfaction** (satisfaction_level < 0.4) → 75%+ turnover rate
2. **Overwork** (250+ hours/month) → elevated attrition
3. **Stagnant Careers** (only 2.05% promoted in 5 years)
4. **Project Load Extremes** (2-3 or 6-7 projects) → higher turnover
5. **3-5 Year Tenure Cliff** → highest risk period

### Recommended Actions
- Implement quarterly satisfaction surveys with actionable follow-up
- Cap monthly working hours at 240 hours
- Establish clear promotion pathways with annual reviews
- Optimize project allocation (target 4-5 projects per employee)
- Focus retention efforts on 3-5 year tenure employees

---

## 📁 Repository Structure

```
salifort-employee-retention/
│
├── data/
│   └── HR_capstone_dataset.csv          # Employee data (14,999 records)
│
├── notebooks/
│   └── Salifort_Motors_Employee_Retention.ipynb  # Main analysis
│
├── documentation/
│   ├── EXECUTIVE_SUMMARY.md             # Business-focused summary
│   ├── PACE_STRATEGY.md                 # Project methodology
│   └── MODEL_RESULTS.md                 # Detailed model performance
│
├── visualizations/
│   └── (Generated from notebook)
│
├── README.md                            # This file
└── requirements.txt                     # Python dependencies
```

---

## 🔧 Technical Stack

**Programming & Analysis:**
- Python 3.8+
- Jupyter Notebook
- pandas, NumPy
- scikit-learn
- matplotlib, seaborn

**Machine Learning Models:**
- Logistic Regression (baseline)
- Decision Tree Classifier
- **Random Forest Classifier** (champion model)

---

## 📈 Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score | AUC |
|-------|----------|-----------|--------|----------|-----|
| Logistic Regression | 82.5% | 79.6% | 82.6% | 81.1% | 0.87 |
| Decision Tree | 98.0% | 98.5% | 91.0% | 94.6% | 0.96 |
| **Random Forest** | **98.3%** | **98.0%** | **93.1%** | **95.5%** | **0.99** |

**Champion Model: Random Forest**
- Best balance of precision and recall
- Robust to overfitting
- Excellent feature interpretability
- Production-ready performance

---

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.8 or higher
Jupyter Notebook or JupyterLab
```

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/billmarmcswss/salifort-employee-retention.git
cd salifort-employee-retention
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

3. **Dataset Setup:**

The notebook automatically searches for `HR_capstone_dataset.csv` in multiple locations:
- Same directory as the notebook
- `data/` subfolder
- Parent directory's `data/` folder

**Recommended:** Place the dataset in the `data/` folder:
```bash
# Dataset should be at: salifort-employee-retention/data/HR_capstone_dataset.csv
```

4. **Launch Jupyter:**
```bash
jupyter notebook
```

5. **Open the analysis:**
Navigate to `notebooks/Salifort_Motors_Employee_Retention.ipynb`

---

## 📊 Dataset Information

**Source:** Salifort Motors HR Department  
**Records:** 14,999 employees  
**Features:** 10 variables

| Feature | Description | Type |
|---------|-------------|------|
| satisfaction_level | Employee satisfaction score (0-1) | Numerical |
| last_evaluation | Most recent performance evaluation (0-1) | Numerical |
| number_project | Number of projects assigned | Numerical |
| average_monthly_hours | Average monthly working hours | Numerical |
| tenure | Years at company | Numerical |
| work_accident | Workplace accident history (0/1) | Binary |
| left | Employee left company (0/1) | Binary (Target) |
| promotion_last_5years | Promoted in last 5 years (0/1) | Binary |
| Department | Department name | Categorical |
| salary | Salary level (low/medium/high) | Categorical |

**Target Variable:** `left` (0 = Stayed, 1 = Left)  
**Class Distribution:** 23.81% turnover rate (3,571 left, 11,428 stayed)

---

## 🎓 Methodology: PACE Framework

This project follows the PACE (Plan–Analyze–Construct–Execute) framework:

### 1. **PLAN**
- Business problem definition
- Stakeholder objectives
- Success criteria

### 2. **ANALYZE**
- Data validation and cleaning
- Exploratory data analysis
- Feature relationship analysis
- Statistical testing

### 3. **CONSTRUCT**
- Feature engineering
- Model development (3 algorithms)
- Hyperparameter tuning
- Model evaluation

### 4. **EXECUTE**
- Business insights synthesis
- Actionable recommendations
- Implementation roadmap
- Success metrics

---

## 🔍 Key Features & Feature Importance

**Top 5 Predictors:**

1. **Satisfaction Level** (35.2%) - Dominant predictor
2. **Number of Projects** (15.8%) - Workload balance
3. **Tenure** (14.1%) - Experience level
4. **Last Evaluation** (12.7%) - Performance feedback
5. **Average Monthly Hours** (11.9%) - Work-life balance

These five features account for ~90% of predictive power and are all actionable by HR and management.

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👤 Author

**Bill Matthews**  
Data Analyst | SQL & Python | Machine Learning

- LinkedIn: [linkedin.com/in/william-matthews-65a071232](https://linkedin.com/in/william-matthews-65a071232)
- GitHub: [github.com/billmarmcswss](https://github.com/billmarmcswss)
- Kaggle: [kaggle.com/williamjmatthews](https://kaggle.com/williamjmatthews)

---

## 🙏 Acknowledgments

- Dataset provided for portfolio development
- Analysis framework based on industry best practices
- Visualization design follows CVD-accessible standards

---

## 📚 Related Projects

- [NYC Taxi Fare Analysis](https://github.com/billmarmcswss/nyc-taxi-fare-analysis) - Multiple linear regression and geospatial analysis
- [Credit Card Fraud Detection](https://github.com/billmarmcswss/credit-card-fraud-detection) - Imbalanced classification with Random Forest
- [Hotel Acme Sands Operations Analysis](https://github.com/billmarmcswss/hotel-acme-operations) - User behavior analytics and hypothesis testing

---

**⭐ If you find this project useful, please consider giving it a star!**
