# FLO: Customer Segmentation with RFM Analysis

## 📌 Project Overview
This project applies **RFM (Recency, Frequency, Monetary)** Analysis to segment FLO's omnichannel customers according to their purchasing behavior. 

The objective is to identify customer groups with similar shopping patterns and support data-driven marketing decisions through customer segmentation. The resulting segments can be used to improve customer retention, increase campaign effectiveness, and develop personalized marketing strategies.

---

## 💼 Business Problem
FLO, one of Turkey’s leading omnichannel fashion retailers, aims to better understand its customers and create customized marketing strategies for different customer groups. By analyzing historical customer transaction data, the company seeks to:

* Understand customer purchasing behavior
* Identify high-value customers
* Detect customers at risk of churn
* Create actionable customer segments
* Support targeted marketing campaigns

---

## 📊 Dataset Information
The dataset contains customer shopping behavior between 2020 and 2021 for omnichannel customers who have made purchases through both online and offline channels.

### Key Features

| Variable | Description |
| :--- | :--- |
| **master_id** | Unique customer identifier |
| **order_channel** | Shopping channel used by the customer |
| **first_order_date** | Date of the first purchase |
| **last_order_date** | Date of the most recent purchase |
| **order_num_total_ever_online** | Total number of online purchases |
| **order_num_total_ever_offline** | Total number of offline purchases |
| **customer_value_total_ever_online** | Total spending through online channels |
| **customer_value_total_ever_offline**| Total spending through offline channels |
| **interested_in_categories_12** | Product categories purchased within the last 12 months |

---

## 🛠️ Methodology

### 1. Data Understanding
The dataset was explored to understand:
* Variable types, missing values, and descriptive statistics.
* General data structure.

### 2. Data Preparation
Several preprocessing steps were applied:
* Date variables were converted into `datetime` format.
* Online and offline purchase counts/spending values were aggregated.
* Two new features were created: `total_order_num` and `total_customer_value`.

### 3. Exploratory Data Analysis
Customer behavior was analyzed across sales channels by examining customer distribution, average order frequency, and average spending behavior.

### 4. RFM Metric Calculation
For each customer, three key metrics were calculated:

| Metric | Description |
| :--- | :--- |
| **Recency** | Days since the last purchase |
| **Frequency** | Total number of purchases |
| **Monetary** | Total spending amount |

### 5. RFM Scoring
Customers were assigned scores from 1 to 5 using quantile-based segmentation. Higher scores indicate stronger customer value. The following scores were generated: *Recency Score, Frequency Score, Monetary Score, RF Score, and RFM Score.*

### 6. Customer Segmentation
Customers were grouped into 10 meaningful segments based on their **RF scores**:
* *Champions, Loyal Customers, Potential Loyalists, New Customers, Promising, Need Attention, About To Sleep, At Risk, Can’t Lose, Hibernating.*

---

## 🎯 Business Cases

### 🚀 Case A: Premium Women’s Footwear Brand Launch
FLO plans to introduce a new premium women’s footwear brand. The target audience consists of customers who:
* Belong to the **Champions** or **Loyal Customers** segments.
* Have a monetary value above **250 TL**.
* Have previously purchased products from **women’s categories**.
* **Output:** `new_brand_target_customer_id.csv`

### 💰 Case B: Men’s and Children’s Product Discount Campaign
FLO plans to launch a promotional campaign for men’s and children’s products. The target audience consists of customers who:
* Belong to the **Can’t Lose**, **Hibernating**, or **New Customers** segments.
* Have shown interest in **men’s or children’s** product categories.
* **Output:** `discount_target_customer_ids.csv`

---

## 💻 Technologies Used
* **Python** (Pandas, Datetime)
* **Jupyter Notebook**
* **RFM Analysis**

---

## 📁 Project Structure
```text
flo-rfm-customer-segmentation/
│
├── data/
│   └── flo_data_20k.csv
│
├── notebooks/
│   └── FLO_RFM_Analysis.ipynb
│
├── outputs/
│   ├── rfm.csv
│   ├── new_brand_target_customer_id.csv
│   └── discount_target_customer_ids.csv
│
├── src/
│   └── rfm.py
│
└── README.md

---

## 📈 Results

The project successfully segmented customers using RFM methodology and generated actionable customer groups for marketing activities. The analysis demonstrates how customer transaction data can be transformed into business insights that support:

* **Personalized Marketing Strategies:** Tailored campaigns based on specific segment behaviors.
* **Customer Retention Initiatives:** Early warning signs for customers at risk of churn (*At Risk* / *Can't Lose* segments).
* **Campaign Targeting:** High-efficiency targeting for new brand launches and category-specific discounts.
* **Revenue Optimization:** Maximizing lifetime value by focusing resources on high-value segments (*Champions* / *Loyal Customers*).

---

## ✍️ Author
**Data Science Portfolio Project** *Customer Segmentation with RFM Analysis*