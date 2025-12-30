# 📊 Trader Behavior Insights  
### *Understanding Market Sentiment & Trading Performance*

---

<p align="center">
  <b>Junior Data Scientist Assignment</b><br/>
  Behavioral Analysis • Market Sentiment • Crypto Trading Intelligence
</p>

---

## 🚀 Overview

This project explores how **market sentiment** influences **trader behavior and performance** in the crypto market.  
By combining the **Bitcoin Fear & Greed Index** with **historical trader data from Hyperliquid**, the analysis uncovers behavioral patterns that can inform smarter trading and risk management strategies.

The goal is not just to analyze historical data, but to **translate trader behavior into actionable insights**.

---

## 📁 Datasets

### 🟡 Bitcoin Fear & Greed Index
- **Source:** Alternative.me  
- **Granularity:** Daily  
- **Description:** Captures overall market psychology using sentiment categories  
- **Key Fields:**  
  - `date`  
  - `classification` (Extreme Fear → Extreme Greed)  
  - `value`

### 🔵 Hyperliquid Historical Trader Data
- **Granularity:** Trade-level  
- **Description:** Detailed execution and performance data for individual traders  
- **Key Fields:**  
  - `Account`  
  - `Coin`  
  - `Timestamp`  
  - `Side`  
  - `Size USD`  
  - `Closed PnL`  
  - `Trade ID`

---

## 🧠 Methodology

### 🔹 Data Preparation
- Normalized timestamps and converted all activity to **daily granularity**
- Filtered trades to focus on **BTC-related activity**
- Removed incomplete or invalid records
- Aggregated trades **per trader per day**

### 🔹 Feature Engineering
For each `(Account, trade_date)` combination, the following metrics were computed:

- **Performance Metrics**
  - Daily PnL
  - Average PnL per trade
  - Win rate

- **Behavioral Metrics**
  - Trade count
  - Average trade size (USD)
  - Total traded volume (USD)

### 🔹 Data Integration
- Merged trader metrics with market sentiment using date alignment
- Trading days without sentiment data were excluded to avoid assumptions

---

## 📊 Analysis & Visualizations

The analysis focuses on answering key questions such as:

- How does trader performance vary across Fear and Greed regimes?
- Do traders become more aggressive during Greed?
- Does higher activity translate to higher win rates?
- How does position sizing change with sentiment?

Visualizations include:
- Average Daily PnL vs Market Sentiment
- Win Rate vs Market Sentiment
- Trading Frequency vs Market Sentiment
- Average Trade Size vs Market Sentiment

---

## 💡 Key Insights

- Trader behavior and performance are strongly influenced by market sentiment.
- **Fear and Extreme Fear** periods show reduced trading frequency but larger average trade sizes, suggesting selective, conviction-driven trades.
- **Greed and Extreme Greed** periods exhibit increased trading activity, reflecting aggressive participation.
- Higher profitability during Greed phases appears driven more by **position sizing** than improved accuracy.
- Sentiment-aware risk management strategies can help improve consistency and reduce downside exposure.

---

## 🏆 Top Traders Analysis

The project also identifies top-performing traders based on cumulative daily PnL, demonstrating the ability to drill down from **macro sentiment trends** to **individual trader behavior**.

---

## 🗂️ Project Structure

```text
trader-behavior-insights/
│
├── data/
│   ├── raw/
│   │   ├── historical_data.csv
│   │   └── fear_greed_index.csv
│   └── processed/
│
├── notebooks/
│   └── 01_trader_sentiment_analysis.ipynb
│
├── outputs/
▶️ How to Run

Clone the repository

Install dependencies:

pip install -r requirements.txt


Open the notebook:

notebooks/01_trader_sentiment_analysis.ipynb


Run all cells sequentially

🧾 Conclusion

This project demonstrates that market sentiment is a powerful contextual signal in understanding trader behavior.
By combining behavioral metrics with sentiment data, trading platforms and analysts can design more adaptive, risk-aware strategies that improve decision-making in volatile crypto markets.

👤 Author

Donald Ritch Babu
Final-Year Software Engineering Student
Aspiring Data Scientist & AI Engineer