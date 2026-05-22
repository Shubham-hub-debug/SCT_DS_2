# 🚢 Titanic Dataset — Data Cleaning & Exploratory Data Analysis (EDA)

## 📌 Task Overview
Perform data cleaning and exploratory data analysis (EDA) on the Titanic dataset 
from Kaggle. Explore the relationships between variables and identify patterns 
and trends in the data.

## 📂 Dataset
- **Source** : [Kaggle Titanic Dataset](https://www.kaggle.com/competitions/titanic)
- **File Used** : `train.csv` (891 rows, 12 columns)

## 🛠️ Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 🧹 Data Cleaning Steps
- Filled missing **Age** values with median age
- Filled missing **Embarked** values with mode
- Dropped **Cabin** column (77% missing values)
- Created new column **AgeGroup** (Child, Teen, Young Adult, Adult, Senior)
- Created new column **FamilySize** (SibSp + Parch + 1)

## 📊 EDA — Key Analyses Performed
- Overall Survival Rate
- Survival by Gender
- Survival by Passenger Class
- Survival by Age Group
- Fare Distribution Analysis
- Family Size vs Survival
- Embarkation Port Analysis
- Correlation Heatmap

## 📈 Key Findings
1. Overall survival rate was **38.4%**
2. **Women** survived at a much higher rate than men (74% vs 19%)
3. **1st class** passengers had the best survival rate (63%)
4. **Children** had better survival chances than adults
5. Higher **fare** correlates with better survival
6. **Small families** (2-4 members) survived better than solo travelers
7. Passengers from **Cherbourg** had the highest survival rate

## 📁 File Structure
