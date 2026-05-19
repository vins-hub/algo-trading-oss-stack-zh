[← 回 README](../README.md) · [← Ch 03](03-top-projects.md)

# 第 04 章：7 個類目逐一走過 — 剩下 102 個 repo

> **核心句**：Ch 03 講了 7 個必裝核心。剩下 102 個 repo 不需要都用，但要**知道它們存在**——遇到特定問題時，知道去哪個類目找。

---

## 類目 1：Bots & Frameworks（剩 18 個）

Ch 03 已介紹 Top 5（Freqtrade / Hummingbot / Lean / StockSharp / Jesse）。剩下：

### 仍活躍

| Repo | Stars | 特色 |
|---|---|---|
| **[OctoBot](https://github.com/Drakkar-Software/OctoBot)** | 5.5K | Free crypto bot，**整合 AI/Grid/DCA 一體**，UI 友善 |
| **[the0](https://github.com/alexanderwanyoike/the0)** | 210 | Apache-2，**多語言 plugin 架構** (Python/Rust/Node/C/C#) |
| **[Rust Trade](https://github.com/Erio-Harrison/rust-trade)** | 400 | Pure Rust 量化系統 |
| **[QTradeX](https://github.com/squidKid-deluxe/QTradeX-Algo-Trading-SDK)** | 60 | AI-powered SDK，**Backtest + 多策略**，新興 |
| **[Crypto Trading Bot](https://github.com/Haehnchen/crypto-trading-bot)** | 3.5K | Node.js crypto bot，**支援 Bitfinex 等老牌交易所** |

### 已死或半死

| Repo | Stars | 狀態 |
|---|---|---|
| Gekko | 10K | 💀 dead |
| Zenbot | 8.3K | 💀 dead |
| Superalgos | 5.4K | 💀 dead |
| Crypto Signal | 5.5K | 💀 dead |
| K (Krypto-trading-bot) | 3.7K | 💀 dead |
| Kelp | 1.1K | 💀 dead |
| Node Binance Trader NBT | 1.2K | 💀 dead |
| Magic8bot | 400 | 💀 dead |
| WolfBot | 770 | 💀 dead |
| Wolfinch | 270 | 💀 dead |
| TriangularArbitrage | 600 | 💀 dead |
| bTrader | 330 | 💀 dead |
| Qt Bitcoin Trader | 790 | 💤 inactive |

**警告**：**這 13 個 dead/inactive 是「**毛玻璃**」**——看起來 stars 很多很可信，但**12 個月沒更新等於 API 漂移失敗、有 bug 沒人修、有安全洞**。**勿用**。

### 你會 fork 它們做什麼？

唯一合理的場景是 **archaeology**（考古）——讀它們的 code 學「**過去的人怎麼做這件事**」，但不要直接 run。

---

## 類目 2：Libraries & API（剩 23 個）

Ch 03 介紹了 CCXT / gs-quant / python-binance / hftbacktest / RustQuant。剩下：

### Tiago Siebler 系列（Node.js 高品質 SDK 作者）

| Repo | Stars | 交易所 |
|---|---|---|
| Node.js Binance API SDK | 920 | Binance |
| Node.js Bybit API SDK | 340 | Bybit |
| Node.js OKX API SDK | 160 | OKX |
| Node.js KuCoin API SDK | – | KuCoin |
| Node.js Gate.io API SDK | – | Gate.io |
| Node.js Bitget API SDK | – | Bitget |

**特性**：單作者 Tiago Siebler 用統一架構寫的多交易所 SDK。**Node.js 生態最高品質**，比 CCXT-node 更直接。

### 其他 Python lib

| Repo | 角色 |
|---|---|
| **[python-binance](https://github.com/sammchardy/python-binance)** | Binance 官方 Python（社群版）|
| **[gs-quant](https://github.com/goldmansachs/gs-quant)** | Goldman Sachs 開源 quant lib（risk / portfolio analytics）|
| **[zipline](https://github.com/quantopian/zipline)** | Quantopian 留下的 backtest engine（💀 但仍多人用）|
| **[backtrader](https://github.com/mementum/backtrader)** | Python backtest framework |
| **[vnpy](https://github.com/vnpy/vnpy)** | 中國國產 quant framework，**中國市場資產類別齊** |

### Rust 系列（新興）

| Repo | 角色 |
|---|---|
| **hftbacktest** | HFT 微結構回測 |
| **RustQuant** | Rust quant lib |
| **rust-trade** | Rust 量化系統 |

**為何 Rust 在量化崛起**：低延遲 + 記憶體安全 + 跨平台 + Python binding via PyO3。HFT / MM 越來越多人用 Rust。

---

## 類目 3：Technical Analysis & Indicators（10 個全部）

Ch 03 介紹了 ta-lib + pandas-ta。剩下 8 個：

| Repo | 特色 |
|---|---|
| **[tulipindicators](https://github.com/TulipCharts/tulipindicators)** | C 寫的，速度跟 ta-lib 相當，licensing 友善 |
| **[finta](https://github.com/peerchemist/finta)** | Pure Python，輕量，<2K LoC |
| **[bta-lib](https://github.com/mementum/bta-lib)** | backtrader 同作者的指標庫 |
| **[indicators](https://github.com/cinar/indicator)** | Go 寫的指標庫 |
| **[stockstats](https://github.com/jealous/stockstats)** | pandas 友善 |
| **[talipp](https://github.com/nardew/talipp)** | **incremental 計算指標**（streaming 友善）|
| **[ta](https://github.com/bukosabino/ta)** | Pure Python，文件好 |
| **[QTPyLib](https://github.com/ranaroussi/qtpylib)** | Quantitative Trading Python 工具集 |

### talipp 特別值得提

**Incremental 指標**——大多數指標庫都是「**給我 100 根 K 線，給你 100 個 RSI**」（O(n)）。talipp 是「**給我一根 K 線、上一個 RSI，給你新 RSI**」（O(1)）。

**Live trading 場景下 talipp 比 ta-lib 快得多**。

---

## 類目 4：Books（19 本）

Jason 沒指名 19 本是哪些，但業界經典依層級：

### Tier S（必讀）

1. **"Algorithmic Trading: Winning Strategies and Their Rationale"** — Ernest Chan
2. **"Quantitative Trading: How to Build Your Own Algorithmic Trading Business"** — Ernest Chan
3. **"Inside the Black Box: A Simple Guide to Quantitative and High-Frequency Trading"** — Rishi Narang

### Tier A（深入）

4. **"Advances in Financial Machine Learning"** — Marcos Lopez de Prado（ML for trading 聖經）
5. **"Active Portfolio Management"** — Grinold & Kahn
6. **"Trading and Exchanges: Market Microstructure for Practitioners"** — Larry Harris

### Tier B（傳記 / 心法）

7. **"The Man Who Solved the Market"** — Gregory Zuckerman（Renaissance 傳記）
8. **"A Man for All Markets"** — Edward Thorp 自傳
9. **"Beat the Dealer"** — Edward Thorp（21 點數牌）
10. **"Beat the Market"** — Thorp（套利數學）

### Tier C（特定領域）

11. **"Options, Futures, and Other Derivatives"** — Hull（衍生品聖經）
12. **"Volatility Trading"** — Sinclair
13. **"The Volatility Surface"** — Gatheral
14. **"Dynamic Hedging"** — Taleb
15. **"Asset Management: A Systematic Approach to Factor Investing"** — Andrew Ang

### Tier D（市場結構）

16. **"Flash Boys"** — Michael Lewis（HFT 紀實）
17. **"Dark Pools"** — Scott Patterson
18. **"My Life as a Quant"** — Emanuel Derman
19. **"The Quants"** — Scott Patterson

### 怎麼挑 3 本起步（Jason 建議）

| 你的背景 | 推薦 3 本 |
|---|---|
| **完全新手** | Tier S 1+2+3 |
| **有金融背景** | Tier S 1, Tier A 4+5 |
| **工程師、ML 背景** | Tier S 1, Tier A 4, Tier B 7 |
| **想做 HFT** | Tier S 1, Tier A 6, Tier D 16 |
| **想做 options/vol** | Tier S 1, Tier C 11+12 |

---

## 類目 5：YouTube（10 個頻道）

| 頻道 | 風格 | 推薦 |
|---|---|---|
| **Quantopian Lectures** | 學院派、結構化、有 notebook | ⭐⭐⭐⭐⭐ |
| **QuantInsti** | 印度量化教育公司 | ⭐⭐⭐⭐ |
| **Coding Jesus** | HFT / order book 深度 | ⭐⭐⭐⭐⭐ |
| **Part Time Larry** | Python + 量化 | ⭐⭐⭐⭐ |
| **Algovibes** | Python 短教學 | ⭐⭐⭐ |
| **Patrick Loeber** | Python + ML（涵蓋量化）| ⭐⭐⭐⭐ |
| **Big Algo Solutions** | C++ HFT | ⭐⭐⭐ |
| **Quant Finance with Yves Hilpisch** | Yves 自家頻道（Python for Finance 作者）| ⭐⭐⭐⭐ |
| **Hummingbot YouTube** | MM 官方 channel | ⭐⭐⭐⭐ |
| **The Algorithmic Trader** | 實戰心得 | ⭐⭐⭐ |

**最高槓桿觀看順序**：Coding Jesus → Quantopian Lectures → QuantInsti。

---

## 類目 6：Courses（8 個）

| 課程 | 平台 | 程度 | 學費 |
|---|---|---|---|
| **"Financial Engineering and Risk Management"** | Coursera (Columbia) | 中階 | 訂閱 |
| **"Machine Learning for Trading"** | Coursera (Google + NYIF) | 中階 | 訂閱 |
| **"Trading Algorithms"** | edX (Indian School of Business) | 入門 | 免費 audit |
| **"Algorithmic Trading: A-Z with Python"** | Udemy | 入門 | $30-100 |
| **"Algorithmic Trading & Quantitative Analysis Using Python"** | Udemy | 中階 | $30-100 |
| **"Hands-On Markets"** | QuantInsti EPAT | 進階 | $5000+ |
| **"Machine Learning for Asset Managers"** | Quantra | 中階 | $300 |
| **"Quantitative Investment Strategies"** | Coursera | 中階 | 訂閱 |

### 何時花錢上課？

**不要急著上課**。先：
1. 看 YouTube 免費內容（30 小時）
2. 讀 Tier S 3 本書（40 小時）
3. 跑通 Freqtrade demo（10 小時）

**做完這 80 小時，再評估要不要花錢上課**。多數人發現不需要——80 小時的免費內容 + 動手已足夠 baseline。

---

## 類目 7：Communities（3 個）

| Community | 適合 |
|---|---|
| **/r/algotrading** (Reddit) | 廣泛討論、新人友善、雜訊大 |
| **QuantNet** | 學術派、quant career、面試 |
| **Hummingbot Discord** | MM 專業社群、active developer |

### 進階 communities（best-of 沒列但值得）

- **/r/quantfinance** (Reddit) — 偏學術
- **Quant Stack Exchange** — 技術問答（如 Stack Overflow）
- **Wilmott Forum** — 老牌 derivatives community
- **Twitter / X 上量化圈** — 即時討論

---

## 一張地圖記住 109 個 repo 的全景

```
                           你想做什麼？
                        ━━━━━━━━━━━━━━━━━━━
                                 │
        ┌────────────────────────┼────────────────────────┐
        ▼                        ▼                        ▼
   「**第一次接觸**」      「**已會基礎、想深入**」     「**特殊場景**」
        │                        │                        │
        ▼                        ▼                        ▼
   Books Tier S 1 本         Lean (multi-market)      hftbacktest (HFT)
        +                        +                        +
   YouTube Quantopian      hftbacktest (HFT)         Hummingbot (MM)
        +                        +                        +
   Freqtrade demo          Hummingbot (MM)           vnpy (中國市場)
        +                        +                        +
   CCXT 抓資料              Tier A 4+5                gs-quant (institutional)
                                 +
                            Tier B 7+8
```

---

## 本章小結

| 類目 | 重點 |
|---|---|
| Bots & Frameworks | 13/23 已死，活躍只有 10 個——勿用 💀 標籤 |
| Libraries & API | CCXT + Tiago Siebler 系列 + Rust 新興三足鼎立 |
| Technical Analysis | ta-lib + pandas-ta 是 default，talipp 適合 streaming |
| Books | 3 本起步：Ernest Chan + Rishi Narang + Lopez de Prado |
| YouTube | Coding Jesus + Quantopian Lectures + QuantInsti |
| Courses | 不要急著花錢，80 小時免費內容先做完 |
| Communities | /r/algotrading 廣泛 + QuantNet 學術 + Hummingbot Discord 專業 |

---

## 接下來

➡️ [Chapter 05: 12 週學習路線圖](05-learning-path.md)
