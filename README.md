# Chicago Socioeconomic Analysis

This project analyzes real-world socioeconomic data of Chicago using **SQL** and **Python**.  
It uses an open dataset from the City of Chicago that contains indicators such as poverty rate, unemployment, income, and hardship index for each community area.

---

## 🧠 Objectives
- Understand the dataset of selected socioeconomic indicators in Chicago  
- Store and query data using **SQLite**  
- Perform exploratory data analysis (EDA) using **SQL and Pandas**  
- Visualize relationships using **Seaborn**

---

## 🧱 Project Steps
1. Load the dataset from the City of Chicago open data portal  
2. Store the data in a local SQLite database  
3. Write SQL queries to explore and summarize the data  
4. Visualize patterns such as the relationship between income and hardship index

---

## ⚙️ Tools and Libraries
- Python  
- Pandas  
- SQLite3  
- Seaborn  
- ipython-sql  
- PrettyTable  

---

## 📊 Example Queries

```sql
-- Total number of records
SELECT COUNT(*) FROM chicago_socioeconomic_data;

-- Areas with high per-capita income
SELECT community_area_name, per_capita_income_
FROM chicago_socioeconomic_data
WHERE per_capita_income_ > 60000;
