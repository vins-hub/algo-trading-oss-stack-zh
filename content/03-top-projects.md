[← 回 README](../README.md) · [← Ch 02](02-stack-overview.md)

# 第 03 章：7 個必裝核心 Repo 深度導讀

> **核心句**：109 個 repo 不是要你都用。**80/20 法則**：7 個 repo 涵蓋你 90% 的需求。本章把這 7 個拆透——它們的角色、何時用、怎麼起步、何時遇到限制。

---

## 7 個必裝清單

| # | Repo | 角色 | 一句話 |
|---|---|---|---|
| 1 | **CCXT** | API 層 | 連 100+ 交易所的統一介面 |
| 2 | **Freqtrade** | Crypto 全棧 bot | 寫策略 → 回測 → 實盤一條龍 |
| 3 | **Hummingbot** | MM / HFT 框架 | 做市、高頻、grid 專用 |
| 4 | **QuantConnect Lean** | Production 引擎 | 真正能上實盤的 |
| 5 | **Jesse** | 簡潔 Python bot | API 比 Freqtrade 乾淨 |
| 6 | **ta-lib / pandas-ta** | 指標層 | 200+ 技術指標 |
| 7 | **hftbacktest** | HFT 回測 | Rust，模擬訂單簿微結構 |

---

## #1 CCXT — API 層的「**沒它寸步難行**」

### 基本資料

- **GitHub**：[ccxt/ccxt](https://github.com/ccxt/ccxt)
- **Stars**：42K (🥇46)
- **Contributors**：880+
- **License**：MIT（可商用）
- **語言**：Python / Node.js / PHP / TypeScript
- **支援交易所**：100+ 個（Binance / Coinbase / OKX / Bybit / Bitfinex / Gate / ...）

### 核心價值

把 100+ 個各自 API 不同的交易所，**抽象成一個統一介面**：

```python
import ccxt

# 所有交易所共用同一個 API
binance = ccxt.binance({'apiKey': '...', 'secret': '...'})
okx = ccxt.okx({'apiKey': '...', 'secret': '...'})
gate = ccxt.gate({'apiKey': '...', 'secret': '...'})

# 統一介面：拉 OHLCV
ohlcv = binance.fetch_ohlcv('BTC/USDT', '5m', limit=100)
ohlcv = okx.fetch_ohlcv('BTC/USDT', '5m', limit=100)
# 同一格式輸出：[timestamp, open, high, low, close, volume]

# 統一介面：下單
order = binance.create_limit_buy_order('BTC/USDT', 0.001, 50000)
order = okx.create_limit_buy_order('BTC/USDT', 0.001, 50000)
```

### 起步 SOP

```bash
pip install ccxt
```

```python
import ccxt
exchange = ccxt.binance()  # 公開 endpoint 不用 key
ticker = exchange.fetch_ticker('BTC/USDT')
print(ticker['last'])  # 立即看到 BTC 價格
```

5 行 code 抓到任何交易所價格。**寸步難行的 first step 完成**。

### 何時要超越 CCXT

| 情境 | 為何 CCXT 不夠 |
|---|---|
| **HFT（< 50ms 延遲）** | CCXT 每筆 call 有 wrapper 開銷，原生 WS 快 |
| **交易所獨特功能** | Binance Earn / Margin Cross / Vault 等 CCXT 沒涵蓋 |
| **超大規模 order routing** | 自家 client 更可控 |
| **完全 deterministic 行為** | CCXT update 改 API contract 偶有 |

**90% 場景 CCXT 夠用**。剩下 10% 是 trade off。

---

## #2 Freqtrade — 最熱門的全棧 crypto bot

### 基本資料

- **GitHub**：[freqtrade/freqtrade](https://github.com/freqtrade/freqtrade)
- **Stars**：48K (🥇33) — **best-of 列表 stars 第一**
- **Contributors**：390+
- **License**：GPL-3.0（fork 也要開源）
- **語言**：Python

### 核心價值

**一個 framework 涵蓋整個 trading workflow**：

```
Strategy (你的 Python class)
  ↓
Backtest（用歷史 OHLCV）
  ↓
Hyperopt（自動參數優化）
  ↓
Dry-run（用真實 live 但不下真單）
  ↓
Live trade（用 CCXT 接交易所）
  ↓
Telegram / Discord bot 監控
```

### 起步 SOP（Jason 推文裡建議的「跑通一個 demo」就指這個）

```bash
# 1. Clone
git clone https://github.com/freqtrade/freqtrade.git
cd freqtrade

# 2. Setup (用 Docker 最簡單)
docker compose up -d

# 3. 下載歷史資料
docker compose exec freqtrade freqtrade download-data --exchange binance --timeframes 5m --days 90

# 4. 跑 demo backtest（內建 SampleStrategy）
docker compose exec freqtrade freqtrade backtesting --strategy SampleStrategy

# 5. 看結果
docker compose exec freqtrade freqtrade backtesting-show
```

**< 30 分鐘從 0 到看到 backtest 結果**。完成這個的人已贏過 99% 沒做過的人。

### Strategy 範例（一個完整 strategy）

```python
from freqtrade.strategy import IStrategy
from pandas import DataFrame
import talib.abstract as ta

class MyFirstStrategy(IStrategy):
    timeframe = '5m'
    minimal_roi = {"0": 0.02}  # 2% 平倉
    stoploss = -0.10  # -10% 止損
    
    def populate_indicators(self, df: DataFrame, metadata: dict) -> DataFrame:
        df['rsi'] = ta.RSI(df, timeperiod=14)
        df['ema_short'] = ta.EMA(df, timeperiod=12)
        df['ema_long'] = ta.EMA(df, timeperiod=26)
        return df

    def populate_entry_trend(self, df: DataFrame, metadata: dict) -> DataFrame:
        df.loc[
            (df['rsi'] < 30) & (df['ema_short'] > df['ema_long']),
            'enter_long'
        ] = 1
        return df

    def populate_exit_trend(self, df: DataFrame, metadata: dict) -> DataFrame:
        df.loc[df['rsi'] > 70, 'exit_long'] = 1
        return df
```

**40 行 code 一個完整可 backtest 的 strategy**。

### 何時不該用 Freqtrade

| 情境 | 替代方案 |
|---|---|
| **Stocks / Futures / Options** | Lean（Freqtrade 只支援 crypto）|
| **Market making** | Hummingbot（MM 專用）|
| **< 1 second 延遲** | hftbacktest + 自家 engine |
| **想用 C# / .NET** | Lean / StockSharp |
| **想閉源商用** | Freqtrade GPL-3.0 不允許 |

---

## #3 Hummingbot — MM / HFT / Grid 框架

### 基本資料

- **GitHub**：[hummingbot/hummingbot](https://github.com/hummingbot/hummingbot)
- **Stars**：18K (🥇32)
- **Contributors**：310+
- **License**：Apache-2.0（商用友善）
- **語言**：Python（Cython 加速）

### 核心價值

**Market making 與 high-frequency strategy 的官方 framework**：

- Pure Market Making（PMM）：你給 spread、你給 order size，bot 自動掛兩邊
- Cross-exchange Market Making：抓 A 交易所跟 B 交易所差價
- Arbitrage：穩定的三角套利、跨交易所套利
- Grid trading：自動網格
- AMM / DEX 整合

### 為何 Freqtrade 不夠？

Freqtrade 是 **directional bot**（看漲做多、看跌做空）。
Hummingbot 是 **non-directional MM bot**（兩邊都掛、賺 spread）。

**完全不同的 alpha 來源、完全不同的工程考量**：

| Freqtrade | Hummingbot |
|---|---|
| 預測方向 | 不預測方向 |
| 1 分鐘 K 線 OK | 需要 100ms 級訂單管理 |
| Backtest 比較簡單 | 需要 orderbook replay |
| 風險：方向錯 | 風險：庫存累積 + adverse selection |

### 起步 SOP

```bash
docker run -it --name hummingbot \
  -v $(pwd)/conf:/home/hummingbot/conf \
  -v $(pwd)/logs:/home/hummingbot/logs \
  hummingbot/hummingbot
```

進入 Hummingbot console 後：

```
>>> create
>>> pure_market_making
... 跟著 prompt 設 spread / order size / inventory target
>>> start
```

bot 自動在你選的交易所兩邊掛單。

### 你需要做的功課

- **理解 inventory risk**：MM 累積錯邊庫存會被 squeeze
- **理解 adverse selection**：對手有資訊優勢時你被吃
- **設好 spread**：太緊吃不到、太寬被人吃
- **設好 inventory target**：偏離時自動調整 quote

**MM 賺錢看似簡單（spread × volume），實際工程細節很多**——Hummingbot 把這些 plumbing 都做了，你專注 strategy parameter。

---

## #4 QuantConnect Lean — Production 級引擎

### 基本資料

- **GitHub**：[QuantConnect/Lean](https://github.com/QuantConnect/Lean)
- **Stars**：18K (🥈30)
- **Contributors**：230+
- **License**：Apache-2.0
- **語言**：Python + C#（hybrid）

### 核心價值

**真正能上 production 的全市場引擎**：

| 資產類型 | Freqtrade | Hummingbot | Lean |
|---|---|---|---|
| Crypto | ✅ | ✅ | ✅ |
| Stocks | ❌ | 部分 | ✅ |
| Futures | ❌ | ❌ | ✅ |
| Options | ❌ | ❌ | ✅ |
| Forex | ❌ | ❌ | ✅ |
| CFDs | ❌ | ❌ | ✅ |

### 為何 Jason 特別點名「**真正能上實盤的那一個**」

因為 Lean 不只是 backtester，是 **QuantConnect 公司用來跑客戶 production 策略的真實引擎**。

- 接很多 broker（Interactive Brokers / TradeStation / OANDA / Coinbase / Binance / ...）
- 真實 order execution
- 真實 portfolio management
- Risk management
- 可以 deploy 到 QC cloud 或自家 server

### 起步 SOP

```bash
# 1. Install .NET 6
# 2. Clone
git clone https://github.com/QuantConnect/Lean.git
cd Lean

# 3. 編譯
dotnet build

# 4. 跑內建 algorithm
dotnet QuantConnect.Lean.Launcher.dll
```

或用 QC Cloud 線上版（不裝本地）。

### Strategy 範例（C#）

```csharp
public class MyAlgorithm : QCAlgorithm
{
    public override void Initialize()
    {
        SetStartDate(2020, 1, 1);
        SetCash(100000);
        AddEquity("SPY", Resolution.Daily);
    }

    public override void OnData(Slice data)
    {
        if (!Portfolio.Invested)
        {
            SetHoldings("SPY", 1.0);
        }
    }
}
```

或 Python：

```python
class MyAlgorithm(QCAlgorithm):
    def Initialize(self):
        self.SetStartDate(2020, 1, 1)
        self.SetCash(100000)
        self.AddEquity("SPY", Resolution.Daily)
        
    def OnData(self, data):
        if not self.Portfolio.Invested:
            self.SetHoldings("SPY", 1.0)
```

### 學習曲線警告

Lean 比 Freqtrade 陡。**先用 Freqtrade 跑通 1-2 個 crypto 策略，再考慮 Lean**。Jason 推文順序也是這樣排的。

---

## #5 Jesse — 簡潔 API 的 Python bot

### 基本資料

- **GitHub**：[jesse-ai/jesse](https://github.com/jesse-ai/jesse)
- **Stars**：7.6K (🥈22)
- **Contributors**：53
- **License**：MIT（可商用）
- **語言**：Python

### 跟 Freqtrade 的對比

| 維度 | Freqtrade | Jesse |
|---|---|---|
| Stars | 48K | 7.6K |
| License | GPL-3.0 | **MIT** |
| API 風格 | 框架式（implement IStrategy）| 函式式（更 Pythonic）|
| Community | 大 | 小但活躍 |
| Doc | 完整 | 完整 |
| Backtest | 有 | 有 |
| Live | 有 | 有 |
| 商業版 | Cloud（付費）| Pro（付費）|

### 何時選 Jesse 而非 Freqtrade

- **想閉源商用**：Jesse MIT, Freqtrade GPL-3.0
- **喜歡更 Pythonic 的 API**：Jesse strategy 像普通 Python class
- **想用 Jesse 的 hyperparameter optimization GUI**

### 起步 SOP

```bash
pip install jesse
jesse create-project my-bot
cd my-bot
jesse backtest 2021-01-01 2021-12-31
```

---

## #6 ta-lib / pandas-ta — 指標層

### ta-lib

- **GitHub repo**：Python wrapper [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python)
- 原 C 庫：1990s 寫的，**業界 de facto standard**
- 200+ 指標（RSI / MACD / EMA / Bollinger / ADX / Ichimoku / Heikin-Ashi / Stochastic / ...）

```python
import talib
import numpy as np

close = np.array([42, 43, 44, 45, 46, ...])
rsi = talib.RSI(close, timeperiod=14)
macd, signal, hist = talib.MACD(close)
upper, middle, lower = talib.BBANDS(close, timeperiod=20)
```

**速度極快**（C extension），production 首選。

**痛點**：Windows 安裝麻煩，要先 build C library。

### pandas-ta

- **GitHub repo**：[twopirllc/pandas-ta](https://github.com/twopirllc/pandas-ta)
- Pure Python，無 C 依賴
- 直接 work 在 pandas DataFrame
- 200+ 指標
- API 更現代化

```python
import pandas as pd
import pandas_ta as ta

df = pd.DataFrame({'close': [42, 43, 44, 45, 46, ...]})
df.ta.rsi(append=True)  # 直接 append 到 df
df.ta.macd(append=True)
df.ta.bbands(append=True)
```

**速度比 ta-lib 慢（Python）但開發體驗好**。

### 怎麼選

| 場景 | 推薦 |
|---|---|
| Production / HFT | ta-lib |
| Research / prototype | pandas-ta |
| 跑 backtest 大數據 | ta-lib |
| Windows 不想編譯 | pandas-ta |
| Freqtrade 預設 | ta-lib（freqtrade 內建支援）|

---

## #7 hftbacktest — HFT / MM 回測引擎

### 基本資料

- **GitHub**：[nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest)
- **Stars**：3.9K (🥈20, ➕ 新加入)
- **Contributors**：25
- **License**：MIT
- **語言**：Rust + Python binding

### 核心價值

**模擬 order book 微結構**——比 OHLCV 級回測精細 1000 倍。

| 一般 backtester（Freqtrade / Lean）| hftbacktest |
|---|---|
| K 線 1m / 5m / 1h | Tick-level / nanosecond |
| 假設 fill 在 close | 模擬真實 order matching |
| 不考慮 queue position | 模擬 FIFO queue |
| 不考慮 maker/taker | 模擬 maker rebate / taker fee |
| 不考慮 latency | 模擬網路延遲 |
| 不考慮 partial fill | 模擬 partial fill |

### 為何 HFT / MM 需要這個

| 一般 strategy | HFT / MM strategy |
|---|---|
| 一天 5-10 筆 | 一秒 5-10 筆 |
| 容忍 0.05% slippage | 0.001% slippage 影響 PnL 30% |
| Sharpe 1.5 算好 | Sharpe < 3 不值得做 |
| Backtest 1 年 OK | 需要 tick replay 至少 30 天 |

**HFT / MM 的成敗在微結構**，OHLCV 回測完全測不到。**hftbacktest 是 open-source 版「真實級」回測**。

### 起步門檻

- 需要 Rust 環境
- 需要 tick-level 資料（Binance 提供，但 GB 級資料下載 + 儲存）
- 學習曲線陡

**不是新手第一個工具**。先把 Freqtrade / Hummingbot 跑通，**真的要做 HFT / MM 才碰 hftbacktest**。

---

## 7 個 repo 的學習順序

```
Week 1:    CCXT          (連通性，立刻能拉到 data)
Week 2-3:  ta-lib/pandas (指標，建立 signal 思維)
Week 4-5:  Freqtrade     (策略全棧，第一個完整 loop)
Week 6-7:  Jesse         (替代 framework，比較 API 哲學)
Week 8-10: QC Lean       (多市場、production)
Week 11+:  Hummingbot    (MM / 進階場景)
Week 12+:  hftbacktest   (HFT / 微結構 / 進階)
```

按這個順序學，每一步都建立在前一步的基礎上。

---

## 本章小結

| Repo | 何時必裝 | 何時跳過 |
|---|---|---|
| CCXT | **永遠裝**（連通性基礎）| 只用單一交易所 + 要極致性能 |
| Freqtrade | **第一個** | 只做 stocks / 想閉源商用 |
| Hummingbot | 想做 MM / HFT 時 | 純 directional strategy |
| QC Lean | 想做 production / 多市場時 | 純 crypto 業餘玩家 |
| Jesse | 想閉源商用 / 喜歡簡潔 API | Freqtrade 已熟 |
| ta-lib / pandas-ta | **永遠裝**（指標基礎）| 完全純自寫指標 |
| hftbacktest | HFT / MM 進階 | 一般 directional |

---

## 接下來

➡️ [Chapter 04: 7 個類目逐一走過](04-categories-walkthrough.md) — 把剩下 102 個 repo 也掃一遍
