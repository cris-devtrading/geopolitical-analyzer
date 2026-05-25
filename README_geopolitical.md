# 🌍 Geopolitical Market Impact Analyzer

> Real-time geopolitical event analysis engine with scenario-based market impact modeling across key financial assets.

![Dashboard Preview](preview.png)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?style=flat-square&logo=vercel)](https://geopolitical-radar.vercel.app)
[![Built by QuantEdge](https://img.shields.io/badge/Built%20by-QuantEdge%20Solutions-red?style=flat-square)](https://github.com/cris-devtrading)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

---

## 🎯 What It Does

This tool monitors geopolitical conflict zones in real time and models the expected market impact across key financial assets under multiple scenarios — giving traders, ALyCs, brokers, and family offices a structured framework to anticipate market moves before they happen.

**Currently tracking:** US · Israel · Iran conflict — May 2026

---

## ⚡ Key Features

- **🔴 Live Alert Banner** — Breaking news ticker with real-time geopolitical updates
- **📊 Scenario Probability Engine** — 3 weighted scenarios (Deal / Partial / Collapse) with dynamic probabilities
- **📈 Asset Impact Matrix** — 8 key assets mapped per scenario: Oil, Gold, S&P 500, Airlines, Defense, Shipping, USD, EM Markets
- **📉 S&P 500 Deep Analysis** — 4 price targets per scenario with % upside/downside
- **📰 News Feed** — Live news scored by market impact (Critical / High / Medium / Low)
- **📊 Fear & Volatility Indicators** — VIX, WTI, Brent, Gold with real-time data
- **🌍 Tension Meter** — Per-country conflict tension % with visual indicator

---

## 🛠️ Tech Stack

```
Frontend    →  Vanilla HTML · CSS · JavaScript (Canvas API)
Charting    →  Custom Canvas rendering (no dependencies)
Data        →  Live news feeds + AI-scored market impact
Deploy      →  Vercel (serverless, global CDN)
AI Layer    →  Claude API (Anthropic) for news impact scoring
```

---

## 📁 Project Structure

```
geopolitical-analyzer/
├── index.html          # Main dashboard (single-file, zero dependencies)
├── README.md           # This file
├── preview.png         # Dashboard screenshot
└── LICENSE             # MIT
```

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/cris-devtrading/geopolitical-analyzer.git

# Open locally — no install needed
cd geopolitical-analyzer
open index.html

# Or deploy to Vercel in one command
npx vercel --prod
```

---

## 📊 Scenario Engine — How It Works

The analyzer models 3 geopolitical outcome scenarios, each with:

- **Probability weight** (updated based on news flow)
- **Asset-specific directional bias** (Bullish / Bearish / Neutral)
- **Expected move range** (% estimate per asset class)
- **Narrative driver** (the fundamental reason behind each move)

### Current Scenario: US-Israel-Iran Deal (May 2026)

| Scenario | Probability | S&P 500 | WTI Oil | Gold |
|---|---|---|---|---|
| 🟢 Deal Signed | 55% | +4% to +8% | -8% to -15% | -3% to -6% |
| 🟡 Partial Deal | 30% | +1% to +3% | -3% to -5% | -1% to -2% |
| 🔴 Collapse | 15% | -4% to -8% | +10% to +20% | +3% to +6% |

---

## 💼 Use Cases

- **ALyCs & Brokers** → Brief clients on geopolitical risk before market open
- **Family Offices** → Scenario-based portfolio stress testing
- **Prop Trading Desks** → Pre-event positioning framework
- **Hedge Funds** → Rapid geopolitical impact quantification
- **Fintech Startups** → Embeddable market intelligence widget

---

## 🔌 Integration Options

```python
# Example: Claude API for automated news impact scoring
import anthropic

client = anthropic.Anthropic(api_key="YOUR_API_KEY")

def score_news_impact(headline: str, asset: str) -> dict:
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=500,
        messages=[{
            "role": "user",
            "content": f"""
            Analyze this geopolitical headline and score its market impact on {asset}.
            Headline: {headline}
            
            Return JSON with:
            - direction: bullish/bearish/neutral
            - magnitude: low/medium/high/critical
            - expected_move_pct: estimated % range
            - reasoning: one sentence
            """
        }]
    )
    return response.content[0].text

# Example usage
impact = score_news_impact(
    headline="US-Iran deal signed, Strait of Hormuz reopening",
    asset="WTI Crude Oil"
)
print(impact)
# → {"direction": "bearish", "magnitude": "high", "expected_move_pct": "-8% to -15%", ...}
```

---

## 📈 Live Projects by QuantEdge Solutions

| Project | Description | Live |
|---|---|---|
| **Geopolitical Analyzer** | This repo | [geopolitical-radar.vercel.app](https://geopolitical-radar.vercel.app) |
| **CCL Radar v2** | Real-time CCL gap monitor for Argentine ADRs | [ccl-radar.vercel.app](https://ccl-radar.vercel.app) |
| **OptionsGuru** | Black-Scholes + Greeks + AI chat | [option-guru.vercel.app](https://option-guru.vercel.app) |
| **BotSignal Latam** | Algo trading signal platform | [botsignal.vercel.app](https://botsignal.vercel.app) |
| **Macro Radar v2** | Argentine macro dashboard | [macro-radar-neon.vercel.app](https://macro-radar-neon.vercel.app) |

---

## 🤝 Custom Development

Need a custom geopolitical risk dashboard, market impact analyzer, or trading intelligence tool for your firm?

**QuantEdge Solutions** builds bespoke fintech tools for:
- ALyCs and brokers (Argentina + LATAM)
- Family offices
- Prop trading desks
- Fintech startups

📩 **quantedgelatam@gmail.com**
🔗 **[github.com/cris-devtrading](https://github.com/cris-devtrading)**
💼 **[Fiverr](https://fiverr.com/cristianchav460)** · **Upwork** (profile link)

---

## 📄 License

MIT — free to use, modify and distribute with attribution.

---

<div align="center">
  <strong>Built with 🔴 by <a href="https://github.com/cris-devtrading">QuantEdge Solutions</a></strong><br>
  <sub>San Isidro, Buenos Aires · Argentina · 2026</sub>
</div>
