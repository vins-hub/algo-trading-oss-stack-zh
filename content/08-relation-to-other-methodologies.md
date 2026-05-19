[← 回 README](../README.md) · [← Ch 07](07-pitfalls.md)

# 第 08 章：跟其他方法論的整合

> **核心句**：Jason 的「量化開源工具棧」是「**做什麼的工具**」。配上 vinshub 已有的三個方法論（12-factor agents / +HTML / Ratchet），就是「**怎麼做、怎麼呈現、怎麼驗證**」。四條合起來是 2026 個體量化開發者的完整方法論。

---

## vinshub 4 條方法論

| Repo | 提出者 | 解決什麼 |
|---|---|---|
| [12-factor agents](https://github.com/vins-hub/12-factor-agents-zh) | Dex Horthy | 怎麼**建造**可控 AI 應用 |
| [+HTML output](https://github.com/vins-hub/karpathy-structure-as-html-zh) | Karpathy / Thariq | 怎麼**呈現** LLM 輸出 |
| [Complexity Ratchet × 90%](https://github.com/vins-hub/garrytan-complexity-ratchet-zh) | Garry Tan | 怎麼**驗證** AI 產出 |
| **本指南：開源工具棧** | **Jason Zhu** | **量化交易需要哪些工具** |

每一條解決一個問題。**4 條合起來涵蓋整個 production-grade AI 量化系統**。

---

## 整合架構：個體量化開發者全棧

```
                個體量化開發者的完整 stack（2026）
        ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

        ┌──────────────────────────────────────────────────┐
        │   觸發 / 入口                                       │
        │   (cron / webhook / Slack / web UI)                │
        └────────────────────────┬─────────────────────────┘
                                 │
        ┌────────────────────────▼─────────────────────────┐
        │                                                  │
        │   ★ AI Agent 層（12-factor agents）★              │
        │                                                  │
        │   分析 market / 解讀 news / 翻譯 user intent       │
        │   為 tool call 提供 deterministic 控制流          │
        │                                                  │
        │   小而專注的 agent，5-10 step                      │
        │   人類 in the loop 在關鍵決策                       │
        │   錯誤壓進 context，自癒                            │
        │                                                  │
        └────────────────────────┬─────────────────────────┘
                                 │
        ┌────────────────────────▼─────────────────────────┐
        │                                                  │
        │   ★ 量化工具棧（Jason Zhu）★                       │
        │                                                  │
        │   CCXT (連通性)                                  │
        │   ta-lib / pandas-ta (指標)                       │
        │   Freqtrade / Jesse / Hummingbot / Lean (策略)    │
        │   hftbacktest (回測 microstructure)               │
        │                                                  │
        │   全部 deterministic code，被 agent 呼叫            │
        │                                                  │
        └────────────────────────┬─────────────────────────┘
                                 │
        ┌────────────────────────▼─────────────────────────┐
        │                                                  │
        │   ★ 驗證層（Garry Tan Ratchet × 90%）★             │
        │                                                  │
        │   90% test coverage (含 mutation)                 │
        │   每個 strategy 配 (test + doc + eval)             │
        │   AI 寫 backtest fixture + 自動補測試              │
        │   CI gate 防止 regression                          │
        │                                                  │
        └────────────────────────┬─────────────────────────┘
                                 │
        ┌────────────────────────▼─────────────────────────┐
        │                                                  │
        │   ★ 呈現層（Karpathy +HTML）★                      │
        │                                                  │
        │   日報 / 月報 / dashboard 都用 LLM 生成 HTML        │
        │   Backtest 結果不是 markdown 是互動 HTML            │
        │   Strategy comparison 用 dark mode dashboard       │
        │                                                  │
        └────────────────────────┬─────────────────────────┘
                                 │
                          (人類消費 / 決策)
```

---

## 用一個具體場景串聯 4 條

**場景**：你想做一個自動化 crypto trading 系統，靠 AI 解讀新聞 + Freqtrade 執行 strategy。

### 步驟 1：建造（12-factor agents）

依 [12-factor agents](https://github.com/vins-hub/12-factor-agents-zh)：

- 不做 monolithic agent，做 micro-agent：
  - **news-parser agent**：讀 RSS / Twitter，輸出結構化 sentiment（[Factor 1](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-01-natural-language-to-tool-calls.md)）
  - **strategy-selector agent**：根據 sentiment + market regime 選 strategy
  - **risk-manager agent**：審批 high-stakes orders（[Factor 7](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-07-contact-humans-with-tools.md)）

- 每個 agent 都有：
  - 自己擁有的 prompt（[Factor 2](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-02-own-your-prompts.md)）
  - 自己的 context window（[Factor 3](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-03-own-your-context-window.md)）
  - Structured output（[Factor 4](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-04-tools-are-structured-outputs.md)）
  - Pause/resume 能力（[Factor 6](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-06-launch-pause-resume.md)）

### 步驟 2：執行（Jason 工具棧）

Agent 輸出的「**trade intent**」交給 deterministic code 執行：

```python
# Agent 輸出
intent = {
    "action": "open_long",
    "symbol": "BTC/USDT",
    "size_usdt": 100,
    "strategy": "rsi_mean_reversion_v3",
    "reason": "Strong negative sentiment on Twitter + RSI < 20"
}

# Deterministic code 用 Jason 工具棧執行
import ccxt  # CCXT 連通性
exchange = ccxt.binance({"apiKey": ..., "secret": ...})

# Freqtrade 已經跑 rsi_mean_reversion_v3 strategy
# 這個 intent 等於跟它確認「**現在這個訊號 valid，可以 fire**」

order = exchange.create_market_buy_order(intent["symbol"], 
                                         intent["size_usdt"] / current_price)
```

### 步驟 3：驗證（Ratchet × 90%）

依 [Garry Tan Ratchet](https://github.com/vins-hub/garrytan-complexity-ratchet-zh)：

- **每個 strategy** 都配 test + doc + eval：
  - **Test**：backtest 範圍內 PnL > X、Sharpe > Y、max DD < Z
  - **Doc**：為何這個 strategy 在這個 regime work、何時失效
  - **Eval**：歷史 30 天 cross-source Sharpe 對比（vs hold BTC）

- **每個 agent prompt** 改動：
  - Mutation testing 對 prompt（細小擾動看輸出是否 robust）
  - LLM-as-judge 評估 agent 行為

- **CI gate**：
  - 任何改動讓 backtest Sharpe 跌 > 5% → block merge
  - 任何 agent prompt 改動沒附 eval 結果 → block merge

### 步驟 4：呈現（+HTML）

依 [Karpathy +HTML](https://github.com/vins-hub/karpathy-structure-as-html-zh)：

- 每日 PnL report 用 LLM 生成 HTML：
  - Top：今日 PnL + key metrics 在 highlight box
  - Middle：各 strategy 分解 PnL
  - 摺疊：詳細每筆交易
  - Dark mode 友善
  - 可印 / 可分享

- Backtest 結果 dashboard 用 HTML：
  - 互動圖表（Chart.js inline）
  - Tab 切換不同 strategy
  - Sortable / searchable trade history

---

## 4 條方法論的相互強化

```
                  ┌─────────────────────┐
                  │ Jason 工具棧          │
                  │ (deterministic 工具)  │
                  └──────────┬──────────┘
                             │ 被
                             ▼
                  ┌─────────────────────┐
                  │ 12-factor agents     │
                  │ (LLM-controlled)     │
                  └──────────┬──────────┘
                             │ 寫的 code 由
                             ▼
                  ┌─────────────────────┐
                  │ Ratchet × 90%        │
                  │ (test + doc + eval)  │
                  └──────────┬──────────┘
                             │ 結果用
                             ▼
                  ┌─────────────────────┐
                  │ +HTML output         │
                  │ (給人消費)            │
                  └─────────────────────┘
```

| 沒有... | 後果 |
|---|---|
| Jason 工具棧 | 你在 reinvent CCXT、Freqtrade...浪費 3 個月 |
| 12-factor agents | Agent 走火入魔，沒辦法 debug 它為何下錯單 |
| Ratchet | 改一個地方破壞另一個，每天 firefighting |
| +HTML | 報表很醜，自己看不懂，溝通不順 |

**4 條都做** = production-grade 個體量化開發者。

---

## 對比：傳統量化 vs 個體量化 2026

| 維度 | Renaissance / Citadel | 個體量化 2026（vinshub 4 條） |
|---|---|---|
| 工具棧 | 10 工程師 × 2 年自寫 | git clone 一行（Jason 工具棧）|
| AI 應用 | 內部 ML / quant team | 12-factor agents + Claude / GPT |
| 測試覆蓋率 | 90%+（Six Sigma 內部）| 90%+（AI 寫 test 免費）|
| 報表 / dashboard | Bloomberg / 內部 BI | LLM +HTML output |
| 成本 | $10M+ 一年 | $1K/月（AI API + 雲端）|
| 人力 | 100+ 量化團隊 | 1 個工程師 |
| 速度（POC → live）| 6-12 個月 | **1 個月** |

**護城河填平的不只是工具棧**（Jason 講的那部分），**還包括 AI 整合、驗證、呈現**——這就是為何 2026 是個體量化開發者的黃金時代。

---

## 給看到這的讀者

如果你只把這 4 條當「**4 個技術 stack**」，你還沒抓到精神。

**這 4 條合起來說的事情是**：

> **過去靠大公司 / 大團隊 / 大預算才能做的事，現在 1 個工程師 + 4 條方法論就能做。**
> 
> **量化交易這個曾經最封閉的領域，是 2026 個體開發者最容易切入的暴利機會之一。**
> 
> **不是因為「策略變簡單」——是因為「**整個 stack 被 commoditize 了，你只需要做 alpha**」。**

「**Alpha 是什麼**」是另一本書的事。**但能站在 commoditized stack 上找 alpha，跟過去要先重建 stack 才找 alpha，差距是 100 倍**。

---

## 接下來

恭喜你讀完整份 Jason Zhu 量化開源工具棧繁中精解。

### 一句話帶走

> **Jason 推文：「**90% 的人以為門檻在進對沖基金，真正的門檻在你知不知道有哪些開源工具**」。**
> 
> **本指南把 109 個 repo 的全景 + 12 週執行路線圖 + 10 個陷阱 + 跟其他方法論整合，都展開給你了。**
> 
> **現在輪到你 git clone。**

### 該做的第一步

去 [PlaceNL2026/best-of-algorithmic-trading](https://github.com/PlaceNL2026/best-of-algorithmic-trading) star 一下，然後 `git clone https://github.com/freqtrade/freqtrade.git`。

剩下 12 週按 [Ch 05 路線圖](05-learning-path.md) 走。

---

[← 回 README](../README.md)
