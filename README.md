# Trading Signals Telegram Bot

A Telegram bot that delivers stock-market signals on demand: retail-sentiment rankings, momentum screens, analyst-based value screens, and a full implied-volatility analysis for any ticker the user types in chat.

## Overview

The bot (`signals_telegram_bot.py`) is built on `python-telegram-bot` and exposes an inline-button menu. From a single `/start` command the user can pull three kinds of screens or simply send a ticker symbol to receive an options-volatility recommendation. The goal is to compress several data sources (Reddit sentiment, EODHD screeners, Yahoo Finance option chains) into one chat interface.

## Features

**Retail sentiment rankings.** On startup the bot pulls the ApeWisdom API (`apewisdom.io`) and formats the top 20 most-mentioned tickers across Reddit, including mentions, upvotes, and 24-hour rank/mention changes. The table can be pushed to a chat on a schedule via the Telegram `JobQueue`.

**5-day momentum screen.** Uses the EODHD stock-market screener with filters for mid-cap names ($5B–$25B market cap) on NASDAQ/NYSE that have returned more than 10% over the last 5 days.

**Undervalued stocks screen.** Same market-cap and exchange filters, but sorted by the EODHD `wallstreet_lo` signal — names trading below Wall Street analyst targets.

**Implied-volatility recommendation engine.** When a user sends a raw ticker, the bot runs `compute_recommendation_yf`, which:

1. Downloads the option chain and price history from Yahoo Finance.
2. Estimates 30-day realized volatility with the **Yang–Zhang estimator** (an OHLC-based estimator that is more efficient than close-to-close volatility).
3. Builds an **IV term structure** by interpolating ATM implied vols across expirations with `scipy.interpolate.interp1d`.
4. Computes three trade filters:
   - `avg_volume` — 30-day average volume ≥ 1.5M shares (liquidity),
   - `iv30/rv30` — 30-day implied vol at least 1.25× realized vol (options richly priced),
   - `ts_slope_0_45` — term-structure slope from the front expiration to 45 DTE ≤ −0.00406 (front-end IV elevated, i.e. backwardation typical before earnings).
5. Reports the ATM straddle-implied **expected move** and classifies the setup as *Recommended / Consider / Avoid* depending on how many filters pass.

## Design

The bot is organized in three layers:

- **Data layer** — thin functions around each external API: ApeWisdom (requests), EODHD (`eodhd.APIClient` screener), and Yahoo Finance (`yfinance`).
- **Analytics layer** — pure functions with no Telegram dependencies: `yang_zhang()` for realized vol, `build_term_structure()` for the IV curve, and `compute_recommendation_yf()` which combines them into a signal dictionary.
- **Bot layer** — async handlers (`start`, `stop`, `button_callback`, `on_ticker_message`) registered on an `ApplicationBuilder` app. Inline keyboard buttons route to the screeners; any free-text message is treated as a ticker and routed to the IV engine. `format_recommendation_msg()` renders the signal dictionary into a human-readable Telegram message.

Keeping the analytics layer separate from the handlers means the same signal logic could be reused in a CLI tool or dashboard without changes.

## Tech stack

Python, `python-telegram-bot` (async API, v20+), `yfinance`, `eodhd`, `pandas`, `numpy`, `scipy`, `requests`.

## Setup

1. Install dependencies:
   ```bash
   pip install python-telegram-bot yfinance eodhd pandas numpy scipy requests
   ```
2. Create a bot with [@BotFather](https://t.me/BotFather) and copy the token.
3. Get an [EODHD](https://eodhd.com/) API key (required for the momentum and undervalued screens).
4. Replace the placeholders at the top of `signals_telegram_bot.py`:
   ```python
   TOKEN = "YOUR_TELEGRAM_BOT_TOKEN"
   BOT_USERNAME = "@your_bot_username"
   EOD_API_TOKEN = "YOUR_EODHD_KEY"
   ```
5. Run the bot:
   ```bash
   python signals_telegram_bot.py
   ```

## Usage

- `/start` — show the button menu (momentum / undervalued / implied volatility).
- Send any ticker (e.g. `AAPL`) — get the IV/RV analysis, term-structure slope, expected move, and a recommendation.
- `/stop` — stop the bot for that chat.

## Disclaimer

This bot is an educational/research tool. Its output is not financial advice; signals are based on heuristic thresholds and delayed public data.
