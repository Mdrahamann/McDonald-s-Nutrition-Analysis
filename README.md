# 🍔 McDonald’s Nutrition Analysis

## 📌 Overview
This project analyses the nutritional content of McDonald’s menu items using Python in Google Colab. The goal is to explore calories, fat, sodium, sugar, protein, and other nutrients to identify the healthiest and unhealthiest items and provide data‑driven insights.

---

## 📁 Dataset
The dataset includes:
- Item name  
- Calories  
- Calories from Fat  
- Total Fat (g)  
- Saturated Fat (g)  
- Trans Fat (g)  
- Cholesterol (mg)  
- Sodium (mg)  
- Carbs (g)  
- Fiber (g)  
- Sugars (g)  
- Protein (g)  
- Weight Watchers Points  

Dataset: *McDonaldsMenuNutrition.csv*

---

## 🔍 Key Questions
- Which items have the highest calories?  
- Which items contain the most sodium or sugar?  
- What are the healthiest items based on calories, sodium, and protein?  
- How do macronutrients (fat, carbs, protein) compare across the menu?  
- What correlations exist between nutrients?

---

## 📊 Analysis & Visualisations
This project includes:
- Top 10 highest‑calorie items  
- Top 10 highest‑sodium items  
- Protein vs Calories scatter plot  
- Correlation heatmap  
- Macronutrient breakdown pie chart  
- Healthy vs unhealthy item classification  

All visualisations were created using Matplotlib and Seaborn.

---

## 🧹 Data Cleaning
- Removed duplicates  
- Standardised column names  
- Converted numeric columns  
- Added new features:
  - `protein_ratio`
  - `sugar_ratio`
  - `fat_ratio`

---

## 🧠 Insights
- Burgers and large meals contain the highest calories.  
- Breakfast and chicken items have extremely high sodium levels.  
- Desserts and drinks contain the highest sugar.  
- Chicken items generally offer better protein‑to‑calorie ratios than beef.  
- Drinks add calories without nutritional value.  
- Fried items have the highest calorie density.

---

## 🛠️ Tools & Technologies
- Python  
- Google Colab  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

---

## 📂 Project Structure
