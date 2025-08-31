# 📈 Stock Sentiment Analysis with FinBERT  

This project explores the relationship between **financial news sentiment** and **Amazon stock prices (AMZN)** over the past year.  
It demonstrates how **NLP models** like FinBERT can be used for financial forecasting and insights.  

---

## 🚀 Features  
- Pulled **Amazon stock close prices** using `yfinance` for the last 1 year.  
- Collected **weekly Google News RSS feeds** for AMZN-related financial news.  
- Applied **FinBERT sentiment analysis** to score each headline (positive, negative, neutral).  
- Visualized **sentiment scores vs. stock price trends**, observing correlations in peaks and troughs.  

---

## 🛠️ Tech Stack  
- **Python**  
- **yfinance** – Stock price data  
- **feedparser** – Google RSS news feed  
- **pandas / matplotlib** – Data handling & visualization  
- **FinBERT** – NLP model for sentiment classification  

---

## 📊 Results  
- Found a **correlation between sentiment and major stock movements** (peaks/troughs).  
- Model struggled with **smaller fluctuations**, showing limits of sentiment-only forecasting.  
- Demonstrates potential of **NLP + finance** for decision support systems.  
