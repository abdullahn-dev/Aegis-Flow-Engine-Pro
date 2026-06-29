# 🛡️ Aegis Flow Engine Pro (MTF)

An institutional-grade **Multi-Timeframe (MTF) Order-Flow Engine** engineered in **Pine Script v6** for TradingView. This script integrates Smart Money Concepts (SMC) and Inner Circle Trader (ICT) methodologies to identify high-probability institutional displacement zones and execute algorithmic trade setups.

## 🌟 Core Algorithmic Mechanics

* **Institutional Displacement Filter:** Uses an automated ATR-driven filter ($1.5\times \text{ATR}$) to isolate institutional Fair Value Gaps (FVG) and Order Blocks (OB), eliminating retail market noise.
* **Multi-Timeframe Bias Engine:** Dynamically fetches market structures (MSB) and EMA trends across 7 distinct timeframes (1H to 1M) to establish an absolute institutional trend alignment.
* **Execution Trigger (CRT / Turtle Soup):** Implements dynamic liquidity sweep tracking (Swing Low/High sweeps) to trigger precision entries with minimal drawdown.
* **Automated Risk Management:** Computes dynamic stop losses beyond structural wicks with a strict mathematical $1:2$ and $1:3$ Risk-to-Reward ratio matrix.
* **Discord Integration:** Embedded JSON webhooks allow automated real-time alert forwarding directly to institutional Discord channels/trade-logs.

## 🛠️ Built With
* **Language:** Pine Script v6
* **Platform:** TradingView
* **Frameworks:** Smart Money Concepts (SMC), Price Action, Risk Matrix Arrays

## 📊 Technical Architecture
The engine runs on 4 primary structural components configured entirely in a single memory-optimized production thread:
1. **Trend Matrices:** Multi-Timeframe Contiguous Array Loop mapping.
2. **Dynamic Overlays:** Real-time generation of active order blocks (`box.new()`) tracking mitigation and invalidation states.
3. **Real-time HUD:** An on-screen Heads-Up-Display table mapping active bias configurations across higher timeframes at a single glance.
