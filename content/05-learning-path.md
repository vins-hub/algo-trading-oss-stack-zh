[← 回 README](../README.md) · [← Ch 04](04-categories-walkthrough.md)

# 第 05 章：12 週學習路線圖

> **核心句**：Jason 推文裡的學習路徑是 4 步，但每一步**需要的時間遠超大多數人想像**。本章把這 4 步擴展成 12 週可執行計畫，每週有 deliverable、有檢核、有錯誤回滾。

---

## Jason 原版 4 步

```
1. 先看 Books（19 本裡挑 3 本基礎）
2. 跑通 Freqtrade 一個 demo 策略
3. 讀 CCXT 文檔接一個交易所
4. 再考慮要不要寫自己的策略
```

**這 4 步聽起來簡單，實際走一遍要 3 個月**。Jason 自己也說：「**絕大多數人卡在這一步**」。

下面把它擴展成 12 週路線圖。

---

## Phase 1：建立 first principle（Week 1-3）

### Week 1：環境準備 + 心智地圖

**任務**：

- [ ] 註冊 GitHub，star [PlaceNL2026/best-of-algorithmic-trading](https://github.com/PlaceNL2026/best-of-algorithmic-trading)
- [ ] 看完本指南 [Ch 00-04](../README.md)
- [ ] 裝 Python 3.11+、Docker、VSCode
- [ ] 開一個 [Binance Testnet](https://testnet.binance.vision) 帳號（無風險試 API）
- [ ] 開 Linux/macOS VM（Windows 量化坑多）

**Deliverable**：本機能 `python3 -c "import requests; print(requests.get('https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT').json())"` 拉到 BTC 價格。

### Week 2：讀第 1 本書

選一本（從 [Ch 04 Tier S](04-categories-walkthrough.md#tier-s必讀)）：

- **完全新手** → "Inside the Black Box"（Rishi Narang）
- **有金融背景** → "Algorithmic Trading"（Ernest Chan）
- **工程師 / ML 背景** → "Advances in Financial ML"（Lopez de Prado，注意這本難）

**Deliverable**：寫一段 300 字摘要：「量化交易跟 discretionary trading 的差異」。

### Week 3：CCXT 連通性 hello world

- [ ] `pip install ccxt`
- [ ] 用 CCXT 拉 BTC/ETH/SOL 的歷史 K 線（過去 30 天）
- [ ] 把 K 線存 CSV / DataFrame
- [ ] 用 matplotlib 畫出來
- [ ] 試試多個交易所（Binance + OKX + Bybit），比較同一根 K 線數據差異

**Deliverable**：一個 Python script 拉資料 + 一張圖。

---

## Phase 2：第一個 backtest（Week 4-6）

### Week 4：Freqtrade 起步

按 [Ch 03 Freqtrade 起步 SOP](03-top-projects.md#起步-sopjason-推文裡建議的跑通一個-demo就指這個)：

- [ ] `git clone https://github.com/freqtrade/freqtrade.git`
- [ ] `docker compose up -d`
- [ ] 下載 90 天歷史資料
- [ ] 跑內建 SampleStrategy backtest
- [ ] 看完 backtesting-show 的所有指標

**Deliverable**：截圖 backtest 結果，PnL / Sharpe / max drawdown / win rate 都看得懂。

### Week 5：第一個自寫 strategy

- [ ] 寫一個 RSI mean reversion strategy（買 RSI<30、賣 RSI>70）
- [ ] Backtest
- [ ] 用 hyperopt 自動找最佳參數
- [ ] **意識到自己 strategy 大概率虧錢**——這正常

**Deliverable**：自寫 strategy + hyperopt 後的結果 + 1 段反思「為何這個簡單 strategy 不 work」。

### Week 6：第二個 strategy + 對比

- [ ] 寫一個 trend-following strategy（EMA crossover）
- [ ] Backtest 同一時段
- [ ] 比較 RSI mean reversion vs EMA crossover
- [ ] **意識到「沒有 free lunch」**——某市場/時段 work 的 strategy 換場景就不 work

**Deliverable**：對比表 + 反思 200 字。

---

## Phase 3：建立工具棧反射（Week 7-9）

### Week 7：ta-lib / pandas-ta

- [ ] 裝 ta-lib（macOS: `brew install ta-lib && pip install ta-lib`）
- [ ] 寫一個 notebook 計算 20 個常用指標（RSI / MACD / Bollinger / ADX / Stochastic / ...）
- [ ] 視覺化每個指標
- [ ] **抄一個 Coding Jesus 教學的指標組合，試試 backtest**

**Deliverable**：notebook 內所有指標的計算 + 圖。

### Week 8：第 2 本書 + paper trading

- [ ] 讀第 2 本書（書單第 2 階段）
- [ ] 開 Binance Testnet
- [ ] 用 Freqtrade dry-run 模式跑一個 strategy 7 天
- [ ] 每天看一次 dry-run 結果，記錄市場行為

**Deliverable**：7 天 dry-run log + 反思「**真實市場 vs backtest 差距**」。

### Week 9：Order book 與 microstructure

- [ ] 用 CCXT WebSocket 訂閱 order book
- [ ] 即時印出 bid-ask spread / depth
- [ ] 學 order book 基本概念（[本指南可以擴展讀 polymarket-trading-engine-zh Ch 03](https://github.com/vins-hub/polymarket-trading-engine-zh)）
- [ ] 跟 Coding Jesus YouTube 學「**讀 order book 的方法**」

**Deliverable**：一個 live order book visualizer + 5 分鐘觀察心得。

---

## Phase 4：實盤前最後檢查（Week 10-12）

### Week 10：風險紀律

讀 Tier B / D 的 1 本：

- **"A Man for All Markets"** — Thorp
- **"The Quants"** — Patterson
- **"Flash Boys"** — Lewis

不是學技術，是學「**為何那麼多人在量化死亡**」。

**Deliverable**：3 條 forward rules 給自己（例如：「**單一 strategy 最多 5% capital**」、「**每日 stop loss -2%**」、「**禁止 revenge trade**」）。

### Week 11：選一個方向深入

從 7 個方向選 1 個：

| 方向 | 對應深入 |
|---|---|
| **Crypto directional** | 加深 Freqtrade + Jesse + indicator library |
| **Crypto MM** | 跳 Hummingbot deep dive + Coding Jesus |
| **Crypto HFT** | hftbacktest + Rust 學習路徑 |
| **Stocks** | QuantConnect Lean + 期權書 |
| **Futures** | Lean + 期貨教科書 |
| **Prediction market** | Polymarket（vinshub 另一 repo）|
| **Multi-asset / portfolio** | gs-quant + Active Portfolio Management |

**Deliverable**：寫一份 1000 字 plan「**接下來 6 個月我要做什麼方向、為何**」。

### Week 12：實盤前 checklist

實盤前必過：

- [ ] **資金紀律**：用「**輸掉不會痛**」的金額（不超過 1 個月薪水）
- [ ] **API key 安全**：用 read-only + trade，**不開 withdraw**
- [ ] **IP whitelist**：交易所開 IP whitelist
- [ ] **2FA**：所有帳號開 2FA
- [ ] **監控**：Telegram / Discord bot 報每筆交易
- [ ] **kill switch**：一鍵停止所有 strategy
- [ ] **dry-run 對照**：每天看 dry-run vs live 差異
- [ ] **單日 stop loss**：自動觸發
- [ ] **單月 stop loss**：自動觸發
- [ ] **不上槓桿**：第一個月絕不開合約

**Deliverable**：實盤跑 7 天，**目標不是賺錢，是「**所有 plumbing 工作**」**。

---

## 12 週後你會在哪？

如果你**真的走完**：

- ✅ 跑得通 Freqtrade + Jesse + Hummingbot 任一
- ✅ 用 CCXT 接過 2+ 交易所
- ✅ 看得懂 order book
- ✅ 寫過至少 3 個 strategy
- ✅ Backtest 過至少 100 次
- ✅ 看過 3 本書 + 至少 30 小時 YouTube
- ✅ 有實盤經驗（7 天 dry-run + 7 天 live）
- ✅ 知道哪些指標自己愛用
- ✅ 加入 2+ 個 community

**你已經達到 Wall Street 入門 quant developer 的 baseline**（Jason 推文「**對沖基金給同樣的活付 200 萬美元年薪**」的下限）。

**但**：你**還沒賺到錢**。

**12 週是 ticket，不是 destination**。

---

## 12 週後 = 開始

下一個 12 個月做什麼：

1. **找 alpha**——讀 paper、看 SSRN、跟 community 交流
2. **建立 own dataset**——alternative data / news / sentiment / on-chain
3. **建立 risk management framework**——portfolio level，不是單 strategy
4. **建立 own backtest infrastructure**——Freqtrade backtest 有局限
5. **建立 evaluation discipline**——每月 review、每季 audit、每年 retro

這些都是 Wall Street quant 的進階工作。你**已經有 baseline access**了。

---

## 12 週路線圖檢核總表

把這份貼牆上：

| Week | 主題 | 1 句 deliverable | ✅ |
|---|---|---|---|
| 1 | 環境 + 心智地圖 | 拉到 BTC 價格 | |
| 2 | 第 1 本書 | 300 字摘要 | |
| 3 | CCXT hello world | 圖 + script | |
| 4 | Freqtrade 起步 | backtest 截圖 | |
| 5 | 自寫 RSI strategy | strategy + hyperopt | |
| 6 | EMA crossover 對比 | 對比表 + 反思 | |
| 7 | ta-lib 20 個指標 | notebook | |
| 8 | 第 2 本書 + dry-run | 7 天 dry-run log | |
| 9 | Order book + Coding Jesus | live visualizer | |
| 10 | 風險紀律 + 1 本傳記 | 3 條 forward rules | |
| 11 | 選方向 | 1000 字 plan | |
| 12 | 實盤 7 天 | live 7 天紀錄 | |

---

## 學習路徑的「**逃跑時間點**」

如果你卡在某一週，**這些是合理逃跑信號**：

| 卡點 | 訊號 | 建議 |
|---|---|---|
| Week 2 書讀不下去 | 主題太抽象 | 改讀「The Man Who Solved the Market」（傳記友善）|
| Week 4 Freqtrade 裝不起來 | Docker / Python 環境問題 | 用 GitHub Codespaces / Replit 雲端跑 |
| Week 6 strategy 都虧錢 | 不知道 alpha 在哪 | **正常**——加 Coding Jesus 影片補洞察 |
| Week 9 order book 看不懂 | microstructure 太陌生 | 讀 "Trading and Exchanges" Larry Harris |
| Week 11 不知選哪方向 | 7 個方向都好玩 | 選你最有「**unfair advantage**」的（有 crypto 朋友 → crypto；有 stocks 經驗 → stocks）|

**但「**因為太累放棄**」不是合理逃跑**——回去 Week 1，重新開始。**Jason 說的「3 個月」不是估算，是觀察值**。

---

## 接下來

➡️ [Chapter 06: 從 git clone 到實盤的具體 SOP](06-from-clone-to-live.md)
