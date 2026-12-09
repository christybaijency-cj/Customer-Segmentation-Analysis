# Customer-Segmentation-Analysis
Customer segmentation using Python, K-Means clustering, and data visualization to identify customer groups based on annual income and spending score.
# Customer Segmentation Using K-Means Clustering

## 📌 Project Overview

Customer Segmentation is a data analytics and machine learning project that groups customers based on their demographic characteristics, annual income, and spending behaviour.

This project applies **K-Means Clustering**, an unsupervised machine learning algorithm, to identify distinct customer segments and derive meaningful business insights that can support targeted marketing strategies and customer relationship management.

## 🎯 Objectives

- Analyze customer demographics and spending patterns.
- Perform Exploratory Data Analysis (EDA).
- Apply K-Means clustering to segment customers.
- Identify meaningful customer groups based on income and spending score.
- Visualize customer segments and their characteristics.
- Generate actionable business insights and marketing recommendations.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 📂 Dataset

**Dataset:** Mall Customer Segmentation Dataset

**Source:** Kaggle

Dataset Link: https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

### Dataset Features

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Genre | Customer gender category |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Mall-assigned spending score |

## 🔍 Project Methodology

1. Dataset collection and loading.
2. Data inspection and cleaning.
3. Exploratory Data Analysis.
4. Feature selection.
5. Feature scaling using StandardScaler.
6. Optimal cluster selection using the Elbow Method.
7. Customer segmentation using K-Means clustering.
8. Cluster evaluation using the Silhouette Score.
9. Customer segment profiling.
10. Data visualization and business insight generation.

## 📊 Visualizations

The project includes the following visualizations:

- Customer Age Distribution
- Annual Income vs Spending Score
- Elbow Method for Optimal Cluster Selection
- K-Means Customer Segmentation
- Customer Segment Distribution

## 💡 Business Insights

The segmentation analysis helps identify:

- High-income customers with high spending scores.
- High-income customers with lower spending scores.
- Customers with relatively lower income but higher spending scores.
- Customers with lower income and lower spending scores.
- Potential customer groups for personalized marketing and promotional strategies.

These segments can support targeted campaigns, customer engagement initiatives, and improved marketing decisions.

## 📈 Model Evaluation

The clustering model is evaluated using the Silhouette Score to assess cluster separation and cohesion.

The Elbow Method is used as an additional technique to guide the selection of the number of clusters.

## 📁 Project Structure

```text
Customer-Segmentation-Project/
│
├── Customer_Segmentation_Project.ipynb
├── Customer_Segmented_Data.csv
├── Customer_Segmentation_Charts.zip
├── README.md
│
└── visualizations/
    ├── age_distribution.png
    ├── income_spending.png
    ├── elbow_method.png
    ├── customer_segments.png
    └── segment_distribution.png
```

## 🚀 Expected Outcomes

- Identification of distinct customer segments.
- Better understanding of customer spending behaviour.
- Data-driven marketing recommendations.
- Practical experience in machine learning and customer analytics.

## ⚠️ Limitations

The dataset contains demographic information and an assigned spending score rather than transaction-level purchase records.

Therefore, the project does not directly measure purchase frequency, product preferences, customer lifetime value, or actual marketing campaign effectiveness.

## 🏁 Conclusion

This project demonstrates the practical application of unsupervised machine learning in customer analytics.

By applying K-Means clustering and exploratory data analysis, customer groups can be identified and interpreted to support targeted marketing strategies and informed business decisions.

## 👩‍💻 Project Category

Data Analytics | Machine Learning | Customer Analytics | Unsupervised Learning

---

**Developed as part of an Internship Project.**
