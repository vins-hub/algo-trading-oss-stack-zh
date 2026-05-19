[← 回 README](../README.md) · [← Ch 00](00-original-tweet.md)

# 第 01 章：真正的門檻

> **核心句**：量化交易的門檻不在數學、不在進對沖基金、不在「策略夠不夠好」。**門檻在「你知不知道工具」+「你願不願意花 3 個月跑通」**。這兩道門大多數人都過不去——不是過不去，是**根本不知道有這個門**。

---

## Jason 的核心論點（拆解）

Jason 用一句話把量化交易的世界分成兩種人：

> **「我沒在做交易」的人不會去搜，「我在做交易」的人在交學費。**

這句話揭示**整個量化開源生態的隱形知識斷層**：

```
                       量化交易世界
        ┌──────────────────────────────────────────┐
        │                                          │
        │   90% 沒在做交易的人                       │
        │   ↓                                      │
        │   不會去搜 GitHub                          │
        │   不知道這 109 個 repo 存在                 │
        │   想做也不知道從哪開始                      │
        │                                          │
        ├──────────────────────────────────────────┤
        │                                          │
        │   9% 在做交易但「自己造」的人               │
        │   ↓                                      │
        │   付錢給課程、寫自家 backtester             │
        │   重新發明 109 個輪子                       │
        │   「交學費」                               │
        │                                          │
        ├──────────────────────────────────────────┤
        │                                          │
        │   1% 知道並用了開源生態的人                  │
        │   ↓                                      │
        │   站在 109 個巨人肩膀上                     │
        │   3 個月跑通整套                           │
        │   開始實際做交易/賺錢/學習                   │
        │                                          │
        └──────────────────────────────────────────┘
```

---

## 三道隱形門檻

### 門檻 #1：**「我不知道這些工具存在」**

這是 Jason 文中**第一道**也是**最大**的門檻。

絕大多數人對量化的印象是：

| 想像中的量化 | 實際的開源量化 |
|---|---|
| 數學博士 + Wall Street | 任何能 git clone 的人 |
| 內部 trading system 神祕 | 109 個開源項目可選 |
| 需要億級資金 | 1000 USD 開戶就能跑 |
| 需要 Bloomberg terminal | CCXT + 任一交易所 API key |
| 自己寫 backtester 是常態 | Freqtrade 48K stars 拿來就用 |
| 高頻交易 = NASA 級別工程 | hftbacktest 3.9K stars 開源 |

**99% 的人沒看過開源生態這一邊**，於是停留在「**想像中的量化**」，覺得自己**不配**。

### 門檻 #2：**「我以為要從數學開始」**

Jason 戳破的第二個迷思：

> **「算法交易的真正難點不在數學。**
> **倉庫裡 Top 10 的項目，大部分核心代碼不到 5 萬行。**
> **對沖基金給同樣的活付 200 萬美元年薪。**
> **差距不在算法。」**

| 過去的 narrative | Jason 的觀察 |
|---|---|
| 量化要懂 stochastic calculus、Black-Scholes、PDE | 看 19 本 books 裡的 3 本就有 baseline |
| HFT 需要 PhD-level math | hftbacktest 5 萬行不到 |
| 對沖基金有「祕方」 | Top 10 項目都是開源的「祕方」|

**「不夠數學」是擋住自己的藉口**——實際上 Top 10 開源項目的數學深度已經高於 90% 量化從業者需要的。

### 門檻 #3：**「跑通整套要 3 個月」**

Jason 的最關鍵診斷：

> **「絕大多數人卡在這一步，然後轉去做別的。」**

「**卡在 3 個月**」是真正過濾人的門檻。原因：

1. **沒有立即回報**：3 個月跑工具棧不會賺到一分錢
2. **沒有 milestone**：不像 leet code 那樣每天能解題刷成就
3. **沒有 community visible progress**：不像寫部落格能 share
4. **多個系統交織**：CCXT 卡住→看 Freqtrade→backtest 出錯→改 strategy→指標庫不對→...
5. **學習曲線陡**：前 2 個月感覺自己在退步

**這 3 個月是「**篩子**」**——99% 的人卡在這裡轉去做別的（炒股 / DeFi / NFT / 創業）。

熬過去的 1%，**真的能做出可以 production 的東西**。

---

## 為何「**護城河被填平**」是個 underappreciated 觀察

Jason 最有洞察的一句：

> **「華爾街用了 30 年建起來的護城河，被 GitHub 用 109 個 repo 填平了。」**

這跟 [Garry Tan 的「**90% test coverage 從奢侈變星期二**」](https://github.com/vins-hub/garrytan-complexity-ratchet-zh) 是同一類洞察：

| 領域 | 過去護城河 | 現在被誰填平 |
|---|---|---|
| 量化交易 | Wall Street 30 年內部系統 | GitHub 109 個 repo |
| 90% 測試覆蓋率 | 航太 / 醫材獨享奢侈 | AI agent doesn't experience effort |
| 互動式文件 | 設計師 + 前端工程師團隊 | LLM + "structure as HTML" prompt |
| Production agent | LLM ops 大廠 know-how | 12-factor agents 公開方法論 |

**這些都是「**結構性 leverage 從少數人手裡被 commoditize 到任何人**」**。

**識別這種轉折點 + 立刻動手**，是 2026 個體開發者最大的 alpha source。

---

## 對「**沒在做交易但好奇**」的人的建議

Jason 推文後半段對這類人特別重要：

> **「我沒在做交易」的人不會去搜**

如果你看完這條推文 **第一次知道有這些工具**，那本指南就是寫給你的。

接下來該做的 3 件事（按 Jason 原版路徑）：

1. **去 [PlaceNL2026/best-of-algorithmic-trading](https://github.com/PlaceNL2026/best-of-algorithmic-trading) star + 瀏覽一遍**——重點不是記住所有項目，是**讓 GitHub 演算法之後推類似的 repo 給你**
2. **從 19 本 books 裡挑 1 本**，下載讀完——對量化建立 first principle 思維
3. **跑通 Freqtrade 的 demo strategy**——體驗「**從 git clone 到 backtest 結果**」的完整 loop

做完這 3 件，你**已經贏過 99% 的人**——因為 99% 的人**到第 1 步就停了**。

---

## 對「**正在做交易但自己造輪子**」的人的建議

如果你已經在寫自家 backtester / 自家 indicator library / 自家 exchange wrapper，**先停下來問**：

| 你寫的東西 | 對應開源項目 | 你寫的能贏它嗎？ |
|---|---|---|
| Exchange API wrapper | CCXT 42K stars / 880 contributors | 99% 答案是不能 |
| Backtester | Freqtrade / Jesse / Lean | 99% 答案是不能 |
| Indicator library | ta-lib / pandas-ta | 99% 答案是不能 |
| Live deploy framework | Hummingbot / Freqtrade | 99% 答案是不能 |
| HFT 引擎 | hftbacktest | 99% 答案是不能 |

**如果答案都是「不能」**：把你的時間從「**寫工具**」轉到「**寫策略**」。

**Jason 的核心 leverage 觀察**：你寫的工具 vs 開源項目 = **你獨人 vs 880 個 contributors × 10 年**。**這個賭注你贏不了**。

---

## 為何「**3 個月跑通整套**」是值得的

最後一個常見問題：「**3 個月不寫策略，我能賺什麼？**」

回答：**這 3 個月你不是在賺錢，是在拿「**Wall Street 30 年護城河**」的 access ticket**。

過了這 3 個月，你的能力 = Wall Street 一個 quant developer 的 baseline。**但你的成本是 0**（vs 對沖基金付 $200 萬）。

對沖基金的 alpha 來自：
1. 工具棧（過 GitHub access 後 = 平起平坐）
2. 資料（部分可以付費買到）
3. 資金（你贏不了，但不需要 size 才有 alpha）
4. **執行能力 + 風險紀律**（這才是真正差距）

**3 個月跑通工具棧，等於把 (1) 拉到 par。剩下 (2)(3)(4) 是另一個故事**。

---

## 本章小結

| 觀念 | 為何重要 |
|---|---|
| 三道隱形門檻（不知道 / 以為要數學 / 3 個月卡住） | 自我診斷你在哪一道 |
| 「護城河被填平」是時代信號 | 識別 + 動手 |
| 對「沒做交易」的建議：3 件事 | 立即可執行 |
| 對「在做交易」的建議：停止造輪子 | 重新分配時間 |
| 3 個月 = Wall Street quant baseline ticket | 投資 ROI 框架 |

---

## 接下來

➡️ [Chapter 02: 工具棧全景 — 109 個 repo / 7 類目 / 310K stars 地圖](02-stack-overview.md)
