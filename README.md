# 📊 FinsageAI — Global Financial Intelligence Platform

A professional multi-asset financial analysis dashboard built with Streamlit.

**Repo:** https://github.com/basantpradhan454-a11y/finsage-features

## ✨ Features
- 🌍 **Global Stocks** — NSE India, US, UK, Germany, Japan
- ₿ **Cryptocurrencies** — BTC, ETH, SOL, BNB and more
- 🎭 **Meme Coins** — DOGE, SHIB, PEPE, FLOKI and more
- 📊 **Unified Risk Matrix** (1–10 score)
- 🔴 **Live price ticker bar**
- 📥 **Download full analysis report**
- 🤖 **AI Assistant** — Groq LLaMA 3.3 powered insights
- 📈 **Advanced Charts** — TradingView integration
- 🔍 **Screener & Backtester**
- 📋 **Options Calculator**
- 🏛️ **Institutional Reports**
- 🌐 **Multi-language Support** (English, Hindi, Tamil, Telugu, Bengali, Punjabi, Gujarati)

## 🚀 Deploy on Streamlit Cloud

1. Go to [share.streamlit.io](https://share.streamlit.io)
2. Sign in with GitHub
3. Click **New app**
4. Select:
   - **Repository:** `basantpradhan454-a11y/finsage-features`
   - **Branch:** `main`
   - **Main file path:** `app.py`
5. Click **Advanced settings** → add secrets (see `.streamlit/secrets.toml.template`)
6. Click **Deploy**

## 🔑 Secrets (Streamlit Cloud → Settings → Secrets)

```toml
GROQ_API_KEY = "your-groq-api-key"
GEMINI_API_KEY = "your-gemini-api-key"
GOOGLE_API_KEY = "your-google-api-key"
GOOGLE_CLIENT_ID = "your-google-client-id"
GOOGLE_CLIENT_SECRET = "your-google-client-secret"
```

## Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## APIs Used (100% FREE)
- **yfinance** — Yahoo Finance (no key needed)
- **CoinGecko** — Free public API (no key needed)

## Disclaimer
Educational purposes only. Not financial advice. Not SEBI-registered.
