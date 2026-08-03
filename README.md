# Hi, I'm Chunyang Gao 👋

> **Quant Developer / Securities Researcher** — I build the plumbing behind systematic trading (backtesting engines, pricing models, real-time monitoring) **and** the research toolkit of traditional securities: equity & industry research, valuation, and trader journaling. Python-first, tested, and production-minded.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![numpy](https://img.shields.io/badge/numpy-013243?logo=numpy&logoColor=white)
![pytest](https://img.shields.io/badge/tests-pytest-0A8A4A?logo=pytest&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Quant](https://img.shields.io/badge/domain-quantitative%20finance-4B8BBE)
![Securities](https://img.shields.io/badge/domain-traditional%20securities-2E8B57)

🎓 B.S. Information Management & Information Systems (expected 2028)
🛠️ Python · C++ / Rust (learning) · pandas · numpy · asyncio · Docker
📈 Derivatives pricing · strategy research · risk analytics · equity research · valuation · trader discipline

## 🔧 Featured Projects

| Project | Build | What it shows | Stack |
|---------|-------|---------------|-------|
| [realtime-quote-monitor](https://github.com/chunyang666888/realtime-quote-monitor) | ![tests](https://github.com/chunyang666888/realtime-quote-monitor/actions/workflows/ci.yml/badge.svg) | Auto-watch quote monitor & rule-based alert engine (price cross / % change / volume spike / MA cross) | Python · asyncio |
| [technical-analysis-lib](https://github.com/chunyang666888/technical-analysis-lib) | ![tests](https://github.com/chunyang666888/technical-analysis-lib/actions/workflows/ci.yml/badge.svg) | 11 technical indicators (SMA/EMA/MACD/RSI/Stochastic/KDJ/Bollinger/ATR/OBV/VWAP/Williams %R) with pytest | Python · numpy |
| [stock-screener](https://github.com/chunyang666888/stock-screener) | ![tests](https://github.com/chunyang666888/stock-screener/actions/workflows/ci.yml/badge.svg) | Composable A-share factor screener: fundamental + technical filters, scoring & ranking | Python |
| [portfolio-analytics](https://github.com/chunyang666888/portfolio-analytics) | ![tests](https://github.com/chunyang666888/portfolio-analytics/actions/workflows/ci.yml/badge.svg) | Risk stats, correlation/β/VaR/CVaR, mean-variance optimizer & efficient frontier | Python · numpy |
| [quant-backtest-engine](https://github.com/chunyang666888/quant-backtest-engine) | ![tests](https://github.com/chunyang666888/quant-backtest-engine/actions/workflows/ci.yml/badge.svg) | Event-driven backtester: strategy → broker → portfolio, with Sharpe/Sortino/MaxDD | Python · numpy · pytest |
| [option-pricing-lab](https://github.com/chunyang666888/option-pricing-lab) | ![tests](https://github.com/chunyang666888/option-pricing-lab/actions/workflows/ci.yml/badge.svg) | Black-Scholes, Monte Carlo & binomial pricing + Greeks + IV calibration | Python · numpy |
| [stock-sentiment](https://github.com/chunyang666888/stock-sentiment) | ![smoke](https://github.com/chunyang666888/stock-sentiment/actions/workflows/ci.yml/badge.svg) | Dependency-free Chinese financial sentiment scorer: lexicon, aggregation, bullish/bearish signal | Python |
| [securities-research-kit](https://github.com/chunyang666888/securities-research-kit) | ![tests](https://github.com/chunyang666888/securities-research-kit/actions/workflows/ci.yml/badge.svg) | **传统证券研究工具箱**：财报指标 / 行业研究框架 / DCF·可比估值 / 投顾晨报收评生成 | Python |
| [trading-journal](https://github.com/chunyang666888/trading-journal) | ![tests](https://github.com/chunyang666888/trading-journal/actions/workflows/ci.yml/badge.svg) | **交易员日志与复盘**：盈亏统计（胜率/盈亏比/期望值）+ 失误归因 | Python |
| [option-greeks-dashboard](https://github.com/chunyang666888/option-greeks-dashboard) | ![tests](https://github.com/chunyang666888/option-greeks-dashboard/actions/workflows/ci.yml/badge.svg) | Black-Scholes 定价、全套 Greeks 与隐含波动率校准；可选 Plotly 交互仪表盘 | Python · numpy |
| [cn-market-data](https://github.com/chunyang666888/cn-market-data) | ![tests](https://github.com/chunyang666888/cn-market-data/actions/workflows/ci.yml/badge.svg) | A 股日线数据加载器：akshare（可选）+ 本地样例 CSV 离线回退 | Python |
| [quant-interview-prep](https://github.com/chunyang666888/quant-interview-prep) | ![tests](https://github.com/chunyang666888/quant-interview-prep/actions/workflows/ci.yml/badge.svg) | 量化/交易面试真题解答：概率期望、脑筋急转弯、从零实现算法 | Python |

## 💡 What I do

- **Backtesting & research** — event-driven engines, factor construction, performance metrics.
- **Pricing & risk** — derivatives models (BS / MC / binomial), Greeks, VaR/CVaR, portfolio optimization.
- **Traditional securities** — equity & industry research frameworks, financial-statement analysis, DCF & comparable valuation, advisor notes.
- **Trader tooling** — trade journaling, performance analytics, and discipline / mistake attribution.
- **Market infrastructure** — real-time monitoring, alerting, and (in progress) execution gateways.

## 🌱 Currently building

- A **real-time market-data & trading gateway** (WebSocket feed → order book → simulated matching) to round out the trading-systems story.
- **Alpha factor research** pipeline: factor construction → IC/IR → layered backtest.
- **Securities research examples** repo demonstrating a full equity-research workflow (financials → valuation → advisor note).

## 📫 Reach me

- GitHub: [@chunyang666888](https://github.com/chunyang666888)
- Email: _（替换为你的邮箱）_

---

> "Make the invisible market machinery reliable, fast, and testable — and turn market experience into disciplined, reviewable process."
