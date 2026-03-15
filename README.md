# Trader Behavior vs. Market Sentiment Analysis 📊

**Position:** Junior Data Scientist
**Company:** Primetrade.ai 

## 🎯 Project Overview
This project explores the relationship between trader performance and market sentiment to uncover hidden patterns and deliver insights that can drive smarter trading strategies. By merging daily market sentiment indicators with granular, individual trade executions, this analysis evaluates how emotional market extremes (Fear vs. Greed) impact trader profitability, position sizing, and overall win rates.

## 🗄️ Datasets Used
You will find the following datasets utilized in this analysis:
**Bitcoin Market Sentiment Dataset:** Daily classifications of market emotion (e.g., Fear, Extreme Greed).
**Historical Trader Data from Hyperliquid:** Transaction-level data including execution price, position size, side, and closed PnL.
**sentiment_performance_summary.csv:** A generated output file containing the aggregated performance metrics across different market sentiments.

## ⚙️ Methodology
1. **Data Preprocessing:** Standardized datetime formats across both datasets to ensure accurate daily alignment.
2. **Data Merging:** Executed a left merge to attach the overarching daily market sentiment to every individual closed trade.
3. **Metric Calculation:** Filtered for closed, realized positions to calculate Win Rate, Average Profit/Loss, Total Cumulative PnL, and Average Position Size (USD) for each sentiment classification.
4. **Visualization:** Generated comparative bar charts and line graphs to visually identify performance anomalies and trends.

## 💡 Key Findings & Insights
Through comprehensive data analysis, several counter-intuitive behavioral patterns emerged:

* **High Efficiency in "Extreme Greed":** Traders achieved their highest Win Rate (**89.17%**) and highest Average Profit per trade (**$130.21**) during maximum market euphoria. Interestingly, traders exercised caution here, utilizing the smallest average position sizes (~$2,779 USD).
* **Maximum Cumulative Profit in "Fear":** The standard "Fear" phase saw the highest volume of trading activity (29,808 trades). Traders confidently deployed larger capital here (average position size of **$8,041 USD**), maintaining a strong win rate (87.29%) and yielding the highest total cumulative profit of over **$3.35 million**.
* **Underperformance in "Extreme Fear":** During peak market panic, traders performed at their worst. This phase saw the lowest trade volume, the lowest Average Profit (**$71.03**), and the lowest Win Rate (**76.22%**). 

## 🚀 Strategic Recommendations
To drive smarter trading strategies based on these insights:
1. **Capitalize on Fear:** Discretionary traders and automated algorithms should heavily utilize "Fear" phases for larger capital deployment, as the data confirms "buying the dip" is highly lucrative. 
2. **Precision in Greed:** "Extreme Greed" should be traded with strict risk management. Smaller position sizes result in highly probable momentum wins.
3. **Avoid the Panic:** Trading frequency and capital allocation should be minimized during "Extreme Fear," as market unpredictability significantly degrades trader win rates.

## 🛠️ How to Run This Project
1. Clone this repository to your local machine.
2. Ensure `fear_greed_index.csv` and `historical_data.csv` are in the root directory.
3. Open `Trader_Behavior_Analysis.ipynb` using Jupyter Notebook or Google Colab.
4. Run all cells to replicate the data merging, metric calculation, and visualizations.
