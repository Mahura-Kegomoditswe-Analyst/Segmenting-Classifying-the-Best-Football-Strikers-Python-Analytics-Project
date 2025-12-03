# Segmenting and Classifying the Best Strikers – Python Project

This project is part of the **Learn Excel, MySQL, Python, Power BI, and ChatGPT for A–Z Data Analysis (5 Courses in 1)** course on Udemy.  
The focus is on analyzing a dataset of 500 football strikers to **segment, classify, and predict the best strikers** using Python, data visualization, feature engineering, clustering, and machine learning techniques.

---

## 📚 Project Overview

In football, strikers play a pivotal role in deciding matches and championships. Identifying the best strikers requires analyzing performance metrics and personal attributes.  

This project, **“Segmenting and Classifying the Best Strikers”**, explores patterns and classifications that distinguish **top-performing strikers** from the rest. Using Python and Jupyter Notebook, the project applies:

- Data cleaning and preprocessing  
- Descriptive and statistical analysis  
- Data visualization  
- Feature engineering  
- KMeans clustering  
- Logistic Regression machine learning model

The insights gained can help coaches, scouts, and analysts make **informed decisions in recruitment, team selection, and strategy planning**.

---

## 📝 Dataset Description

The dataset contains **500 football strikers** with both demographic and performance metrics.

| Variable | Description |
|----------|-------------|
| **Striker_ID** | Unique identifier for each striker |
| **Nationality** | Country of origin |
| **Footedness** | Right or left-footed |
| **Marital Status** | Married (Yes) or Unmarried (No) |
| **Goals Scored** | Total goals scored |
| **Assists** | Total assists |
| **Shots on Target** | Number of shots on target |
| **Shot Accuracy** | Percentage of shots on target |
| **Conversion Rate** | Percentage of goals per shots |
| **Dribbling Success** | Ability to bypass defenders |
| **Movement off the Ball** | How actively striker moves to create opportunities |
| **Hold-up Play** | Ability to retain possession and involve teammates |
| **Aerial Duels Won** | Number of aerial duels won |
| **Defensive Contribution** | Defensive actions like pressing, interceptions |
| **Big Game Performance** | Performance in important matches |
| **Consistency** | Regularity of high performance |
| **Versatility** | Ability to adapt to different tactical systems |
| **Penalty Success Rate** | Efficiency from the penalty spot |
| **Impact on Team Performance** | Influence on team's attacking success |
| **Off-field Conduct** | Professionalism, leadership, and behavior |

---

## 🛠️ Required Tools

- **Python programming language**  
- **Jupyter Notebook**  
- Packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`, `statsmodels`

---

## 🎯 Assignment Tasks

### 1. Data Cleaning
- Load dataset into Jupyter Notebook.  
- Check for missing values and impute using `SimpleImputer`:
  - `median` for numeric  
  - `most frequent` for categorical  
- Ensure correct data types for numeric performance metrics.

---

### 2. Descriptive Analysis
- Perform summary statistics for all numeric variables.  
- Round results to 2 decimal places.

---

### 3. Data Visualization
- Pie chart for **Footedness** percentage distribution.  
- Countplot to visualize footedness across nationalities.

---

### 4. Statistical Analysis
- Determine nationality with **highest average goals scored**.  
- Calculate average conversion rate by footedness.  
- Test for significant differences in consistency rates across nationalities.  
- Evaluate correlation between **Hold-up Play** and **Consistency Rate**.  
- Run regression to test whether Hold-up Play influences Consistency.

---

### 5. Feature Engineering
- Create **Total Contribution Score**:  
  Sum of Goals, Assists, Shots on Target, Dribbling Success, Aerial Duels Won, Defensive Contribution, Big Game Performance, Consistency.  
- Encode `Footedness` and `Marital Status` using `LabelEncoder`.  
- Create dummy variables for `Nationality`.

---

### 6. Clustering Analysis
- Apply **KMeans clustering**:
  - Drop `Striker_ID`  
  - Compute WCSS and visualize **elbow chart** (optimal clusters = 2)  
  - Assign cluster labels to the dataset  
  - Map clusters to `Striker Types`: `Best Strikers` and `Regular Strikers`  
  - Calculate average Total Contribution Score per cluster

---

### 7. Machine Learning Model
- Split features and target (`Striker Types`)  
- Scale features with `StandardScaler`  
- Split data: 80% train, 20% test  
- Build **Logistic Regression** model  
- Predict, evaluate accuracy, and visualize **confusion matrix**

---

## ✅ Key Insights & Conclusions
- Identified top-performing strikers based on **Total Contribution Score** and cluster analysis.  
- Nationality, footedness, and hold-up play affect performance metrics.  
- Logistic Regression predicted striker type with high accuracy.  
- Provides a structured framework for **talent identification and performance evaluation**.

---

## ❓ Assignment Questions
1. **Maximum goals scored by an individual striker**  
2. **Portion of Right-footed strikers in the dataset**  
3. **Nationality with highest average goals scored**  
4. **Average conversion rate for left-footed players**  
5. **Number of left-footed players from France**  
6. **Correlation coefficient between Hold-up Play and Consistency Score**  
7. **Shapiro-Wilk test p-value for consistency score**  
8. **Levene’s test p-value for ANOVA**  
9. **Significant correlation between Hold-up Play and Consistency**  
10. **Beta value of Hold-up Play in regression analysis**  
11. **Average Total Contribution Score for Best Strikers**  
12. **Accuracy score of Logistic Regression model**  

---

