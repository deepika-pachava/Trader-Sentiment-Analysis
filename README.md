# Trader Performance vs Market Sentiment Analysis

## Objective
The objective of this project is to analyze how Bitcoin market sentiment (Fear vs Greed) influences trader behavior and performance on the Hyperliquid platform. The goal is to identify patterns that can inform smarter trading strategies.

---

# Datasets

## 1. Bitcoin Market Sentiment Dataset
This dataset contains the Bitcoin Fear & Greed Index values for each day.

Columns include:
- date
- classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)
- sentiment score

## 2. Hyperliquid Historical Trader Dataset
This dataset contains trade-level information for traders on the Hyperliquid platform.

Important columns include:
- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side (Buy/Sell)
- Timestamp IST
- Closed PnL
- Fee

---

# Part A — Data Preparation

The following steps were performed during data preparation:

1. Loaded both datasets using **Pandas**
2. Checked dataset size, missing values, and structure
3. Converted timestamps into datetime format
4. Created a common **date column** for both datasets
5. Merged the trader dataset with the sentiment dataset using the date column

This allowed trader behavior to be analyzed under different market sentiment conditions.

---

# Key Metrics Created

The following metrics were calculated for analysis:

- Daily PnL per trader
- Number of trades per day
- Win rate
- Average trade size
- Long vs short ratio

These metrics help evaluate both trader performance and trading behavior.

---

# Part B — Analysis

## Performance vs Market Sentiment

Trader profit and loss distributions were compared across different sentiment categories.

Observation:
Trader performance shows **greater volatility during Greed and Fear periods**, indicating higher risk-taking behavior.

---

## Trader Behavior Changes

Trader behavior was analyzed across different sentiment conditions by examining:

- trade frequency
- position size
- long vs short bias

These metrics help understand how traders adjust their strategies depending on market sentiment.

---

## Trader Segmentation

Traders were segmented into two groups:

### High Volume Traders
Traders with trade size above the dataset median.

### Low Volume Traders
Traders with trade size below the dataset median.

Observation:
High-volume traders experience significantly larger profit and loss fluctuations.

---

# Key Insights

1. Trader performance becomes more volatile during Greed and Fear periods.
2. High-volume traders experience significantly larger profit and loss swings compared to low-volume traders.
3. Market sentiment influences trading behavior and risk-taking activity.

---

# Part C — Strategy Recommendations

## Strategy 1
During "Fear periods", traders should reduce position sizes and leverage to minimize downside risk.

## Strategy 2
During "Greed periods", traders may use momentum-based strategies but should implement strict risk management.

---

# Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab

---

# How to Run the Project

1. Clone the repository
