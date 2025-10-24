# 🤖 Binance Futures Trading Bot

A **CLI-based automated trading bot** for **Binance USDT-M Futures**, supporting multiple order types, advanced trading strategies, and reliable logging.  
Built for **Python 3.10+**, this bot provides both **manual and algorithmic control** of futures trading operations.

---

## 🚀 Features

### 🧩 Core Orders
- **Market Orders** — Instant execution at the current market price  
- **Limit Orders** — Execute at your chosen price level (supports time-in-force options)

### 💡 Advanced Orders
- **Stop-Limit Orders** — Triggered execution at a specific stop price  
- **OCO (One Cancels Other)** — Combined take-profit and stop-loss order  
- **TWAP (Time-Weighted Average Price)** — Smart execution for large trades over time  
- **Grid Trading** — Automated buy-low/sell-high within defined price ranges

### ⚙️ Validation & Logging
- **Input Validation** — Ensures valid symbol, side, quantity, and price  
- **Exchange Compliance** — Adjusts orders automatically to Binance lot/tick precision  
- **Structured Logging** — Detailed timestamps and error tracking (`bot.log`)  
- **Exception Handling** — Graceful recovery and cleanup on runtime errors  

---

## 🧱 Project Structure
```
binance-bot/
│
├── bot.py                  # Main entry point
├── requirements.txt        # Dependencies
├── .env.example            # Example environment file
│
├── src/
│   ├── config.py           # Binance API setup
│   ├── validator.py        # Input & rule validation
│   ├── logger.py           # Logging utility
│   ├── limit_orders.py     # Limit order handler
│   ├── market_orders.py    # Market order handler
│   └── advanced/
│       ├── stop_limit.py
│       ├── oco.py
│       ├── twap.py
│       └── grid_orders.py
│
└── PROJECT_SUMMARY.md
```

---

## 🧩 Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://Chhavidabla/Binance_bot.git
cd Binance-bot
```

### 2️⃣ Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows
```

### 3️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Configure environment variables
Rename `.env.example` to `.env` and add your Binance API credentials:
```
BINANCE_API_KEY=your_api_key
BINANCE_SECRET_KEY=your_secret_key
```

---

## ▶️ Usage
Run the bot interactively via CLI:
```bash
python bot.py
```

### Example commands:
- Place market order  
- Create limit order  
- Execute OCO (take-profit + stop-loss)  
- Start TWAP execution  

All logs are saved to `bot.log`.

---

## 🧠 Requirements
- Python 3.10 or later  
- Binance Futures account with enabled API keys  
- Network access to Binance API  

---

## 📄 License
This project is licensed under the **MIT License** — feel free to use, modify, and distribute.

---

## 🌟 Acknowledgements
- [Binance API Python Docs](https://github.com/binance/binance-connector-python)
- Community open-source developers and traders
