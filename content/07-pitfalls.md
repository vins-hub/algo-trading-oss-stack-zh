[← 回 README](../README.md) · [← Ch 06](06-from-clone-to-live.md)

# 第 07 章：開源工具的陷阱

> **核心句**：「**git clone 一行**」聽起來很美。實際上開源工具棧有 10 個常見陷阱，每個都能讓你**輸掉真錢**。本章逐一拆解 + 給對策。

---

## 陷阱 #1：Fork 已死的 repo

**症狀**：你 clone 了 best-of-list 上某個 5K stars 的 bot，跑起來發現 API 連不上 / 報錯。

**根因**：那個 repo 是 **💀 dead**（12 個月無 update），交易所 API 變了，bot 還用舊 endpoint。

**例子**（[Ch 04](04-categories-walkthrough.md) 列出的 13 個 dead repo）：
- Gekko / Zenbot / Superalgos / Crypto Signal / K / Kelp / Node Binance Trader / Magic8bot / WolfBot / Wolfinch / TriangularArbitrage / bTrader / Qt Bitcoin Trader

**對策**：
1. **永遠看「⏱️ Last update」**——超過 6 個月警惕，超過 12 個月**絕不用**
2. **best-of 標籤 💀 直接跳過**
3. **想用 dead repo 的 idea**：讀它的 code 學概念，自己重寫到活的 framework

---

## 陷阱 #2：Star 騙人

**症狀**：repo 5K stars 看起來很可信，實際只有作者 + 2 個朋友維護，issue 半年沒回。

**根因**：星標 ≠ 維護品質。**有些 repo 早期爆紅後團隊解散**。

**對策**：看 **5 個指標**而非只看 stars：

| 指標 | 健康 | 警訊 |
|---|---|---|
| Stars | > 1K | < 100 |
| Contributors | > 10 | 1-2 |
| 最後 commit | < 30 天 | > 6 個月 |
| Open issues | < 50% | > 70% |
| Discord/Slack | 活躍 | 空 |

**Jason 推文點名的 7 個都過這 5 指標**：CCXT / Freqtrade / Hummingbot / Lean / Jesse / ta-lib / hftbacktest。

---

## 陷阱 #3：License 沒看清

**症狀**：你閉源商用了某個 GPL-3.0 工具，被人發 demand letter。

**根因**：GPL-3.0 要求任何使用它的 software 也 open-source（**copyleft**）。

**License 速查**：

| License | 商用 | 修改 | 閉源 | 例子 |
|---|---|---|---|---|
| **MIT** | ✅ | ✅ | ✅ | Jesse, ta-lib-python |
| **Apache-2.0** | ✅ | ✅ | ✅（附 NOTICE）| Hummingbot, Lean, StockSharp |
| **BSD** | ✅ | ✅ | ✅ | Many libraries |
| **GPL-3.0** | ✅ | ✅ | ❌ | Freqtrade, OctoBot |
| **AGPL-3.0** | ✅ | ✅ | ❌（**包括 SaaS**）| WolfBot |

**對策**：
- 想閉源商用 → **只用 MIT / Apache-2 / BSD**
- 想 fork 後 keep private → **避開 GPL / AGPL**
- 不確定 → 諮詢律師（特別是收費 product）

---

## 陷阱 #4：Backtest 看起來完美，live 一塌糊塗

**症狀**：backtest 報 Sharpe 2.5 / win rate 65%，live 一週虧掉 -20%。

**根因**：5 個常見 backtest bug：

### Bug A：**Look-ahead bias**

```python
# 反例：用未來資料
df['signal'] = (df['close'].rolling(20).mean() < df['close'])
# rolling(20) 在 t 用了 t-19...t 的 close（OK）
# 但如果你用 df['close'].shift(-1)（用了未來）就糟了
```

### Bug B：**Survivorship bias**

只用「**還活著**」的交易標的 backtest。實際上 10 年前一堆已下市 / delist 的 token，你忽略它們等於假設它們不存在。

### Bug C：**Overfitting**

Hyperopt 跑 1000 epochs 找 best Sharpe → live 不一樣的市場，參數失效。

### Bug D：**Slippage 不考慮**

Backtest 假設 fill 在 close，實際 live limit order 可能等不到 fill / market order 滑點 0.1%。

### Bug E：**Liquidity 不考慮**

你 backtest 100 USDT 一筆都成功 fill，實盤 10000 USDT 一筆會 move market。

**對策**：

1. **永遠 dry-run 至少 14 天**——live 真實 latency + slippage
2. **Out-of-sample test**：80% data 訓練 / 20% test
3. **Walk-forward optimization**：避免 overfitting
4. **加 slippage 假設**：Freqtrade `fee` + `slippage` config
5. **小規模 live 先 7 天**——再放大

---

## 陷阱 #5：API key 安全

**症狀**：你的 API key 被人偷走，半天清空帳戶。

**根因**：3 個常見洩漏路徑：

1. **commit 進 git** → push GitHub → 被掃描 bot 偷
2. **存 .env 但沒 .gitignore** → 同上
3. **存 cloud notes / Slack DM** → 被 hack

**對策**：

```bash
# 1. API key 用 env var，不寫死
export BINANCE_API_KEY="..."
export BINANCE_API_SECRET="..."

# 2. .gitignore 永遠包含
*.env
.env*
config.json
secrets/

# 3. 用 1Password / Bitwarden 存
# 4. 開 IP whitelist
# 5. 絕不開 withdraw 權限
# 6. 用子帳號隔離
# 7. 定期 rotate（每 90 天）
```

**萬一洩漏**：立刻去交易所 disable key。**withdraw 沒開的話，最壞情況只是被亂下單，可以挽救**。

---

## 陷阱 #6：「**抄 strategy**」陷阱

**症狀**：抄 GitHub / YouTube / 教學的 strategy，跑出來虧錢。

**根因**：**好 strategy 不公開**。**公開的 strategy 通常**：
1. 教學用（不為賺錢設計）
2. 早就被人 arbitrage 完
3. 在某個窄市場 work，作者沒講清楚

**對策**：
- 抄是學習，不是 production
- **真要找 alpha**：讀 paper（SSRN / arxiv）→ 內化原理 → 自己改編
- **真要找 alpha**：跟 community 私下交流（不公開的）
- **真要找 alpha**：自己研究 microstructure / on-chain / sentiment

**Jason 推文「**對沖基金給 200 萬美元年薪**」這部分 = 找 alpha + 風險紀律**，**不是抄來的**。

---

## 陷阱 #7：過度自信「**這次不一樣**」

**症狀**：strategy 上週賺了 5%，你加倉 10x，下週 -50%。

**根因**：**樣本小**——5% 一週可能是 random。

**對策**：

| 樣本量 | 你能說什麼 |
|---|---|
| 1 週 | 「跑過」 |
| 1 個月 | 「沒大爆雷」 |
| 3 個月 | 「初步有 edge」 |
| 6 個月 | 「edge 可能 real」 |
| 1 年（跨 regime） | 「edge real」 |
| 3 年 | 「edge robust」 |

**第一個月絕不放大 size**。第二個月也不行。Sharpe 3 月以前都是 noise。

---

## 陷阱 #8：忽略 fee 和 funding

**症狀**：backtest 顯示賺錢，live 算進手續費虧錢。

**根因**：
- Maker 0%、Taker 0.1% 是 baseline，HFT 級 strategy 對這個極敏感
- Crypto 永續合約有 funding rate（8 小時收一次）
- 不同交易所收費階梯不同
- USDT 提幣費 / 鏈上 gas 對小資金影響大

**對策**：

```python
# Freqtrade config 設真實 fee
{
    "exchange": {
        "name": "binance",
        ...
    },
    "fee": 0.001  # Binance taker 0.1%
}

# Hummingbot / Lean 都有對應 config
```

**HFT / MM 級別**：算到 maker rebate / taker fee 每 0.005% 的差別。

---

## 陷阱 #9：Black swan 不考慮

**症狀**：12 月有筆超大 loss（-30%），其他月份穩定 +5%。

**根因**：你的 strategy 在 **normal market** work，遇到極端事件（FTX 倒、Luna 崩、加密黑天鵝）爆掉。

**對策**：

1. **永遠有 stop loss**——絕對禁止 "stop loss 是 manual"
2. **Position size 用 Kelly fraction 的 1/4**（不是 full Kelly）
3. **跨 strategy / 跨資產**——不要單一 strategy all in
4. **準備「**stop everything**」kill switch**
5. **每月做一次 stress test**：「**如果現在跌 30%/5 分鐘會怎樣？**」

**Edward Thorp 在 [Ch 04 推薦書 "A Man for All Markets"](04-categories-walkthrough.md#tier-b傳記--心法) 講過 50 年沒爆**：靠的就是**極度保守的 sizing + 永遠不 violate stop**。

---

## 陷阱 #10：「**我做了 12 週**」就是專家

**症狀**：跑完 12 週路線圖，覺得自己懂量化了，跟人爭論策略。

**根因**：12 週讓你達 **baseline ticket**（[Ch 05](05-learning-path.md) 結論）。**離專家還有 5 年**。

**對策**：

| 階段 | 階段名 | 預期時間 |
|---|---|---|
| 0-12 週 | **Baseline ticket** | 達到 Wall Street junior dev 可選材 |
| 3-12 個月 | **Apprentice** | 有真實 PnL track record |
| 1-3 年 | **Journeyman** | 能跟資深量化討論細節 |
| 3-5 年 | **Expert** | 自己找 alpha，跨 regime 穩定 |
| 5+ 年 | **Master** | Renaissance / Citadel 級 |

**12 週是「**入場**」**，不是「**結業**」。**繼續學、繼續做、繼續輸錢、繼續調整**。

---

## 10 個陷阱速查

| # | 陷阱 | 對策一句話 |
|---|---|---|
| 1 | 💀 dead repo | 看 ⏱️ last update，> 6 個月警惕 |
| 2 | Star 騙人 | 看 5 個指標非 stars |
| 3 | License 沒看 | GPL 不能閉源商用 |
| 4 | Backtest 完美 live 爛 | 14 天 dry-run + walk-forward + 加 slippage |
| 5 | API key 洩漏 | env var + .gitignore + IP whitelist + 不開 withdraw |
| 6 | 抄 strategy 虧錢 | 抄是學習不是 production，alpha 不公開 |
| 7 | 樣本小自信 | 3 個月以前都是 noise，size 不放大 |
| 8 | Fee / funding 忽略 | 永遠配 real fee |
| 9 | Black swan | 永遠 stop loss + Kelly/4 + kill switch |
| 10 | 12 週後變專家 | 12 週是 ticket 不是結業 |

---

## 接下來

➡️ [Chapter 08: 跟其他方法論的整合](08-relation-to-other-methodologies.md)
