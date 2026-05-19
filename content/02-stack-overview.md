[← 回 README](../README.md) · [← Ch 01](01-the-real-barrier.md)

# 第 02 章：工具棧全景 — 109 個 repo / 7 類目 / 310K stars

> **核心句**：把 [best-of-algorithmic-trading](https://github.com/PlaceNL2026/best-of-algorithmic-trading) 7 個類目當成「量化交易生態地圖」。本章是一張 1:1 比例尺的地圖，標出每個類目的角色、典型項目、何時用、何時別用。

---

## 7 類目分工總圖

```
                  ┌────────────────────────────────────┐
                  │   量化交易完整工作流                  │
                  └────────────────────────────────────┘

[資料]  →  [指標 / 訊號]  →  [回測 / 策略]  →  [實盤執行]  →  [監控]
   ↑                                                          ↓
   └──────────────  community / books / courses  ──────────────┘

對應 7 個類目：

┌──────────────────────────────┬───────────────────────────────────┐
│ 1. Libraries & API (28)      │ 連交易所、抓資料、下單                │
│    CCXT, python-binance      │ 工具棧的「血管」                     │
│    (連通性層)                  │                                   │
├──────────────────────────────┼───────────────────────────────────┤
│ 2. Technical Analysis (10)   │ RSI / MACD / EMA / 自訂指標         │
│    ta-lib, pandas-ta         │ 工具棧的「神經」                     │
│    (信號生成層)                │                                   │
├──────────────────────────────┼───────────────────────────────────┤
│ 3. Bots & Frameworks (23)    │ 策略撰寫 / 回測 / 部署一體化           │
│    Freqtrade, Hummingbot,    │ 工具棧的「骨架」                     │
│    QC Lean, Jesse, OctoBot   │                                   │
│    (策略執行層)                │                                   │
├──────────────────────────────┼───────────────────────────────────┤
│ 4. Books (19)                │ 入門經典、進階理論、實戰案例           │
│    Algo Trading: Winning..., │ 工具棧的「教材」                     │
│    Quant Trading: How to..., │                                   │
│    Marcos Lopez de Prado     │                                   │
├──────────────────────────────┼───────────────────────────────────┤
│ 5. YouTube (10)              │ 視頻教學 / 實戰示範                  │
│    Quantopian, Quant Insti,  │ 工具棧的「視覺學習」                  │
│    Coding Jesus              │                                   │
├──────────────────────────────┼───────────────────────────────────┤
│ 6. Courses (8)               │ 系統化付費課程                       │
│    Coursera, Udemy, edX      │ 工具棧的「結構化學習」                 │
├──────────────────────────────┼───────────────────────────────────┤
│ 7. Communities (3)           │ Reddit、QuantNet、Discord            │
│    /r/algotrading, QuantNet  │ 工具棧的「社群同儕」                   │
└──────────────────────────────┴───────────────────────────────────┘
```

---

## 類目 1：Bots & Frameworks（23 個）

**用途**：寫策略 → 回測 → 部署實盤一體化。**完整 trading workflow 的骨架**。

### Top 5（按 GitHub stars）

| Repo | Stars | 角色 | 語言 |
|---|---|---|---|
| **[Freqtrade](https://github.com/freqtrade/freqtrade)** | 48K (🥇33) | Crypto bot 全棧、最熱門 | Python |
| **[Hummingbot](https://github.com/hummingbot/hummingbot)** | 18K (🥇32) | MM / HFT / grid 框架 | Python |
| **[QuantConnect Lean](https://github.com/QuantConnect/Lean)** | 18K (🥈30) | 生產級引擎、多市場 | Python + C# |
| **[StockSharp](https://github.com/StockSharp/StockSharp)** | 9.4K (🥇31) | 多市場 (股票/期貨/期權/crypto) | C# |
| **[Jesse](https://github.com/jesse-ai/jesse)** | 7.6K (🥈22) | Crypto bot 簡潔 API | Python |

### 還有

- **OctoBot** (5.5K stars) — Free crypto bot，AI/grid/DCA 一體
- **Gekko** (10K, 💀 dead) — node.js 老牌，已不維護
- **Superalgos** (5.4K, 💀 dead) — Visual programming
- **Zenbot** (8.3K, 💀 dead) — Node.js 命令列
- **rust-trade** (400) — Rust 寫的
- **the0** (210) — Apache-2，多語言 plugin

### 如何選

| 場景 | 推薦 |
|---|---|
| **第一次接觸 crypto bot** | Freqtrade（48K stars 不會錯）|
| **想做 market making** | Hummingbot |
| **想做 stocks/futures/options** | QuantConnect Lean |
| **想用 C#** | StockSharp 或 Lean |
| **要 production-grade、上實盤** | Lean（真正能上實盤）|
| **想要極簡 API** | Jesse |
| **MIT-licensed、可自由商用** | Jesse / Lean |
| **GPL-3.0、想 fork** | Freqtrade / OctoBot |

### 避免

| Repo | 原因 |
|---|---|
| Gekko / Zenbot / Superalgos | 💀 dead (12+ 個月無 update) |
| 任何 ⭐ < 1K 且 💤/💀 | 維護風險高、可能有 unfixed bug |

---

## 類目 2：Libraries & API（28 個）

**用途**：連交易所 / 抓資料 / 下單。**所有 bot 的「**血管**」**。

### Top 5

| Repo | Stars | 角色 | 語言 |
|---|---|---|---|
| **[CCXT](https://github.com/ccxt/ccxt)** | 42K (🥇46) | **100+ 交易所統一 API** | Python / Node.js / PHP |
| **[gs-quant](https://github.com/goldmansachs/gs-quant)** | 10K (🥈23) | Goldman Sachs 量化 toolkit | Python |
| **[python-binance](https://github.com/sammchardy/python-binance)** | 7.1K (🥈28) | Binance Python SDK | Python |
| **[hftbacktest](https://github.com/nkaz001/hftbacktest)** | 3.9K (🥈20) | HFT + MM backtest（Rust） | Rust |
| **[RustQuant](https://github.com/avhz/RustQuant)** | 1.7K (🥈20) | Rust quant library | Rust |

### Tiago Siebler 系列（單作者多 SDK）

| Repo | Stars | 交易所 |
|---|---|---|
| Node.js & Typescript Binance API SDK | 920 | Binance |
| Node.js & Typescript Bybit API SDK | 340 | Bybit |
| Node.js & Typescript OKX API SDK | 160 | OKX |
| Node Binance API（社群版）| 1.7K | Binance |

**特性**：高品質 Node.js SDK，REST + WebSocket 完整覆蓋。

### 為何 CCXT 是「**沒它寸步難行**」

| 對比 | 不用 CCXT | 用 CCXT |
|---|---|---|
| 接 Binance | 寫 Binance 專屬 API client | `ccxt.binance()` |
| 接 OKX | 寫 OKX 專屬 client | `ccxt.okx()` |
| 接 Gate | 寫 Gate 專屬 client | `ccxt.gate()` |
| 換交易所 | 整套 code 重寫 | 改一個變數 |
| 統一 OHLCV 格式 | 手動轉換 | CCXT 內建 |
| 統一 order book 格式 | 手動轉換 | CCXT 內建 |

**100+ 交易所共用一個 API**——這是過去 10 年 crypto 量化最重要的 abstraction layer。

### 何時不該用 CCXT

- **超低延遲（HFT）**：CCXT 是抽象層，每筆 call 有開銷。HFT 用原生 WebSocket + 自家 client
- **某交易所獨特功能**：例如 Binance 的 Margin / Earn / Futures 高階功能，原生 SDK 比 CCXT 全
- **單一交易所**：只跟 Binance 做生意，**python-binance** 更直接

---

## 類目 3：Technical Analysis & Indicators（10 個）

**用途**：RSI / MACD / EMA / Bollinger / Ichimoku / 自訂指標。**信號生成層**。

### Top picks（推測，Jason 點名）

| 工具 | 角色 |
|---|---|
| **ta-lib** | C 寫的高速指標庫，Python wrapper 是 industry standard |
| **pandas-ta** | Pure Python，直接 work 在 pandas DataFrame，API 更現代 |

### 該選哪個？

| 場景 | 推薦 |
|---|---|
| 跑 production，要極致速度 | **ta-lib**（C extension）|
| 開發、研究、prototype | **pandas-ta**（Pure Python、文件好）|
| 已經用 pandas | **pandas-ta**（無縫）|
| 要 Windows + 編譯麻煩 | **pandas-ta**（pip install 就好）|
| 要奇異指標（Ichimoku、Heikin-Ashi）| 兩者都有，pandas-ta 較全 |

### 自訂指標

**90% 技術指標都不用自己寫**——pandas-ta 200+ 指標、ta-lib 150+ 指標已涵蓋。

只有 **10% 真正特殊的、未公開的、你自己研究出的 alpha**——那 10% 才值得自寫。

---

## 類目 4：Books（19 本）

**用途**：建立 first principle 思維 + 系統化學習。

### 必讀 3 本（給入門）

雖然 Jason 沒指名 19 本是哪些，但業界 consensus 的 3 本基礎是：

1. **"Algorithmic Trading: Winning Strategies and Their Rationale"** — Ernest Chan
2. **"Quantitative Trading: How to Build Your Own Algorithmic Trading Business"** — Ernest Chan
3. **"Advances in Financial Machine Learning"** — Marcos Lopez de Prado

### 進階 3 本

4. **"The Man Who Solved the Market"** — Renaissance / Jim Simons 傳記
5. **"Inside the Black Box"** — Rishi Narang（量化全景）
6. **"Active Portfolio Management"** — Grinold & Kahn

### 何時讀書 vs 何時動手

**Jason 的順序**：
> 「先看 Books（19 本裡挑 3 本基礎）跑通 Freqtrade 一個 demo 策略 → 讀 CCXT 文檔接一個交易所 → 再考慮要不要寫自己的策略。」

**書 = 建框架 / 動手 = 驗證框架**。**單純讀書 6 個月不動手 = 紙上談兵**。

---

## 類目 5-7：YouTube（10）/ Courses（8）/ Communities（3）

### YouTube（10 個頻道）

業界主流：
- **Quantopian**（已關，但 archive 還在）
- **Coding Jesus**
- **Quant Insti**
- **Algovibes**
- **Part Time Larry**

### Courses（8 個）

業界主流：
- **Coursera "Financial Engineering and Risk Management"** by Columbia
- **Udemy "Algorithmic Trading" series**
- **edX "Trading Algorithms"** by Indian School of Business

### Communities（3 個）

業界主流：
- **/r/algotrading**（Reddit）
- **QuantNet** forum
- **Hummingbot Discord**

**Communities 是長期最高 ROI 的學習資源**——大家在交易所 bug / API 變動時，第一手分享。

---

## 全景對照：109 個項目分布

```
                    109 個項目分布
                    ━━━━━━━━━━━━━

  Libraries & API        ▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 28 (26%)
  Bots & Frameworks      ▓▓▓▓▓▓▓▓▓▓▓▓ 23 (21%)
  Books                  ▓▓▓▓▓▓▓▓▓▓ 19 (17%)
  Technical Analysis     ▓▓▓▓▓ 10 (9%)
  YouTube                ▓▓▓▓▓ 10 (9%)
  Courses                ▓▓▓▓ 8 (7%)
  Communities            ▓ 3 (3%)
                        ─────────────────
                         109 (100%)
```

**Libraries + Bots = 47%**，是核心代碼資產。
**Books + YouTube + Courses = 33%**，是學習資源。
**TA Indicators + Communities = 12%**，是輔助層。

---

## 評分系統解讀

best-of-algorithmic-trading 用自動 quality score，圖示如下：

| 圖示 | 含意 |
|---|---|
| 🥇 | Combined score 30+ |
| 🥈 | Combined score 20-29 |
| 🥉 | Combined score 10-19 |
| ⭐️ | Star count from GitHub |
| 🐣 | New project (< 6 months) |
| 💤 | Inactive (6 個月無 commit) |
| 💀 | **Dead (12 個月無 commit) —— 慎用** |
| 📈 | Trending up |
| 📉 | Trending down |
| ➕ | Recently added to this list |
| ❗️ | Warning（missing license / risky license）|

**選擇邏輯**：
1. 優先 🥇🥈
2. 避開 💀
3. 看 ❗️ license 警告
4. 結合 ⏱️ 最後 update 日期

---

## 本章小結

| 觀念 | 為何重要 |
|---|---|
| 7 類目對應完整 trading workflow | 知道在哪個 layer 找工具 |
| Libraries + Bots 是核心代碼資產 47% | 投資時間優先這兩類 |
| 109 個項目評分系統 (🥇🥈🥉⭐💀) | 快速判斷是否值得 git clone |
| 「沒它寸步難行」的 CCXT | 第一個要學的 |
| 「真正能上實盤」的 Lean | Production 時的最佳選擇 |

---

## 接下來

➡️ [Chapter 03: 7 個必裝核心 repo 深度導讀](03-top-projects.md) — CCXT / Freqtrade / Hummingbot / Lean / Jesse / ta-lib / hftbacktest
