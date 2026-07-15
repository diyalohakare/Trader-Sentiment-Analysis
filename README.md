# 📊 Trader Behavior vs Market Sentiment Analysis

## 📌 Objective

This project explores the relationship between Bitcoin market sentiment and trader performance using the Bitcoin Fear & Greed Index and Hyperliquid Historical Trader Data.

The goal is to identify how different market sentiment conditions (Fear, Greed, Extreme Fear, Extreme Greed, Neutral) influence trading profitability, trading volume, and trader behavior.

---

## 📂 Datasets

### 1. Historical Trader Data
Contains:
- Account
- Coin
- Execution Price
- Size USD
- Side (BUY/SELL)
- Closed PnL
- Timestamp
- Fee
- Trade ID

### 2. Bitcoin Fear & Greed Index
Contains:
- Date
- Market Sentiment Classification
- Fear & Greed Value

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📈 Project Workflow

1. Data Loading
2. Data Cleaning
3. Date Conversion
4. Data Merging
5. Exploratory Data Analysis (EDA)
6. Data Visualization
7. Insights
8. Conclusion

---

## 📊 Key Findings

- Fear recorded the highest number of trades.
- Extreme Greed achieved the highest average profit per trade.
- Fear generated the highest total profit because of increased trading activity.
- Trading volume peaked during Fear periods.
- Coin **@107** produced the highest overall profit.
- Market sentiment showed a clear relationship with trader profitability.

---

## 📁 Project Structure

```
Trader_Sentiment_Analysis/
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── analysis.ipynb
├── README.md
└── requirements.txt
```

---

## 👩‍💻 Author

**Diya Lohakare**
