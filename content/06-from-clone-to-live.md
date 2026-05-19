[← 回 README](../README.md) · [← Ch 05](05-learning-path.md)

# 第 06 章：從 git clone 到實盤 — 具體 SOP

> **核心句**：12 週路線圖告訴你「**做什麼**」，本章告訴你「**怎麼做**」。每一步都是可以複製貼上的指令——從 `git clone` 到實盤跑出第一筆訂單，不留空白。

---

## SOP 1：環境準備（一次性）

### macOS

```bash
# 1. Homebrew + 必要工具
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install python@3.11 docker git node

# 2. ta-lib (C library 需要先裝)
brew install ta-lib

# 3. Python pip 升級
python3 -m pip install --upgrade pip

# 4. 量化 baseline packages
pip install ccxt pandas numpy matplotlib jupyter ta-lib pandas-ta

# 5. 驗證
python3 -c "import ccxt; print(ccxt.binance().fetch_ticker('BTC/USDT'))"
```

### Linux (Ubuntu / Debian)

```bash
# 1. 系統
sudo apt update && sudo apt install -y python3.11 python3-pip docker.io git curl

# 2. ta-lib
sudo apt install -y build-essential
wget http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz
tar -xzf ta-lib-0.4.0-src.tar.gz
cd ta-lib && ./configure --prefix=/usr && make && sudo make install && cd ..

# 3. Python packages
pip3 install ccxt pandas numpy matplotlib jupyter ta-lib pandas-ta

# 4. 驗證
python3 -c "import ccxt; print(ccxt.binance().fetch_ticker('BTC/USDT'))"
```

### Windows

**不建議**。Windows 量化坑多（ta-lib 編譯、WebSocket 行為差異、Docker 性能）。**用 WSL2 Ubuntu**：

```powershell
# PowerShell admin
wsl --install -d Ubuntu-22.04
```

然後在 WSL 內按 Linux SOP 跑。

---

## SOP 2：第一個 CCXT script

```python
# hello_ccxt.py
import ccxt
import pandas as pd

# 1. 創建 exchange instance（公開資料不用 API key）
binance = ccxt.binance()

# 2. 拉 BTC/USDT 過去 100 根 5m K 線
ohlcv = binance.fetch_ohlcv('BTC/USDT', '5m', limit=100)

# 3. 轉成 DataFrame
df = pd.DataFrame(ohlcv, columns=['ts', 'open', 'high', 'low', 'close', 'volume'])
df['ts'] = pd.to_datetime(df['ts'], unit='ms')

# 4. 顯示
print(df.tail(10))
print(f"當前 BTC 價格：{df['close'].iloc[-1]:.2f} USDT")

# 5. 簡單視覺化
import matplotlib.pyplot as plt
plt.plot(df['ts'], df['close'])
plt.title('BTC/USDT 5m')
plt.xticks(rotation=45)
plt.savefig('btc.png', dpi=100, bbox_inches='tight')
print("圖存到 btc.png")
```

```bash
python3 hello_ccxt.py
```

**第一個成就達成**——你拉到 Binance 即時資料 + 畫出 K 線圖。

---

## SOP 3：Freqtrade 一個完整迴圈

```bash
# 1. Clone
git clone https://github.com/freqtrade/freqtrade.git
cd freqtrade

# 2. 用 Docker（最簡）
docker compose pull
docker compose run --rm freqtrade create-userdir --userdir user_data

# 3. 初始化 config（互動式問題，先選默認）
docker compose run --rm freqtrade new-config --config user_data/config.json

# 4. 下載 90 天歷史資料（Binance BTC/USDT 5m）
docker compose run --rm freqtrade download-data \
  --exchange binance \
  --pairs BTC/USDT ETH/USDT \
  --timeframes 5m \
  --days 90

# 5. 用內建 SampleStrategy 跑 backtest
docker compose run --rm freqtrade backtesting \
  --config user_data/config.json \
  --strategy SampleStrategy \
  --timerange 20251201-20260229

# 6. 看 backtest 結果
docker compose run --rm freqtrade backtesting-show \
  --config user_data/config.json
```

**第二個成就達成**——你跑完了第一個 backtest。

### 結果範例（不一定賺錢）

```
==================== STRATEGY SUMMARY ====================
| Strategy        | Buys | Avg Profit % | Total Profit USDT |
| SampleStrategy  | 142  | -0.31        | -42.15             |
==========================================================
```

**正常**——SampleStrategy 不是設計來賺錢的，是教學用。

---

## SOP 4：寫第一個自己的 strategy

新檔案 `user_data/strategies/MyFirstStrategy.py`：

```python
from freqtrade.strategy import IStrategy
from pandas import DataFrame
import talib.abstract as ta

class MyFirstStrategy(IStrategy):
    INTERFACE_VERSION = 3
    timeframe = '5m'

    # 風險參數
    minimal_roi = {
        "0": 0.02,   # 開倉後就 +2% 平
        "30": 0.01,  # 30 分鐘後 +1% 平
        "60": 0      # 60 分鐘後 break-even 平
    }
    stoploss = -0.05  # 5% 止損

    # 訊號邏輯
    def populate_indicators(self, df: DataFrame, metadata: dict) -> DataFrame:
        df['rsi'] = ta.RSI(df, timeperiod=14)
        df['ema_fast'] = ta.EMA(df, timeperiod=9)
        df['ema_slow'] = ta.EMA(df, timeperiod=21)
        return df

    def populate_entry_trend(self, df: DataFrame, metadata: dict) -> DataFrame:
        df.loc[
            (df['rsi'] < 30) &              # RSI 超賣
            (df['ema_fast'] > df['ema_slow']) &  # 但短均線在上（趨勢仍多）
            (df['volume'] > 0),             # 有量
            'enter_long'
        ] = 1
        return df

    def populate_exit_trend(self, df: DataFrame, metadata: dict) -> DataFrame:
        df.loc[
            (df['rsi'] > 70),  # RSI 超買就平
            'exit_long'
        ] = 1
        return df
```

跑：

```bash
docker compose run --rm freqtrade backtesting \
  --config user_data/config.json \
  --strategy MyFirstStrategy \
  --timerange 20251201-20260229
```

**第三個成就達成**——你寫了第一個自己的 strategy。

### Hyperopt 自動找最佳參數

```bash
docker compose run --rm freqtrade hyperopt \
  --strategy MyFirstStrategy \
  --hyperopt-loss SharpeHyperOptLoss \
  --spaces buy sell \
  --epochs 100
```

跑完看哪組參數 Sharpe 最高。

---

## SOP 5：Dry-run 7 天（模擬實盤）

修改 `user_data/config.json`：

```json
{
    "dry_run": true,
    "dry_run_wallet": 1000,
    "stake_currency": "USDT",
    "stake_amount": 100,
    "exchange": {
        "name": "binance",
        "key": "",
        "secret": "",
        "ccxt_config": {},
        "pair_whitelist": ["BTC/USDT", "ETH/USDT"]
    }
}
```

跑：

```bash
docker compose up -d
docker compose logs -f freqtrade
```

**Telegram bot 加進來**（推薦）：

```json
{
    "telegram": {
        "enabled": true,
        "token": "YOUR_BOT_TOKEN",
        "chat_id": "YOUR_CHAT_ID"
    }
}
```

每筆假交易都 Telegram 通知你。

**第四個成就**——你的 strategy 24/7 跑在模擬市場上。

---

## SOP 6：實盤前 hard checklist

**真實盤前必過**：

```
□ Phase 1：API 安全
  □ 開新交易所子帳號（不用主帳號）
  □ API key 啟用 "Enable Trading"
  □ API key **絕對不開** "Enable Withdrawal"
  □ API key 開 IP whitelist（只限你 server IP）
  □ Master account 開 2FA

□ Phase 2：資金紀律
  □ 用「輸完不會痛」的金額（< 1 個月薪水）
  □ 第一個月最大 stake_amount 不超過 $50
  □ 開 hard daily stop loss (-2%)
  □ 開 hard weekly stop loss (-5%)

□ Phase 3：監控
  □ Telegram bot 通知所有交易
  □ 看得到 Sentry / errors 監控
  □ 一鍵 kill switch（停所有 strategy）
  □ 雲端 server 不在自己電腦（電腦關機別影響）

□ Phase 4：對照
  □ 同一個 strategy 同時在 dry-run + live 跑（看差異）
  □ 每天看 live PnL vs dry-run PnL
  □ 差超過 0.5% / day 就停下調查

□ Phase 5：禁忌
  □ 第一個月絕不上槓桿（leverage = 1）
  □ 不做 short
  □ 不做 options
  □ 不開合約
  □ 不 revenge trade
```

任一條沒過，**回去 dry-run 再 7 天**。

---

## SOP 7：實盤啟動

換 config：

```json
{
    "dry_run": false,
    "dry_run_wallet": 0,
    "stake_currency": "USDT",
    "stake_amount": 50,
    "max_open_trades": 2,
    "exchange": {
        "name": "binance",
        "key": "YOUR_API_KEY",
        "secret": "YOUR_API_SECRET",
        "pair_whitelist": ["BTC/USDT", "ETH/USDT"]
    },
    "telegram": {
        "enabled": true,
        "token": "...",
        "chat_id": "..."
    }
}
```

```bash
docker compose up -d
docker compose logs -f freqtrade
```

**第一筆真實單成交時**：
1. 截圖留念
2. 不要看 PnL（會分心）
3. 繼續日常工作

---

## SOP 8：監控與 review

### 每日 5 分鐘

- [ ] 看 Telegram log
- [ ] 確認 bot 還在跑
- [ ] PnL vs dry-run 差異

### 每週 1 小時

- [ ] 把週成交記錄 export
- [ ] 看 Sharpe / win rate / max drawdown
- [ ] 對比 BTC 走勢，判斷 strategy 在什麼 regime work
- [ ] **拒絕 over-fitting 衝動**——不要因為一週虧錢就大改

### 每月 4 小時

- [ ] 完整 retro
- [ ] 對照 backtest 過去 30 天，看 live 跟 backtest 差距
- [ ] 評估 strategy 是否要 retire / iterate
- [ ] 跟 community 分享（不要 share 太多）

---

## 從 SOP 看 Jason 推文的核心

把 SOP 1-8 跑完，你會明白為何 Jason 說「**3 個月**」、「**絕大多數人卡在這一步**」：

- SOP 1（環境）：1 週
- SOP 2-3（CCXT + Freqtrade hello world）：1-2 週
- SOP 4（第一個 strategy）：2 週
- SOP 5（dry-run 7 天）：1 週
- SOP 6（checklist）：1 週
- SOP 7-8（實盤啟動 + 監控）：4 週 + 持續

**3 個月剛好**。Jason 不誇張。

---

## SOP 失敗時的回滾

| 失敗 | 回滾步驟 |
|---|---|
| Phase 1 setup 卡住 | 用 GitHub Codespaces 雲端跑 |
| ta-lib 裝不起來 | 改用 pandas-ta |
| Docker 跑不動 | 直接 `pip install freqtrade` |
| Backtest 結果太爛 | 不是你問題——SampleStrategy 就這樣 |
| Dry-run 一直虧 | 換 strategy + 換時段 |
| Live API key 被鎖 | 不要慌——換 IP / contact support |
| 實盤虧錢 | **stop loss 觸發就停** |

---

## 接下來

➡️ [Chapter 07: 開源工具的陷阱](07-pitfalls.md) — 別這樣用開源工具
