# 🎬 Movie Budgets vs. Box Office Revenue

## 📌 Project Overview
This project explores the relationship between **movie production budgets** and **box office revenues** using a film industry dataset (`cost_revenue_dirty.csv`).  

The guiding question was:  
👉 **Do higher film budgets lead to higher box office revenues?**

To answer this, the project walks through the complete **data science workflow**:  
1. Data exploration and cleaning  
2. Subsetting data with conditions  
3. Visualization with Seaborn (scatter plots & bubble charts)  
4. Feature engineering (decades)  
5. Regression analysis with Seaborn and scikit-learn  

---

## 🛠️ Tools & Libraries
- **Python 3**  
- **Pandas** → data cleaning & analysis  
- **Matplotlib & Seaborn** → visualization  
- **scikit-learn** → linear regression modeling  
- **Jupyter Notebook** → interactive exploration  

---

## 📊 Key Steps
### 1. Data Cleaning
- Removed unwanted characters (`$`, `,`) from budget and revenue columns.  
- Converted `Release_Date` into datetime.  
- Created a clean dataset (`data_clean`) excluding unreleased films.  

### 2. Data Exploration
- Summary statistics for production budgets and revenues.  
- Found that about **37% of films lost money** (revenue < budget).  
- Identified films with **$0 revenue** domestically or worldwide.  

### 3. Visualization
- Scatter plots of budget vs revenue.  
- **Bubble charts** displaying three dimensions:  
  - Budget  
  - Revenue  
  - Release date  
- Showed how **movie budgets exploded after 1970**.  

### 4. Feature Engineering
- Converted years into **decades** using floor division (`//`).  
- Split dataset into **old films** (pre-1970) and **new films** (post-1970).  

### 5. Regression Analysis
- Used Seaborn’s `.regplot()` for visual regressions.  
- Ran **linear regression with scikit-learn**:  
  - **Slope ≈ 3.1** → Every $1 increase in budget predicted ≈ $3 in revenue (new films).  
  - **R² ≈ 0.56** → Budgets explain ~56% of variation in revenues for modern films.  
  - Old films showed a **much weaker fit**, confirming poor predictability.  
- Example prediction: A $350M budget film is estimated to earn ≈ **$600M worldwide**.  

---

## 🎯 What I Learned
Completing this project helped me practice and reinforce key data science skills:

- **Data Wrangling**
  - Cleaned financial columns with nested loops and `.str.replace()`.  
  - Filtered DataFrames with multiple conditions using both `.loc[]` and `.query()`.  

- **Visualization**
  - Created **scatter plots** and **bubble charts** with Seaborn.  
  - Styled charts using Seaborn themes and Matplotlib parameters.  
  - Applied floor division (`//`) to group years into decades.  

- **Regression Analysis**
  - Overlaid regression lines with Seaborn.  
  - Ran linear regression with scikit-learn to calculate intercepts, slopes, and R².  
  - Learned to interpret regression outputs in a real-world context.  

- **Critical Thinking**
  - Saw how **data quality and era differences** (old vs new films) affect model fit.  
  - Understood that higher budgets generally lead to higher revenues — but not always profitability.  

---

## 🙌 Summary
This was a **complete, end-to-end data science project** that combined:  
- Cleaning and preparing messy data  
- Exploratory analysis  
- Visualization and storytelling  
- Regression modeling and interpretation  

Although the dataset is outdated, it provided an excellent opportunity to practice **core data science skills** that are transferable to modern datasets and business problems.  