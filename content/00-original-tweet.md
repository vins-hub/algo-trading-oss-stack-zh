[← 回 README](../README.md)

# 第 00 章：Jason Zhu 推文原文完整對照

> 來源：[@GoSailGlobal/status/2055809919903998093](https://x.com/gosailglobal/status/2055809919903998093)
> 發表：2026-05-17 8:37 AM · 33.7K views
> 作者：**Jason Zhu**（Cursor-certified 出海獨立開發者）
> 抓取方式：`gstack/browse` headless Chromium 實際載入

---

## 推文原文（簡體中文）

> **Jason Zhu @GoSailGlobal**
>
> 量化交易这件事 / 90% 的人以为门槛在「进对冲基金」
> 真正的门槛在「你知不知道有哪些开源工具」
>
> GitHub 上有一份榜单 ：best-of-algorithmic-trading
> 109 个开源项目 / 310K star 合计
> 基本覆盖了对冲基金 10 年前花几百万买的整套工具栈
>
> · **开源 trading 项目已经不是「玩具」**
> CCXT 42K star ：一个 API 通吃 100+ 个交易所
> Freqtrade 48K star ：策略 / 回测 / 实盘部署一体化
> Hummingbot 18K star ：做市 / 高频 / 网格全在里面
> QuantConnect Lean 18K star ：Python + C# 量化引擎 / 真正能上生产
>
> 10 年前
> QuantConnect Lean 这种东西 / 一个对冲基金内部要 10 个工程师 2 年才能搭出来
> **现在**
> **git clone 一行**
>
> · **你最大的瓶颈 / 是你不知道有这些工具**
> 跟「策略不够好」关系不大
>
> 仓库分 7 个类目 / 一次性把这个赛道整理透了
> Bots & Frameworks（23 个）
> Libraries & API（28 个）
> Technical Analysis & Indicators（10 个）
> Books（19 本）
> YouTube（10 个频道）
> Courses（8 个课程）
> Communities（3 个社区）
>
> **你以为你在「研究策略」**
> **实际上你在「重新发明轮子」**
> **这 109 个轮子已经造好了**
>
> · 算法交易的真正难点不在数学
> 仓库里 Top 10 的项目 / 大部分核心代码不到 5 万行
> 对冲基金给同样的活付 200 万美元年薪
> 差距不在算法
> **在「你愿不愿意花 3 个月把这套工具栈跑通」**
> 绝大多数人卡在这一步 / 然后转去做别的
>
> · 值得 star 的几个核心项目
> 撸代码先从这几个开始
> CCXT（API 层）：所有交易所统一接口 / 没它你寸步难行
> Freqtrade / Jesse / Hummingbot（策略层）：选一个最适合你的语言生态
> QuantConnect Lean（生产级引擎）：真正能上实盘的那一个
> ta-lib / pandas-ta（指标层）：技术指标 90% 都现成
>
> **学习路径**
> 先看 Books（19 本里挑 3 本基础）
> 跑通 Freqtrade 一个 demo 策略
> 读 CCXT 文档接一个交易所
> 再考虑要不要写自己的策略
>
> · **量化交易的开源化 / 是过去 10 年金融行业最大的悄然变革**
> **华尔街用了 30 年建起来的护城河 / 被 GitHub 用 109 个 repo 填平了**
> 但绝大多数人不知道这件事
> 因为「我没在做交易」的人不会去搜
> **「我在做交易」的人在交学费**
>
> · **链接 github.com/PlaceNL2026/best-of-algorithmic-trading**
> 这个仓库收藏 / 接下来 6 个月你会反复用到

---

## 繁體中文版（逐段對照）

> 量化交易這件事 — 90% 的人以為門檻在「進對沖基金」
> 真正的門檻在「你知不知道有哪些開源工具」
>
> GitHub 上有一份榜單：[best-of-algorithmic-trading](https://github.com/PlaceNL2026/best-of-algorithmic-trading)
> **109 個開源項目 / 310K stars 合計**
> 基本覆蓋了對沖基金 10 年前花幾百萬買的整套工具棧

### · 開源 trading 項目已經不是「玩具」

- **CCXT**（42K stars）：一個 API 通吃 100+ 個交易所
- **Freqtrade**（48K stars）：策略 / 回測 / 實盤部署一體化
- **Hummingbot**（18K stars）：做市 / 高頻 / 網格全在裡面
- **QuantConnect Lean**（18K stars）：Python + C# 量化引擎 / 真正能上生產

> 10 年前
> QuantConnect Lean 這種東西，一個對沖基金內部要 **10 個工程師 × 2 年**才能搭出來
>
> **現在 → `git clone` 一行**

### · 你最大的瓶頸是你不知道有這些工具

跟「**策略不夠好**」關係不大。

倉庫分 7 個類目，一次性把這個賽道整理透了：

| 類目 | 項目數 |
|---|---|
| Bots & Frameworks | 23 |
| Libraries & API | 28 |
| Technical Analysis & Indicators | 10 |
| Books | 19 |
| YouTube | 10 |
| Courses | 8 |
| Communities | 3 |

> **你以為你在「**研究策略**」**
> **實際上你在「**重新發明輪子**」**
> **這 109 個輪子已經造好了**

### · 算法交易的真正難點不在數學

倉庫裡 Top 10 的項目，**大部分核心代碼不到 5 萬行**。
對沖基金給同樣的活付 **200 萬美元年薪**。
差距不在算法。
**在「你願不願意花 3 個月把這套工具棧跑通」**。
絕大多數人卡在這一步，然後轉去做別的。

### · 值得 star 的核心項目

擼代碼先從這幾個開始：

| 層次 | 推薦項目 | 為何 |
|---|---|---|
| **API 層** | CCXT | 所有交易所統一介面，沒它你寸步難行 |
| **策略層** | Freqtrade / Jesse / Hummingbot | 選一個最適合你的語言生態 |
| **生產級引擎** | QuantConnect Lean | 真正能上實盤的那一個 |
| **指標層** | ta-lib / pandas-ta | 技術指標 90% 都現成 |

### 學習路徑（Jason 原版）

```
1. 先看 Books（19 本裡挑 3 本基礎）
2. 跑通 Freqtrade 一個 demo 策略
3. 讀 CCXT 文檔接一個交易所
4. 再考慮要不要寫自己的策略
```

### · 量化交易的開源化是過去 10 年金融行業最大的悄然變革

**華爾街用了 30 年建起來的護城河，被 GitHub 用 109 個 repo 填平了。**

但絕大多數人不知道這件事——
- 「**我沒在做交易**」的人不會去搜
- 「**我在做交易**」的人在交學費

### · 連結

[github.com/PlaceNL2026/best-of-algorithmic-trading](https://github.com/PlaceNL2026/best-of-algorithmic-trading)

**這個倉庫收藏，接下來 6 個月你會反復用到。**

---

## 推文核心 9 句金句（可背可講）

1. 「**90% 的人以為門檻在進對沖基金，真正的門檻在你知不知道有哪些開源工具**」
2. 「**對沖基金 10 年前花幾百萬買的整套工具棧，現在 109 個 repo / 310K stars 合計**」
3. 「**QuantConnect Lean 10 年前要 10 個工程師 2 年，現在 git clone 一行**」
4. 「**你最大的瓶頸是你不知道有這些工具，跟策略不夠好關係不大**」
5. 「**你以為你在研究策略，實際上你在重新發明輪子**」
6. 「**Top 10 項目大部分核心代碼不到 5 萬行，對沖基金給同樣的活付 200 萬美元年薪**」
7. 「**差距不在算法，在你願不願意花 3 個月把這套工具棧跑通**」
8. 「**華爾街用了 30 年建起來的護城河，被 GitHub 用 109 個 repo 填平了**」
9. 「**『我沒在做交易』的人不會去搜，『我在做交易』的人在交學費**」

這 9 句構成 Jason 整篇推文的論述骨幹。後續所有章節都是展開這 9 句。

---

## 作者背景（推文 profile）

> **Jason Zhu @GoSailGlobal**
> Cursor-certified · 出海獨立開發者
> Building AI Products in public
> 每周 1 篇出海實操
> Skills hub：agentskillshub.top
> 博客：jasonzhu.ai

這是個 **AI 應用 + 出海開發者** 背景的人。本推文不是他「**自己做量化的心得**」，而是他**整理給社群的方法論**——對應他「**每周 1 篇出海實操**」的內容定位。

---

## GitHub repo 驗證

訪問 [github.com/PlaceNL2026/best-of-algorithmic-trading](https://github.com/PlaceNL2026/best-of-algorithmic-trading) 確認：

```
PlaceNL2026 / best-of-algorithmic-trading
Public · Fork 120 (本譯註抓取時)

🏆 A ranked list of open-source algorithmic trading projects—
   bots, frameworks, APIs, indicators, books, courses, and communities

What you get: 109 curated projects across 7 categories, 
with roughly 310K combined GitHub stars. 
Rankings use an automated quality score built from GitHub activity, 
package-manager stats, and other public signals.
```

**完全與 Jason 推文一致**。

評分系統說明：
- 🥇🥈🥉 = Combined project-quality score
- ⭐️ = Star count from GitHub
- 🐣 = New project (< 6 months)
- 💤 = Inactive (6 months no activity)
- 💀 = Dead (12 months no activity)
- 📈📉 = Trending up/down
- ➕ = Recently added
- ❗️ = Warning (missing/risky license)

---

## 接下來

➡️ [Chapter 01: 真正的門檻](01-the-real-barrier.md) — 展開 Jason 「真正的門檻」這個核心論點
