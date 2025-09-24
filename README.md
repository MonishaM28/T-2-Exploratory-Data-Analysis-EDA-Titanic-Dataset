# Exploratory Data Analysis (EDA) Titanic Dataset

![Age Distribution](reports/figures/age_distribution.png)

##  Project Summary
A professional EDA project analyzing the Titanic dataset to uncover patterns, trends, and insights using Python, Seaborn, and Matplotlib. Includes data cleaning, feature engineering, statistical summaries, and polished visualizations ready for AI/ML modeling.

---

## Project Goal
- Explore the Titanic dataset to understand feature distributions and relationships.
- Identify patterns, anomalies, and correlations.
- Generate actionable insights for future Machine Learning modeling.

---

## Dataset
- **Name:** Titanic Dataset  
- **Source:** [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic/data)  
- **Rows × Columns:** 891 × 12  

---

## Key Findings
1. **Gender Effect:** Women had a significantly higher survival rate than men.  
2. **Passenger Class:** First-class passengers had higher survival chances than third-class.  
3. **Family Size:** Passengers traveling alone had lower survival rates.  
4. **Fare & Class Correlation:** Strong correlation detected between `Fare` and `Pclass`.  

---

##  Methodology
1. **Data Cleaning & Preprocessing**
   - Imputed missing `Age` values with median.  
   - Dropped `Cabin` due to excessive missing values.  
   - Created features: `FamilySize` and `IsAlone`.  

2. **Univariate Analysis**
   - Histograms and boxplots to explore feature distributions and outliers.  

3. **Bivariate & Multivariate Analysis**
   - Correlation heatmap for numerical features.  
   - Survival analysis by categorical variables.  

---

## Visualizations
All plots are saved in `reports/figures/`:

| Plot | Description |
|------|-------------|
| `age_distribution.png` | Distribution of passenger ages |
| `survival_by_gender.png` | Survival count split by gender |
| `fare_by_class.png` | Fare distribution by passenger class |
| `missing_values_heatmap.png` | Missing values across features |
| `correlation_heatmap.png` | Correlation between numerical features |

---

## Next Steps for ML
- Address multicollinearity for modeling.  
- Apply log transformations to skewed features.  
- Use engineered features (`FamilySize`, `IsAlone`) in predictive modeling.

---

## Tools Used
- **Python:** Pandas, NumPy  
- **Visualization:** Matplotlib, Seaborn  
- **Techniques:** Summary statistics, Missing values analysis, Correlation analysis, Feature engineering  

## How to Run
1. Clone the repo: git clone <https://github.com/MonishaM28/T-2-Exploratory-Data-Analysis-EDA-Titanic-Dataset.git>
2. Install dependencies: pip install -r requirements.txt
3. Open notebook: jupyter notebook notebooks/EDA.ipynb
