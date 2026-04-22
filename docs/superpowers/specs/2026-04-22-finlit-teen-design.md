# FinLit Teen — Design Spec
**Date:** 2026-04-22  
**Status:** Approved

## Overview

A free, browser-based financial literacy platform for teens and anyone who never learned about money. No ads, no data selling, no paywalls. Teaches real concepts (stocks, eventually crypto, real estate, retirement) using plain english, guided lessons, and a paper trading simulator with real market data.

Starting point: a high schooler whose principal talked about stocks but whose family doesn't invest. This tool fills that gap.

---

## Goals

- Free forever — no premium tier, no upsell
- Safe for kids — only stores email + password, no tracking, no ads
- Plain english — all stock lingo translated into teen-friendly terms
- Learn by doing — guided lessons lead directly into the simulator
- Real data — actual live stock prices via yfinance

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI (Python) |
| Frontend | React (responsive, mobile-friendly) |
| Database | PostgreSQL |
| Stock Data | yfinance (free, no API key required) |
| Auth | Email + password, JWT (7-day expiry), bcrypt hashing |
| Deployment | Docker + Portainer |

Stock quotes are fetched live from yfinance and cached in memory for 60 seconds. They are never stored in the database.

---

## Architecture

The React frontend communicates exclusively with the FastAPI backend via REST API. The backend handles all yfinance calls server-side — the browser never touches the data source directly. This allows server-side caching and keeps the frontend clean.

```
Browser (React)
     ↓ REST API
FastAPI Backend
     ↓              ↓
PostgreSQL      yfinance (live quotes, 60s cache)
```

---

## Pages & User Flow

### 1. Landing Page
- Topic tiles layout (stocks, crypto, real estate, retirement)
- Stocks tile is fully clickable
- Crypto, Real Estate, Retirement tiles are visible but grayed out with "Coming Soon" label
- Unauthenticated users can browse lessons; simulator requires login

### 2. Auth
- Signup: email + password (standard, no parent approval required)
- Login: email + password, returns JWT
- No OAuth, no social login for MVP

### 3. Stocks: Learn (Lesson Steps)
Four sequential lesson pages in plain english:
1. What is a stock?
2. How does buying and selling work?
3. What to look for before buying
4. Understanding price charts (basics only)

Each lesson page has a "Next" button to advance and a "Try the Simulator" button once all steps are complete.

### 4. Stocks: Simulator
Teen starts with **$10,000 paper cash**.

**Stock Search**
- Search by ticker (AAPL) or company name (Apple)
- Returns live price, simple chart, key stats in plain english

**Stock Detail Page**
- Current price, day change, 52-week range
- Plain-english labels (e.g. "52-week range = the highest and lowest price in the past year")
- Buy / Sell buttons

**Buy / Sell Form**
- Fields: ticker, number of shares, order type (market only for MVP)
- Contextual tip "?" buttons on every field explaining the concept
- Shows estimated total before confirming
- Validation: blocks purchase if insufficient cash; shows friendly error

**Portfolio Dashboard**
- Current holdings (ticker, shares, current value, gain/loss)
- Cash remaining
- Total portfolio value and overall gain/loss
- Transaction history (date, ticker, buy/sell, shares, price)

### 5. Contextual Tips System
Small "?" icon buttons throughout the simulator. Clicking one opens a tooltip/popover with a plain-english explanation of the concept at that point. No AI chat — static, curated tip content stored in the lessons table.

---

## Data Models

### users
| Column | Type |
|--------|------|
| id | UUID, PK |
| email | VARCHAR, unique |
| password_hash | VARCHAR |
| created_at | TIMESTAMP |

### portfolios
| Column | Type |
|--------|------|
| id | UUID, PK |
| user_id | UUID, FK → users |
| cash_balance | DECIMAL (starts at 10000.00) |
| created_at | TIMESTAMP |

### holdings
| Column | Type |
|--------|------|
| id | UUID, PK |
| user_id | UUID, FK → users |
| ticker | VARCHAR |
| shares | DECIMAL |
| avg_cost_per_share | DECIMAL |

### transactions
| Column | Type |
|--------|------|
| id | UUID, PK |
| user_id | UUID, FK → users |
| ticker | VARCHAR |
| type | ENUM (buy, sell) |
| shares | DECIMAL |
| price_per_share | DECIMAL |
| total_amount | DECIMAL |
| timestamp | TIMESTAMP |

### lessons
| Column | Type |
|--------|------|
| id | UUID, PK |
| topic | VARCHAR (stocks, crypto, real_estate, retirement) |
| step_order | INTEGER |
| title | VARCHAR |
| content | TEXT |
| tips | JSONB (array of {field, text} tip objects) |

---

## Error Handling

| Scenario | User-facing message |
|----------|-------------------|
| Market closed | "The market is closed right now — it's open Mon–Fri, 9:30am–4pm ET. Come back then to place your order." |
| Ticker not found | "We couldn't find that stock — try searching by company name (e.g. 'Apple' instead of 'AAPL')" |
| Insufficient cash | "You don't have enough paper money for this. Try buying fewer shares." |
| yfinance outage | "Stock data is temporarily unavailable — try again in a minute." |
| Auth failure | "Invalid email or password." |

---

## Privacy & Safety

- Only data stored: email and hashed password
- No ads
- No third-party analytics or trackers
- No data sold
- No purchases or payment processing

---

## MVP Scope

**In scope:**
- Stocks topic only (lessons + simulator)
- Email auth
- Real-time stock quotes via yfinance
- Paper trading ($10,000 starting cash)
- Portfolio dashboard
- Contextual tips
- Responsive/mobile-friendly UI

**Out of scope (future):**
- Crypto section
- Real estate section
- Retirement section
- Social features (leaderboards, sharing)
- Teacher/classroom mode
- Queued after-hours orders (nice-to-have, deprioritized)
