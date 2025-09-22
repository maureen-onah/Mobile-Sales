# Mobile-Sales
- [Project Overview](#-project-overview)
- [Dataset Overview](#-dataset-overview)
- [Tools Used](#-tools-used)
- [Insights](#-insights)
- [Visualization](#-visualizations)
- [SQL Queries](#-sql-queries)
- [Profile](#--profile)

## 📖Project Overview  

This project analyzes mobile phone sales data sourced from Kaggle.  
The goal is to uncover customer purchasing trends, payment preferences, and product performance across different demographics and locations.  
The analysis highlights key trends in customer preferences, sales volume distribution, and regional performance metrics.
SQL was used for querying and cleaning raw data, while Excel supported quick summaries and visualizations.
Power BI brought all insights together in an interactive dashboard, enabling deeper exploration and decision-making.


---

## Dataset Overview  
- *Source:* [Kaggle - Mobile Sales Dataset](https://www.kaggle.com/datasets/waqi786/mobile-sales-dataset)   
- *Format:* CSV  
- *Size:* 1000+ transactions  

### Sample Records (first 3 transactions)
| InvoiceNo | StockCode | Description  | Quantity | InvoiceDate | UnitPrice | CustomerID | Country |
|-----------|-----------|--------------|----------|-------------|-----------|------------|---------|
| 537226    | 22728     | mobile a     | 6        | 12/1/2010   | 3.75      | 15311      | UK      |
| 537227    | 22729     | mobile b     | 8        | 12/1/2010   | 5.00      | 15312      | UK      |
| 537228    | 22730     | mobile c     | 2        | 12/1/2010   | 7.50      | 15313      | UK      |

---

## Tools Used  
- *Power BI* → Dashboard & Visual Analytics  
- *Excel* → Pivot Tables & Aggregations  
- *SQL* → Data Extraction & Queries  
- *GitHub* → Portfolio & Project Documentation

---

## Visualization

### Power BI Dashboard

<img width="1080" height="555" alt="WhatsApp Image 2025-09-22 at 12 04 33_0281a133" src="https://github.com/user-attachments/assets/482decf6-ad6a-445f-bb0d-4584aeebc6dc" />

---
## Insights

- *Total Revenue:* 40.22M  
- *Top Gender by Sales:* Female & Other (13.47M each)  
- *Top Payment Method:* Credit Card (11.30M)  
- *Best-Selling Model:* "huge" (283K revenue)  

---
## SQL
The following SQL queries were used to extract key insights from the dataset
   
```sql
---Find the most expensive brand----
SELECT TOP 1 Brand, MAX(UnitPrice) AS HighestPrice
FROM mobile_sales
GROUP BY Brand
ORDER BY HighestPrice DESC;

```




