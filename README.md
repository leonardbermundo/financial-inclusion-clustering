# 📊 Financial Inclusion Analysis of Filipinos (K-Modes Clustering)

A data science project that applies clustering techniques to analyze financial inclusion patterns based on education and income levels among Filipinos.

---

## 📌 Overview

This project explores how socioeconomic factors such as education and income influence financial inclusion. Using clustering techniques, the goal is to identify underserved segments and provide data-driven insights for improving access to financial services.

---

## 📊 Dataset

The dataset contains demographic and financial-related attributes, including:

- Education level  
- Income level  
- Access to financial products  
- Usage of digital financial services  

---

## ⚙️ Tech Stack

- **Programming:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn  
- **Clustering:** K-Modes (for categorical data)  
- **Visualization:** Matplotlib, Seaborn  

---

## 📊 Methodology

### 1. Data Preparation
- Cleaned dataset and handled missing values  
- Processed categorical features for clustering  

### 2. Exploratory Data Analysis (EDA)
- Analyzed distributions of education and income levels  
- Examined patterns related to financial access  

### 3. Clustering
- Applied **K-Modes clustering** to segment individuals  
- Selected optimal number of clusters  

---

## 🏆 Results

- Identified distinct population segments based on financial access  
- Highlighted groups with limited access to financial services

---

## 🔍 Key Insights

- Individuals with **lower income and lower education levels** have significantly lower financial inclusion  
- Limited adoption of digital financial services is a major barrier  
- Segmentation enables targeted financial inclusion strategies  

---

## 💡 Recommendations

- Promote financial literacy programs  
- Improve accessibility of digital banking services  
- Develop targeted financial products for underserved groups  

---

## 📊 Visualizations

### Elbow Method

I performed iteration by running K-Modes multiple times for different numbers of clusters (k = 1–10) to compute cost values for the Elbow Method.

I chose **k = 4** as this provides better differentiation between clusters.

<img width="590" height="290" alt="image" src="https://github.com/user-attachments/assets/e236d8cf-6adf-487a-aa5c-460b826e738a" />

### Cluster Result

<img width="857" height="385" alt="Screenshot 2026-04-06 at 12 58 47 AM" src="https://github.com/user-attachments/assets/a56eb581-b065-4cd0-be9d-6697bb8a31ec" />

### Cluster Distribution

<img width="590" height="390" alt="image" src="https://github.com/user-attachments/assets/261caa07-d713-4f2d-ba2c-889929b03d02" />

<img width="592" height="529" alt="image" src="https://github.com/user-attachments/assets/c17a207b-587e-476f-bf94-dbbeef794b3f" />




