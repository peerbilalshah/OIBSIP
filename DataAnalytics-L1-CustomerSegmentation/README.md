# Customer Segmentation Analysis

## Oasis Infobyte Data Analytics Internship – Task 2

**Created by:** Peer Bilal Shah  
**Track:** Data Analytics

## Project Overview

This project focuses on customer segmentation using the K-Means Clustering algorithm. Customers are grouped based on their purchasing behaviour using Recency, Frequency and Monetary (RFM) features.

The purpose is to understand different customer groups and develop targeted marketing strategies.

**Note:** This project uses a sample dataset of 20 customers created for educational and demonstration purposes. It does not represent real customer transaction data.

## Objectives

- Analyse customer purchasing behaviour.
- Apply RFM analysis.
- Standardise customer data using StandardScaler.
- Determine the number of clusters using the Elbow Method.
- Segment customers using K-Means Clustering.
- Visualise and interpret customer segments.
- Recommend suitable marketing strategies.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## RFM Features

- **Recency:** Days since the customer's last purchase.
- **Frequency:** Number of purchases made.
- **Monetary:** Total amount spent by the customer.

## Customer Segments

| Cluster | Customer Segment | Customers |
|---|---|---:|
| 0 | Regular Customers | 7 |
| 1 | Low-Engagement Customers | 8 |
| 2 | High-Value Customers | 5 |

## Project Workflow

1. Dataset creation and inspection.
2. Data quality checking.
3. RFM feature selection.
4. Feature scaling using StandardScaler.
5. Elbow Method for selecting clusters.
6. K-Means clustering.
7. Customer segment analysis.
8. Data visualisation.
9. Marketing recommendations.
10. Exporting the final results.

## Project Files

- `Customer_Segmentation_Analysis.ipynb` – Complete Python analysis.
- `Customer_Segmentation_Results.csv` – Final segmented customer dataset.
- `README.md` – Project documentation.
- `screenshots/` – Project screenshots.

## Conclusion

Customer segmentation was successfully performed using K-Means clustering. The 20 sample customers were divided into three groups based on their purchasing behaviour.

This analysis demonstrates how businesses can use customer segmentation to understand purchasing patterns, improve customer retention and develop targeted marketing campaigns.