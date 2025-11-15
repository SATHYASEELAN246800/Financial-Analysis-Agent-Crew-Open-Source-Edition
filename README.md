
---

# 📊 **Financial Analysis Agent Crew — Open-Source Edition**

### **AI-Powered Multi-Agent Financial Intelligence Platform (Base44 + HuggingFace + Free APIs)**

🔗 **Live Demo:** [https://alpha-invest-ai-ce40905b.base44.app](https://alpha-invest-ai-ce40905b.base44.app)
🔗 **Workspace (Base44 Editor):** [https://app.base44.com/apps/690a0d7b3fb3d9e1ce40905b/editor/preview/Dashboard](https://app.base44.com/apps/690a0d7b3fb3d9e1ce40905b/editor/preview/Dashboard)

---

## 🚀 **Overview**

**Financial Analysis Agent Crew** is a **next-generation multi-agent financial intelligence system** built using **Base44**, **free HuggingFace models**, **free APIs**, and **zero paid services**.

This system simulates a **full AI financial research team** capable of:

* Collecting market data
* Computing KPIs
* Performing sentiment analysis
* Forecasting prices
* Generating PDF reports
* Providing chat-based financial insights
* Building portfolios
* Comparing stocks
* Producing voice reports
* Operating fully free, end-to-end

The UI follows a **premium, luxury design** with gradient backgrounds, glassmorphism, animations, and a dashboard-driven layout.

---

## 🧠 **Multi-Agent Architecture**

### 🔹 1. **Market Researcher Agent**

* Scrapes headlines (Yahoo/Google Finance)
* Runs sentiment analysis using FinBERT-style models
* Extracts key entities using NER
* Generates structured news insights

### 🔹 2. **Data Analyst Agent**

* Computes all major financial indicators:

  * RSI
  * MACD
  * SMA/EMA
  * Beta
  * Volatility
  * Trend Score
  * Sharpe Ratio
  * Anomaly Detection (Isolation Forest)
* Peer comparisons (AAPL vs MSFT)

### 🔹 3. **Predictive Insight Agent**

* Price forecasting using statistical models
* 7-day & 30-day future predictions
* Confidence band generation

### 🔹 4. **Sentiment Analyzer Agent**

* Detects bullish/bearish signals
* Classifies sentiment intensity
* Maps news mood to market movement

### 🔹 5. **Report Generator Agent**

* Generates:

  * Executive summary
  * Buy/Sell/Hold recommendations
  * Risk analysis
  * Competitor comparison
* Creates exportable PDF reports

### 🔹 6. **AI Chat Analyst**

* Vector-powered Q&A
* Uses embeddings for document memory
* Answers financial questions naturally

### 🔹 7. **Voice Report Agent**

* Converts reports to speech
* Uses free VITS model (HuggingFace)

---

## 🌟 **Innovative Features**

| Innovation                      | Description                                       |
| ------------------------------- | ------------------------------------------------- |
| **Contradiction Detector**      | Checks sentiment vs price movement                |
| **Crisis Prediction Heatmap**   | Displays volatility & negative sentiment spikes   |
| **Explain Like Warren Buffett** | Converts indicators into simple English           |
| **Emotion-to-Market Mapper**    | Maps fear/greed to volatility                     |
| **Knowledge Graph**             | Displays company–product–competitor relationships |
| **If You Invested ₹10,000…**    | Computes hypothetical returns                     |
| **Auto-Portfolio Generator**    | Conservative, Balanced & Aggressive options       |

---

## 🎨 **Luxury UI Highlights**

* Gradient background (purple/blue/pink)
* Glassmorphism cards
* Animated charts
* Responsive grid layout
* Modern typography (Inter/Poppins)
* Dark mode + light mode
* Sidebar navigation with icons
* Real-time loading animations
* Multi-currency support (USD, INR, EUR)

---

## 💱 **Multi-Currency Conversion**

The app supports:

* 🇺🇸 USD
* 🇮🇳 INR
* 🇪🇺 EUR

All prices convert instantly across:

* Dashboard
* Stock analysis
* Comparison
* Reports
* Portfolio

---

## 📁 **Project Folder Structure**

```
/financial_agent_crew
│
├── agents/
│   ├── researcher.py
│   ├── analyst.py
│   ├── predictor.py
│   ├── writer.py
│   ├── chatbot.py
│   └── tts.py
│
├── services/
│   ├── scraper.py
│   ├── sentiment.py
│   ├── kpis.py
│   ├── forecasting.py
│   ├── reporting.py
│   └── embeddings.py
│
├── ui/
│   ├── dashboard.py
│   ├── components.py
│   └── themes.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
├── utils/
├── main.py
├── requirements.txt
├── README.md
└── space_config.yaml
```

---

## 🧩 **Tech Stack**

### 🖥 Frontend (Base44)

* React + TypeScript
* Tailwind-based styling
* Animated cards and charts
* Error boundaries
* Responsive UI

### ⚙️ Backend (Base44 Entities + Logic)

* Stock data fetchers
* Agent pipelines
* Multi-step AI reasoning
* Chat memory
* PDF generator

### 🤖 AI / ML

* HuggingFace models:

  * FinBERT
  * Mistral / Llama / Qwen
  * MiniLM embeddings
  * VITS TTS
* scikit-learn (Indicators + Isolation Forest)
* Prophet/ARIMA (Forecasting)

### 📈 APIs

* yFinance (free)
* Web scraping (free HTML parsing)

---

## ▶️ **Features by Page**

### 🔹 Dashboard

* Market overview
* Top stocks
* Recent analyses
* Quick insights
* KPI cards

### 🔹 Stock Analysis Page

* Real-time stock data
* Multi-agent breakdown
* Sentiment charts
* News extraction
* Technical indicators

### 🔹 Predictions Page

* 30-day forecast
* Confidence bands
* Trend scoring

### 🔹 Compare Page

* Compare 2 stocks
* Radar charts
* KPI differences

### 🔹 AI Chat Page

* Ask questions like:

  * “Why is Tesla volatile today?”
  * “Explain RSI in simple terms”
* Memory-powered answers

### 🔹 Portfolio Builder Page

* Three automatically generated portfolios:

  * Conservative
  * Balanced
  * Aggressive

### 🔹 Reports Page

* Buy/Sell/Hold recommendation
* Executive summary
* Export as PDF

---

## 🚀 **Deployment**

This project is deployed using **Base44 Hosting**, with:

* Automatic CI/CD
* Zero manual deployment steps
* Automatic scaling
* Built-in AI integration

🔗 **Live App:**
[https://alpha-invest-ai-ce40905b.base44.app](https://alpha-invest-ai-ce40905b.base44.app)

---

## 🛠️ **How to Contribute**

1. **Fork** the repository
2. Create a new branch:

   ```bash
   git checkout -b feature-name
   ```
3. Commit your updates
4. Submit a **pull request**

---

## 📜 **License**

This project is released under the **MIT License**.
You may freely use, modify, distribute, and deploy it.

---

## ❤️ **Credits**

Built by **Sathya Seelan** using:
**Base44**, **HuggingFace**, **Open-Source AI**, and **Free APIs**.

---

Just tell me!
