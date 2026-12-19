# EA Wealth – MetaTrader 5 Expert Advisor (v3.15)

EA Wealth is an Expert Advisor (trading bot) for **MetaTrader 5**, written in **MQL5**.
This repository showcases the project. It is built "alerts first": by default it only sends signals and alerts, and it places
trades only when you turn automatic trading on yourself.

> **Disclaimer:** This project is for educational and research use only. It is not
> financial advice, and no trading system guarantees profit. Always test on a
> **demo account** first. You are fully responsible for any use on a live account.

## Features

**Signal logic**
- Multi-timeframe trend alignment with EMAs (9 / 21 / 50 / 200) across M15, H1, H4, D1 and W1
- Price-channel "cloud" and a setup-candle confirmation (with an optional strong-breakout exception)
- ADX trend-strength filter and a main RSI filter for direction
- Market regime filter (ADX slope and Bollinger Band width) to skip flat, choppy markets
- Optional Smart Money Concepts filter: market structure, order blocks, fair value gaps and liquidity sweeps
- Optional machine-learning filter: an ONNX model (`model.onnx`) that scores each signal
- Optional sentiment filter read from a CSV file
- Buy-only, sell-only or both directions; optional scalping mode

**Risk management**
- Fixed lot or risk-percent position sizing
- ATR-based stop loss, two take-profit levels (TP1 / TP2 by risk-reward), optional split into two trades
- Break-even after TP1 and trailing stop (ATR, Parabolic SAR or swing)
- Circuit breaker after consecutive losses
- Daily and weekly loss limits, equity-peak drawdown protection
- Maximum spread check, max trades per day, one trade at a time, close before the weekend

**News and sessions**
- Economic calendar filter using MetaTrader 5's built-in calendar (blocks trading around high-impact news)
- Optional manual news list from a CSV file
- Optional London / New York session filter with automatic daylight-saving handling

**Reporting**
- On-chart dashboard
- CSV trade log, daily and weekly reports, push and pop-up alerts
- Custom `OnTester` score for the Strategy Tester optimizer

## Screenshots

The project started as a TradingView indicator. This is the first version, with the
multi-timeframe trend table, the confidence / quality / decision panel, the EA Wealth
status panel (in Arabic) and recent performance:

<img src="tradingview.png" alt="EA Wealth TradingView indicator" width="350">

## About the source code

The full source code (the MQL5 Expert Advisor and the original TradingView indicator it
grew out of) is **private**, because the strategy is still in a live forward test.
A demo, a walkthrough of the code, or access for a specific project is available on request
through GitHub Issues or by contacting me.

## Tech stack

MQL5 · MetaTrader 5 · Pine Script (TradingView) · ONNX (optional ML filter, trained in Python)

## Status

Version 3.15. Checked with walk-forward testing and running in a forward test on a demo account. Feedback and questions are welcome through GitHub Issues.
