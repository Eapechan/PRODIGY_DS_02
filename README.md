# 🚢 Titanic Dataset - Data Cleaning & Exploratory Data Analysis (EDA)

## 📌 Task Overview
This project is part of **Task-02** from Prodigy InfoTech.  
The objective is to **perform data cleaning and exploratory data analysis (EDA)** on a dataset of choice (Titanic dataset from Kaggle in this case).  

The goal is to:
- Handle missing and inconsistent data.  
- Explore data distributions and patterns.  
- Visualize relationships between features.  
- Identify key insights and trends.  

---

## 📂 Project Files
- **`train.csv`** → Raw Titanic dataset.  
- **`cleaned_titanic.csv`** → Cleaned dataset after preprocessing.  
- **`task_2.jpynb.ipynb`** → Jupyter Notebook containing the EDA process.  
- **`task.png`** → Task description reference.  

---

## ⚙️ Steps Performed
### 1. Data Cleaning
- Checked for missing values (`Age`, `Cabin`, `Embarked`).  
- Filled missing `Age` with median, `Embarked` with mode, and dropped irrelevant columns (`Cabin`, `Ticket`).  
- Converted categorical variables (`Sex`, `Embarked`) into numerical format.  

### 2. Exploratory Data Analysis (EDA)
- **Univariate Analysis** → Distribution of `Age`, `Fare`, survival counts.  
- **Bivariate Analysis** → Relationship between survival and features (`Sex`, `Pclass`, `Embarked`).  
- **Multivariate Analysis** → Combined influence of multiple variables (e.g., `Sex` + `Pclass`).  

### 3. Visualizations
- Count plots for categorical variables.  
- Histograms for continuous variables.  
- Heatmap of correlations.  
- Survival rates across different classes and genders.  

---

## 📊 Key Insights
- **Gender** played a crucial role in survival (females had higher survival rates).  
- **Class (Pclass)** strongly influenced survival chances (1st class > 2nd class > 3rd class).  
- Younger passengers had a higher chance of survival compared to older ones.  

---

