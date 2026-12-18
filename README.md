# Food Delivery Performance & Customer Analytics

An end-to-end data analytics project using **Python, Pandas, Excel and Power BI** to analyse food delivery orders, customer behaviour, delivery performance, ratings and order outcomes.

![Power BI Dashboard](Dashboard.png)

---

## 📊 Project Overview

This project analyses **21,321 food delivery orders** to understand:

- Customer behaviour and repeat purchasing
- Revenue and Average Order Value
- Delivery performance
- Kitchen Preparation Time (KPT)
- Rider waiting time
- Customer ratings
- Cancellation and rejection patterns

The project combines **Python-based data analysis and feature engineering** with an interactive **Power BI dashboard**.

---

## 💡 Key Insights

- **Kitchen delays drive rider waiting.** Kitchen Preparation Time and Rider Waiting Time have a correlation of about **0.47**, a moderate positive association.
- **Order readiness matters most.** Riders wait **4.44 min** when orders are marked ready correctly, but **8.63 min** when they are marked incorrectly, almost twice as long.
- **One in three customers comes back.** The repeat customer rate is **33.55%** (3,894 of 11,607 customers).
- **Ratings are strong but sparse.** **69.4%** of rated orders received 5 stars, but only **2,491** of 21,321 orders were rated.
- **Cancellations are low and split.** The non-delivery rate is **0.89%**, with most cancellations by customers (89) or by the platform (81).

---

## 📈 Key Metrics

| Metric | Result |
|---|---:|
| Total Orders | 21,321 |
| Unique Customers | 11,607 |
| Average Order Value | ₹682.62 |
| Delivery Success Rate | 99.11% |
| Repeat Customer Rate | 33.55% |
| Average KPT | 17.33 min |
| Average Rider Wait | 4.83 min |
| Average Rating | 4.36 |
| Rated Orders | 2,491 |
| 5-Star Rating Share | 69.4% |
| Non-Delivery Rate | 0.89% |

---

## 🛠️ Tools & Technologies

Python · Pandas · NumPy · Matplotlib · Microsoft Excel · Power BI · DAX · Power Query · Jupyter Notebook

---

## 🔍 Data Analysis

The analysis (in `food_delivery_analysis.ipynb`) included:

- Data cleaning and validation
- Duplicate and missing-value analysis
- Date/time conversion
- Delivery distance conversion
- Item count extraction
- Customer behaviour analysis
- Delivery performance analysis
- Rating analysis
- Cancellation and rejection analysis
- Feature engineering

### Features Created

- `Distance_km`
- `Item_Count`

---

## 🚚 Operational Analysis

### KPT vs Rider Waiting Time

The correlation between Kitchen Preparation Time and Rider Waiting Time was approximately **0.47**, indicating a moderate positive association in the analysed dataset.

### Order Readiness

Average rider waiting time by order readiness:

| Order Ready Status | Average Rider Wait |
|---|---:|
| Correctly | 4.44 min |
| Missed | 5.75 min |
| Incorrectly | 8.63 min |

---

## 👥 Customer Analysis

The dataset contains **11,607 unique customers**.

- One-time customers: **7,713**
- Repeat customers: **3,894**
- Repeat customer rate: **33.55%**

---

## ⭐ Rating Analysis

| Rating | Orders |
|---:|---:|
| 1 Star | 177 |
| 2 Stars | 82 |
| 3 Stars | 144 |
| 4 Stars | 360 |
| 5 Stars | 1,728 |

Approximately **69.4% of rated orders received 5 stars**.

---

## ❌ Cancellation & Rejection Analysis

| Reason | Orders |
|---|---:|
| Cancelled by Customer | 89 |
| Cancelled by Zomato | 81 |
| Merchant Device Issue | 12 |
| Kitchen is Full | 3 |
| Items Out of Stock | 1 |

---

## 📊 Power BI Dashboard

The interactive dashboard (`food_delivery.pbix`) includes:

- Total Orders, Total Revenue, Average Order Value
- Unique Customers, Delivery Success Rate, Repeat Customer Rate
- Order Value by Order Status
- Kitchen Prep Time vs Rider Wait
- Rider Wait by Order Readiness
- Customer Rating Distribution

**Filters:** Order Date, Order Status, Restaurant

---

## 🔄 Project Workflow

```text
Raw Dataset
   ↓
Data Understanding
   ↓
Data Cleaning
   ↓
Feature Engineering
   ↓
Exploratory Data Analysis
   ↓
Customer Analysis
   ↓
Operational Analysis
   ↓
Rating & Cancellation Analysis
   ↓
Power BI Dashboard
   ↓
Business Insights
```

---

## 📁 Repository Structure

```
Food-Delivery-Analytics/
├── README.md
├── food_delivery.csv               # dataset
├── food_delivery_analysis.ipynb    # Python analysis (Pandas, NumPy, Matplotlib)
├── food_delivery.pbix              # Power BI dashboard
└── Dashboard.png                   # dashboard screenshot
```

To view the dashboard, download `food_delivery.pbix` and open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).

---

## 💼 Skills Demonstrated

Python · Pandas · NumPy · Matplotlib · Excel · Power BI · DAX · Power Query · Data Cleaning · EDA · Feature Engineering · Customer Analytics · Operational Analytics · Data Visualization · Business Intelligence

---

## 👩‍💻 Author

**Guduri Nikhitha**
Data Analyst | Python | SQL | Excel | Power BI
[LinkedIn](https://www.linkedin.com/in/guduri-nikhitha-923947245) | [GitHub](https://github.com/Nikhitha458500)
