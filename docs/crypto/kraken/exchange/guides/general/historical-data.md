---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: digital_asset
domain: exchanges
provider: kraken
provider_name: Kraken
product: api
product_id: kraken
source_url: 'https://docs.kraken.com/exchange/guides/general/historical-data'
updated_at: 2026-12-07
---

# Historical data

> How to access OHLCV history, trade ticks, and order book snapshots for backtesting and research

Kraken's public REST endpoints provide historical market data without authentication. This page covers what's available, how much data each endpoint returns, and how to collect data in bulk.

## Available data types

| Data type | Endpoint | Depth | Authenticated |
| :- | :- | :- | :- |
| OHLCV candles | `GET /0/public/OHLC` | Up to the most recent 720 completed candles of the interval, plus the current candle | No |

\| Trade ticks | `GET /0/public/Trades` | Up to 1000 trades per call | No |
\| Order book snapshot | `GET /0/public/Depth` | Up to 500 levels per side | No |
\| Grouped book | `GET /0/public/GroupedBook` | Configurable tick size | No |
\| L3 order book | `POST /0/private/Level3` | Full book | Yes |

## OHLCV candles

The `OHLC` endpoint returns candlestick data for a given interval.

```bash theme={null}
GET /0/public/OHLC?pair=XBTUSD&interval=1440
```

**Parameters:**

| Parameter | Values | Default |
| :- | :- | :- |
| `pair` | Instrument name (e.g. `XBTUSD`) | Required |
| `interval` | `1`, `5`, `15`, `30`, `60`, `240`, `1440`, `10080`, `21600` (minutes) | `1` |
| `since` | Unix timestamp. Selects the candles that start at or after this time, inside the most recent candles of the interval (up to 720 completed candles and the current one). The current candle is always in the answer, whatever the value. It cannot select older candles. | The most recent candles |
| `asset_class` | Required for non-crypto pairs: `tokenized_asset` for tokenized pairs (xStocks, for example `AAPLx/USD`), `synthetic_pair` for synthetic pairs (for example `KSM/USDT`). Without it, a request for these pairs fails. | Not set |

**Response structure:**

```json theme={null}
{
  "result": {
    "XXBTZUSD": [
      [1700000000, "37000.0", "37500.0", "36800.0", "37200.0", "37100.0", "150.5", 320],
      ...
    ],
    "last": 1700086400
  }
}
```

Each candle: `[time, open, high, low, close, vwap, volume, count]`. `time` is the start time of the candle. An interval with no trades is still returned as a candle, with `count` 0: its open, high, low and close equal the previous close, and its `vwap` and `volume` are 0.

The last candle in the array is the current candle. It has not closed yet and can change until its interval ends. `last` is the start time of the last completed candle, the one before the current candle.

**Depth limits:**

* The most recent 720 completed candles of the interval, plus the current candle. Older candles are not available from this endpoint, whatever the value of `since`.
* Daily candles (`interval=1440`): about the last 720 days (about 2 years)
* Minute candles (`interval=1`): about the last 720 minutes (12 hours)
* A market with a shorter history returns fewer candles.

**Polling:** to keep your candles up to date, use `last` unchanged as `since` in the next call. The call returns the candle that starts at `last` (while it is still among the most recent candles) and all newer candles, including the current one. When a returned candle has the same start time as a stored candle, replace the stored one. If the first returned candle starts after `last`, the candles in between are no longer available from this endpoint. `OHLC` has no pages of older candles. For older data, build candles from [trade ticks](#trade-ticks) or use the [downloadable OHLCVT files](https://support.kraken.com/articles/360047124832-downloadable-historical-ohlcvt-open-high-low-close-volume-trades-data).

```python theme={null}
import requests, time

URL = "https://api.kraken.com/0/public/OHLC"

def poll_ohlc(pair, interval, candles, since=None, asset_class=None):
    params = {"pair": pair, "interval": interval}
    if asset_class:
        params["asset_class"] = asset_class  # "tokenized_asset" or "synthetic_pair"
    if since is not None:
        params["since"] = since
    data = requests.get(URL, params=params).json()
    if data["error"]:
        raise RuntimeError(data["error"])
    result = data["result"]
    last = result.pop("last")
    rows = next(iter(result.values()))
    if since is not None and rows and rows[0][0] > since:
        print(f"Candles from {since} to {rows[0][0]} are not available from OHLC")
    for row in rows:
        candles[row[0]] = row  # a candle with the same start time replaces the stored one
    return last

candles = {}  # start time -> candle
since = None
while True:
    since = poll_ohlc("XBTUSD", 60, candles, since)
    time.sleep(60)
```

**Daily candles:** one call with `interval=1440` and no `since` returns the most recent daily candles: 720 completed days and the current day. The last candle is the current day and can change until the day ends.

## Trade ticks

The `Trades` endpoint returns a time-ordered list of public trades.

```bash theme={null}
GET /0/public/Trades?pair=XBTUSD&since=1700000000000000000&count=1000
```

**Parameters:**

| Parameter | Description |
| :- | :- |
| `pair` | Instrument name |
| `since` | Unix time in seconds, or the value `last` of an answer (nanoseconds). Returns the trades whose time is at or after this time. |
| `count` | Max trades per call (up to 1000) |

**Response structure:**

```json theme={null}
{
  "result": {
    "XXBTZUSD": [
      ["37200.00000", "0.05000000", 1700000001.1234, "b", "l", "", 12345678],
      ...
    ],
    "last": "1700000100000000000"
  }
}
```

Each trade: `[price, volume, time, buy/sell, market/limit, miscellaneous, trade_id]`

**Pagination:** use `last`, with no change, as the `since` value in the next call. The next page can repeat trades of this page: at least its last trade. Drop each trade whose trade id you already have. Do not add 1 to `last` to remove the repeated trade. If a page has no new trade id, the listing has no more trades at this time.

**Rate limit note:** the Trades endpoint is public and subject to IP-based rate limits. For bulk historical collection, wait 1–2 seconds between requests to avoid throttling (see [Rate limits for data collection](#rate-limits-for-data-collection)).

## Order book snapshots

The `Depth` endpoint returns the current order book at the time of the request. It is not a historical endpoint — it reflects the live state.

```bash theme={null}
GET /0/public/Depth?pair=XBTUSD&count=100
```

For L3 (order-by-order) book data, use the authenticated `Level3` endpoint:

```bash theme={null}
POST /0/private/Level3
# body: pair=XBT/USD
```

L3 data includes individual `OrderID` values, enabling reconciliation with `ExecutionReport` data from FIX or the `executions` WebSocket channel.

## Futures historical data

Futures provides dedicated historical endpoints under the Futures REST API:

| Data | Endpoint |
| :- | :- |
| OHLCV candles | `GET /api/charts/v1/{tick_type}/{symbol}/{resolution}` |
| Trade history (fills) | `GET /derivatives/api/v3/history` |
| Historical funding rates | `GET /derivatives/api/v3/historicalfundingrates` |

```bash theme={null}
# Get BTC perpetual daily candles
GET https://futures.kraken.com/api/charts/v1/trade/PI_XBTUSD/1D

# Get historical funding rates
GET https://futures.kraken.com/derivatives/api/v3/historicalfundingrates?symbol=PI_XBTUSD
```

## Building a backtesting dataset

A practical approach for collecting a clean historical dataset:

**1. Collect OHLCV for your timeframe**

Start with daily candles from `OHLC` (about the last two years) to get a broad picture. `OHLC` returns only the most recent candles of each interval, for example about 12 hours of minute candles. For older periods or finer intervals, use the [downloadable OHLCVT files](https://support.kraken.com/articles/360047124832-downloadable-historical-ohlcvt-open-high-low-close-volume-trades-data) or build candles from trade ticks.

**2. Augment with trade ticks for microstructure**

Trade ticks give you the actual execution prices and sizes. Useful for modelling slippage and for tick-by-tick backtesting.

**3. Validate against VWAP**

Each OHLC candle includes VWAP. Cross-check your collected trade ticks against the VWAP to verify completeness and catch any gaps in your collection. Skip candles with `count` 0: they have no trades and their `vwap` is 0.

**4. Handle gaps**

Thin markets or API collection gaps can leave missing candles. Decide upfront how to handle them: forward-fill with the previous close, or exclude those periods from your strategy.

> [!NOTE]
>
> For full history, Kraken publishes downloadable [OHLCVT files](https://support.kraken.com/articles/360047124832-downloadable-historical-ohlcvt-open-high-low-close-volume-trades-data) and [time and sales files](https://support.kraken.com/articles/360047543791-downloadable-historical-market-data-time-and-sales-) for each market. Kraken does not provide a WebSocket replay service.

## Rate limits for data collection

Historical data endpoints are public but rate-limited per IP. Recommended safe intervals:

| Endpoint | Safe delay between calls |
| :- | :- |
| `OHLC` | 1 second |
| `Trades` | 1–2 seconds |
| `Depth` | 1 second |

If you need faster collection, distribute requests across multiple IPs or use the FIX market data feed for real-time capture going forward.

## Related guides

> [card] [API comparison](https://docs.kraken.com/exchange/guides/general/api-comparison.md)
>
> FIX and WebSocket for real-time market data capture

> [card] [Rate limits](https://docs.kraken.com/exchange/guides/general/ratelimits.md)
>
> IP-based rate limits for public data endpoints

> [card] [WebSocket introduction](https://docs.kraken.com/exchange/guides/websockets/introduction.md)
>
> Stream live market data for forward capture alongside historical backfill
