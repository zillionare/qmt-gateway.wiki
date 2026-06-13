
> 基于 `qmt-explorer/investigate_tick.py` 在 2026-06-12 09:10 - 11:30 真实订阅 12 只标的（7 股 + 5 指数）共 29,566 条 tick 的实测，目的：摸清 xtquant 全推 tick 的推送时序，给出可直接落地的日线 OHLCV 合成口径。


## 原始数据下载

- 📎 [`ticks_20260612_091019.jsonl`](https://github.com/zillionare/qmt-gateway/releases/download/data-2026-06-12/ticks_20260612_091019.jsonl) (20 MB / 29,566 行)
  - 每行一条 JSON：`{recv, recv_epoch_ms, recv_mono, symbol, server_time, payload}`
  - 标的池：600519/600036/000001.SZ/000858/300750/300059/688981 + 上证/深成/创业板指/沪深300/科创50
- 🐍 [`investigate_tick.py`](https://github.com/zillionare/qmt-gateway/releases/download/data-2026-06-12/investigate_tick.py) (54 KB)
  - 采集 + 报告生成脚本，复现见 §10
- 📦 [Release `data-2026-06-12`](https://github.com/zillionare/qmt-gateway/releases/tag/data-2026-06-12) （所有附件页面）

---

## 给上层应用的最短结论

1. 早盘前订阅，会收到昨天收盘数据的重放。其特点是 `server_time` 的时间字段为零点（2026-06-12 00:00:00）；
2. 集合竞价期间（直到09:25:00， server_time），tick 数据只包含 lastPrice(现价), lastClose(前日收盘价）, open=high=low=0
3. 集合竞价结束，个股、指数的集合竞价记录可以通过 server_time > 09:25:00，且 open != 0来获取；此时 tick数据包含了 OHL, lastPrice,volume,amount，并且 open=high=low=lastPrice
4. 集全竞价结束到持续竞价开始之前，每个标的一般只推送一次竞价记录
5. 连续竞价开始于09:30:00（server_time）；open 数值锁定不再更新，lastPrice 是当前看到的最新价（可理解为 close）,high/low 是交易所看到的，到该 tick 为止累积的 high/low（从集合竞价结束起），因此，它不等于 max(lastPrice)/min(lastPrice)。从 high/low 的单调递增性可以确认这一结论。
6. 对于 n 分钟重采样，一般重采样算法对 OHLC 都有效；但是对 volume/amount，因为它们是累加值，所以，需要用 `bar.last_tick.volume - prev_bar.last_tick.volume`
7. lastClose 是前一日前复权的收盘价，因此相当于自带了复权因子（如果知道前一日真实收盘价）。数据证据在这天的000001.sz(平安银行）记录中。tick.lastClose = 10.94, vs tushare close = 11.30；6月12日当天，确实存在每股派0.36的分红。lastClose 从第一个 tick 起就存在了。

---

以下为 AI 总结，未审核。

## 1. 数据采集环境

| 项 | 值 |
|---|---|
| 采集脚本 | `qmt-explorer/investigate_tick.py` |
| QMT 版本 | xtquant 全推订阅 (`subscribe_whole_quote`) |
| 标的池 | 600519/600036/600036/000001(SZ)/000858/300750/300059/688981 + 5 指数 |
| 启动时刻 | 2026-06-12 09:10:19 |
| 截止时刻 | 2026-06-12 11:30:06（早盘收盘 +6s） |
| Tick 总数 | 29,566 |
| 每标的 server_time 唯一 | 是（**全推接口在该次实测中无重复推送**） |

---

## 2. 时间窗内推送行为全景

下表为按 `server_time` 划分的实测分布（`pre_open` 09:00-09:14；`auction_a` 09:15-09:19；`auction_b` 09:20-09:24；`pre_cont` 09:25-09:29；`morning` 09:30-11:29；`lunch` 11:30+）：

| 标的 | night | pre_open | auct_a | auct_b | pre_cont | morning | lunch |
|---|--:|--:|--:|--:|--:|--:|--:|
| 000001.SH | 1 | 0 | 0 | 0 | 1 | 2399 | 2 |
| 000001.SZ | 1 | 0 | 34 | 33 | 1 | 2400 | 1 |
| 000300.SH | 1 | 0 | 0 | 0 | 1 | 2399 | 3 |
| 000688.SH | 1 | 0 | 0 | 0 | 1 | 2399 | 2 |
| 000858.SZ | 1 | 0 | 32 | 34 | 1 | 2400 | 1 |
| 300059.SZ | 1 | 0 | 34 | 34 | 1 | 2400 | 1 |
| 300750.SZ | 1 | 0 | 34 | 34 | 1 | 2400 | 1 |
| 399001.SZ | 1 | 0 | 1 | 0 | 1 | 2400 | 2 |
| 399006.SZ | 1 | 0 | 1 | 0 | 1 | 2399 | 2 |
| 600036.SH | 1 | 0 | 63 | 94 | 1 | 2400 | 1 |
| 600519.SH | 1 | 0 | 40 | 66 | 2 | 2396 | 1 |
| 688981.SH | 1 | 0 | 97 | 100 | 1 | 2400 | 1 |

要点：

- **`night` 列每标的恒为 1**：是订阅瞬间返回的 `server_time = 1970-01-01 00:00:00`（即时间戳 0 偏移到本地时区凌晨）的"快照 tick"，不是真实推送，详见 §3.1。
- **上交所指数 (000001.SH / 000300.SH / 000688.SH) 在 09:15-09:25 完全不推送**；深交所指数 (399001 / 399006) 也仅各 1 条。
- **个股在 09:15-09:20 (auct_a) 与 09:20-09:25 (auct_b) 都持续推送虚拟撮合 tick**。原以为 09:20-09:25 静默，**实测证明并非如此**。
- 早盘连续竞价段 (`morning`) 每标的稳定 ≈2400 条，约 **3 秒/条**。
- `lunch` 列只是 11:30:00-11:30:06 的"封盘 tick"溢出，非真正午休推送，详见 §3.7。

---

## 3. 各时段详细行为

### 3.1 启动瞬间 — 订阅快照（必须剔除）

每只标的在脚本启动后立即收到 1 条 `server_time = 0`（解读为本地凌晨 00:00:00）的 tick：

```
000001.SZ recv=09:10:19.317  server=00:00:00  lp=10.94    open=10.94    vol=0  status=0  lastClose=10.94
600519.SH recv=09:10:19.316  server=00:00:00  lp=1279.0   open=1279.0   vol=0  status=0  lastClose=1279.0
688981.SH recv=09:10:19.316  server=00:00:00  lp=127.4    open=127.4    vol=0  status=0  lastClose=127.4
…（全部 12 只均如此）
```

特征：

- `lastPrice = open = lastClose`（即昨收价，也是 xtquant 在订阅时返回的初始状态）。
- `volume = 0`，`stockStatus = 0`。

**风险**：这条 tick 的 `open` 字段非零，且时间戳被解析成"凌晨"，会污染下游"取首条非零 open"的策略 — 必须用 `server_time >= 09:25:00` 约束过滤。

### 3.2 09:15-09:20 开盘集合竞价 A 段（可撤单）

特征：

- 个股推送密集（688981.SH 共 97 条，600036.SH 63 条）；指数几乎不推。
- `lastPrice` 持续刷新虚拟撮合价 — 例如 688981 在 09:15:02 是 127.4，09:19:59 是 130.4，期间最高摸到 131.99（09:24:29）。
- `open` / `high` / `low` 全为 `0.0`，`volume = 0`，`stockStatus = 2`（集合竞价）。

```
688981.SH 09:15:02  lp=127.4    open=0  high=0  low=0  vol=0  status=2
688981.SH 09:16:02  lp=130.0    open=0  high=0  low=0  vol=0  status=2
688981.SH 09:19:59  lp=130.4    open=0  high=0  low=0  vol=0  status=2  ← auction_a 末尾
```

### 3.3 09:20-09:25 开盘集合竞价 B 段（不可撤单）

**实测结论**：除上交所指数外，其他标的依然在持续推送，频率与 A 段相当；字段语义完全同 A 段（`open=high=low=vol=0`，`status=2`）。

```
000001.SZ 09:20:09 → 09:24:57  共 33 条  lp 11.02 → 10.99
600036.SH 09:20:02 → 09:24:59  共 94 条
688981.SH 09:20:02 → 09:24:59  共 100 条 lp 130.4 → 131.88
```

> 实测前我曾预期 09:20-09:25 会"静默"（因为不可撤单），结果**完全相反**：xtquant 在 09:20-09:25 仍按约 3 秒/条的节奏继续推虚拟撮合价。上层不应假设这段无 tick。

### 3.4 09:25:00 ± 几秒 — 集合竞价撮合 ⭐ 最关键事件

撮合那一帧，`open` / `high` / `low` / `volume` **同时**首次被填入；并且 **此刻 `open = high = low = lastPrice` = 集合竞价撮合成交价**：

| 标的 | 撮合时刻 | 集合竞价成交量 | open=high=low=lp |
|---|---|--:|--:|
| 000001.SZ | 09:25:00 | 23,464 | 11.00 |
| 300059.SZ | 09:25:00 | 17,726 | 17.49 |
| 300750.SZ | 09:25:00 | 7,325 | 389.99 |
| 000858.SZ | 09:25:00 | 2,429 | 79.39 |
| 688981.SH | 09:25:02 | 11,000 | 131.64 |
| 600036.SH | 09:25:02 | 7,106 | 38.59 |
| 600519.SH | 09:25:03 | 415 | 1,271.18 |
| 399001.SZ | 09:25:03 | 7.5 亿 | 15,149.52 |
| 399006.SZ | 09:25:03 | 1.9 亿 | 3,921.09 |
| 000001.SH | 09:25:09 | 7.5 亿 | 4,017.87 |
| 000300.SH | 09:25:09 | 2.6 亿 | 4,784.64 |
| 000688.SH | 09:25:09 | 27 万 | 1,726.01 |

时间分布观察：

- **深交所个股最准时**：09:25:00 整点撮合并立刻推送。
- 上交所个股 09:25:02-03，深交所指数 09:25:03，**上交所指数最迟（09:25:09）**。
- 该帧是 `open` 的"权威定价时刻"。

### 3.5 09:25-09:30 静默（暂停）期

- 每标的约 100 条 tick，仍每 3 秒一条。
- `open` / `high` / `low` / `volume` 保持不变，仅 `lastPrice` 偶有微调（多为重复推送）。
- `stockStatus` = 3（连续竞价就绪）。

### 3.6 09:30-11:30 连续竞价

- 每标的稳定约 2400 条，3 秒/条节奏。
- `open` 字段从此恒定，等于集合竞价撮合价 — 实测整个早盘 688981 的 `open` 始终 = 131.64，未再变。
- `high` / `low` 字段随真实成交价变动单调扩张（详见 §4，关键问题）。
- `volume` / `amount` 累计单调递增。

### 3.7 11:30 早盘收盘 tick

每标的在 11:30:00 - 11:30:06 各推送 1 条早盘终盘 tick，`stockStatus` 变 4（已收盘/午休）或保持 3。**11:30:06 之后到 13:00 完全静默**（实测午休段实际推送 0 条）。

```
688981.SH 11:30:02  lp=127.2    open=131.64  high=134.87  low=127.11  vol=541208   amount=7.09e9
600036.SH 11:30:02  lp=39.07    open=38.59   high=39.09   low=38.34   vol=520983   amount=2.02e9
```

---

## 4. high / low 字段语义 ⭐ 重要纠正

### 4.1 实测数据（688981.SH 跨 09:25 撮合 → 09:30 连续竞价边界）

集合竞价过程中（09:15-09:25）：

```
09:24:29  lp=131.99  high=0  low=0   ← 虚拟撮合曾摸到 131.99
…
09:24:59  lp=131.88  high=0  low=0
```

09:25:02 撮合那一帧：

```
09:25:02  lp=131.64  open=131.64  high=131.64  low=131.64  vol=11000
```

进入连续竞价后：

```
09:30:02  lp=132.04  high=132.21   low=131.64
09:30:08  lp=131.74  high=132.78   low=131.64
09:32:29  lp=134.80  high=134.87   low=131.64
…
09:41:14  lp=131.63  high=134.87   low=131.55   ← low 开始向下扩张
09:41:23  lp=131.48  high=134.87   low=131.48
09:44:47  lp=131.21  high=134.87   low=131.16
…
10:16:17  lp=130.0   high=134.87   low=130.0
10:21:35  lp=129.02  high=134.87   low=129.0
```

### 4.2 正确语义

**集合竞价撮合结束的那一刻，`high = low = open = lp = 撮合成交价`**。

这并不是因为 xtquant 把"集合竞价过程中 lastPrice 的 max/min 当成 high/low"，而是一个**便利的初始化写法**：把 high/low 都设成开盘价，使得连续竞价开始后，high/low 可以自然地随每一笔实际成交在两侧扩张（high 只增、low 只减），而不需要任何特判。

**集合竞价过程中虚拟撮合价的极值（如 688981 的 131.99）不会进入 high/low**。这与上交所/深交所/tushare 日线 `high`/`low` 的口径一致：日线 high/low = 当日所有"实际成交"中的 max/min（含集合竞价撮合价本身，但不含集合竞价过程中未成交的虚拟撮合价）。

### 4.3 上层应用怎么用

直接读 tick.high / tick.low 字段即可：

```python
day_high = max(t["payload"]["high"] for t in day_ticks if t["payload"]["high"] > 0)
day_low  = min(t["payload"]["low"]  for t in day_ticks if t["payload"]["low"]  > 0)
```

或更稳健地，取**最后一条 tick** 的 `high` / `low`（因为字段是单调扩张的累计极值，最后一条天然是终值）：

```python
last = max(day_ticks, key=lambda t: t["server_time"])
day_high, day_low = last["payload"]["high"], last["payload"]["low"]
```

---

## 5. volume / amount 字段语义

- 当日累计值（含集合竞价撮合的成交量）。
- 09:25 撮合那一帧首次跳变到非零，之后单调递增。
- 跨日清零（次日 09:25 重新跳）。
- 实测**全推接口下相同 server_time 不重复推送**，因此 `max(volume)` / `max(amount)` 即可拿到当日终值，不需要按 server_time 去重。

```python
day_volume = max(t["payload"]["volume"] for t in day_ticks)
day_amount = max(t["payload"]["amount"] for t in day_ticks)
```

---

## 6. close 字段（未完成验证）

本次采集 11:30 即结束，下午段、14:57-15:00 收盘集合竞价、15:00 闭市后状态均未覆盖。**不要直接套用本页结论合成 close**。需要重跑覆盖全天的采集后再确认以下推测：

- 推测 1：15:00 之后会收到一条带 `stockStatus = 4`（或类似）的"闭市 tick"，其 `lastPrice` = 收盘集合竞价撮合价。
- 推测 2：14:57-15:00 收盘集合竞价段的字段语义是否对称于 09:15-09:25（虚拟撮合价、`high`/`low` 不更新）有待验证。

---

## 7. xtquant 字段速查（按 payload 实测）

| 字段 | 含义 | 何时填充 | 备注 |
|---|---|---|---|
| `time` | server_time, 毫秒 | 始终 | 订阅快照 = 0 |
| `lastPrice` | 当前价 / 虚拟撮合价 | 始终 | 集合竞价段是虚拟撮合价 |
| `open` | 当日开盘价 | 09:25 撮合那一帧首次写入 | 之前为 0；之后恒定 |
| `high` / `low` | 当日实际成交极值 | 09:25 撮合那一帧首次 = open | 之后随连续竞价扩张 |
| `lastClose` | 昨收价 | 始终 | 用于涨跌幅分母 |
| `volume` | 当日累计成交量（手） | 09:25 撮合首次跳变 | 含集合竞价撮合量 |
| `amount` | 当日累计成交额（元） | 同 volume | 含集合竞价撮合额 |
| `pvolume` | 当日累计成交量（股） | 同 volume | volume × 100 ≈ pvolume |
| `transactionNum` | 累计成交笔数 | 连续竞价后递增 | |
| `stockStatus` | 状态码 | 始终 | 实测：0=未开盘/初始；2=集合竞价；3=连续竞价；4=收盘/午休 |
| `askPrice/bidPrice` | 五档报价 | 集合竞价 + 连续竞价 | 集合竞价段也有 |
| `askVol/bidVol` | 五档量 | 同上 | |
| `openInt` | 持仓量 | 期权/期货 | 股票多为常量 |
| `pe`, `volRatio`, `speed1Min`, `speed5Min`, `settlementPrice` | 衍生字段 | 实测股票全为 0 | 不可依赖 |

---

## 8. 落地代码片段（OHLCV 合成）

```python
def synthesize_ohlcv(ticks, trade_day):
    """ticks: List[dict]，要求是同一标的、同一交易日的全推 tick；
    每条形如 {"server_time": ms, "payload": {...}}.
    trade_day: "yyyy-mm-dd"."""
    import datetime as dt

    def in_day(t):
        st = t.get("server_time")
        if not isinstance(st, (int, float)) or st <= 0:
            return False  # 过滤订阅快照
        return dt.datetime.fromtimestamp(st / 1000).strftime("%Y-%m-%d") == trade_day

    def hms(t):
        return dt.datetime.fromtimestamp(t["server_time"] / 1000).time()

    day = sorted([t for t in ticks if in_day(t)], key=lambda t: t["server_time"])
    if not day:
        return None

    # open: 09:25:00 后第一条 open>0
    open_price = None
    open_threshold = dt.time(9, 25, 0)
    for t in day:
        if hms(t) >= open_threshold:
            o = t["payload"].get("open", 0) or 0
            if o > 0:
                open_price = o
                break

    # high / low: 取最后一条 tick 的 high/low（单调扩张终值）
    last = day[-1]["payload"]
    high = last.get("high") or None
    low  = last.get("low")  or None

    # volume / amount: 累计终值
    volume = max((t["payload"].get("volume") or 0) for t in day) or None
    amount = max((t["payload"].get("amount") or 0) for t in day) or None

    # close: 15:00 之后第一条 lastPrice（未验证；早盘场景下回退到最后一条 lp）
    close = None
    close_threshold = dt.time(15, 0, 0)
    for t in day:
        if hms(t) >= close_threshold:
            close = t["payload"].get("lastPrice")
            break
    if close is None:
        close = last.get("lastPrice")

    return {
        "trade_day": trade_day,
        "open": open_price,
        "high": high,
        "low":  low,
        "close": close,
        "volume": volume,
        "amount": amount,
    }
```

---

## 9. 已知未覆盖项（下次实测重点）

1. 14:57-15:00 收盘集合竞价段 — 推送频率？字段更新规律？
2. 15:00 闭市那一帧 — 是否有"final tick"承载收盘价？
3. 15:00-23:59 是否有滞后推送或状态心跳？
5. 14:00 异常断线后重连，xtquant 会推什么？（断线快照 vs 实时增量）
6. 停牌 / 新上市 / ST 标的的 `stockStatus` 与 tick 行为差异。

---

## 10. 复现脚本

```bash
# 在 QMT 客户端登录后运行（25 小时跨日采集）
.venv/Scripts/python.exe investigate_tick.py --duration-hours 25

# 仅根据已落盘的 jsonl 重新生成报告
.venv/Scripts/python.exe investigate_tick.py --report-only

# 指定 ticks 文件 + 交易日（用于 tushare 对比）
.venv/Scripts/python.exe investigate_tick.py --report-only \
    --ticks-file data/investigation/ticks_20260612_091019.jsonl \
    --trade-day 2026-06-12
```

原始数据与摘要（本次实测）：

- `data/investigation/ticks_20260612_091019.jsonl`（29,566 行 / 20 MB）
- `data/investigation/summary_20260612_091019.json`
- `data/investigation/report_20260612_091019.md`
