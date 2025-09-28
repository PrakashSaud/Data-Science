# 🏅 Nobel Prize Data Analysis

This project explores the history of Nobel Prize laureates from 1901 to 2020.  
We use **Python, Pandas, Matplotlib, Seaborn, and Plotly** to uncover patterns across categories, countries, institutions, and laureates.

---

## 📊 Project Highlights

### Data Exploration & Cleaning
- Inspected dataset shape, columns, and missing values.
- Explained why certain fields (`birth_date`, `organization_name`) have NaNs.
- Converted `birth_date` to datetime and computed prize `share_pct`.

### Visual Analysis
- **Donut & Bar Charts (Plotly):** Gender representation & category counts.  
- **Choropleth Map (Plotly):** Prizes by country (with ISO codes).  
- **Sunburst Chart (Plotly):** Hierarchy of country → city → organization.  
- **Trends Over Time (Matplotlib):**  
  - Rolling averages for number of prizes.  
  - Prize sharing trends (secondary y-axis).  
- **Age Analysis (Seaborn):**  
  - Distribution of laureate ages.  
  - Trends over time (LOWESS).  
  - Boxplots & category comparisons.  
- **Cities & Institutions:** Top research hubs vs laureates’ birthplaces.

### Key Insights
- Women represent only ~6% of laureates, with Literature & Peace having relatively higher representation.  
- The US surged post-WWII, dominating Nobel Prizes (esp. in Economics, Physics, Medicine).  
- Discoveries often cluster in **university towns** (Cambridge MA, Stanford, Cambridge UK).  
- Laureates today are recognized at **older ages** than in the early 1900s.  

---

## 🛠️ Tech Stack
- **Language:** Python 3  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Plotly  
- **Environment:** Jupyter Notebook / Google Colab  

---

## 📂 Repository Structure