# Backtesting

A guide to evaluating a trading strategy against past market data before risking real capital, by combining instrument resolution, expired contract discovery, and OHLC candle retrieval.

## Understanding Instrument Identifiers

Three identifier types are used across the APIs involved in backtesting:

| Identifier | Example | Source |
|------------|---------|--------|
| `instrument_key` | `NSE_INDEX\|Nifty 50`, `NSE_EQ\|INE002A01018` | [Instrument Search API](07a-instrument-search.md) |
| `trading_symbol` | `Nifty 50`, `RELIANCE` | Instrument Search response |
| `expired_instrument_key` | `NSE_FO\|53806\|24-04-2025` | [Expired Instruments](08-expired-instruments.md) endpoints |

## Backtest Equities (Cash Segment)

For active stocks and indices.

**Step 1 — Resolve the instrument key**

```bash
curl --location 'https://api.upstox.com/v2/instruments/search?query=RELIANCE&exchanges=NSE&segments=EQ&records=5' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer {your_access_token}'
```

**Step 2 — Fetch historical candles**

```bash
curl --location 'https://api.upstox.com/v3/historical-candle/NSE_EQ%7CINE002A01018/days/1/2025-03-04/2025-01-01' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer {your_access_token}'
```

Supported units: `minutes`, `hours`, `days`, `weeks`, `months`. See [Historical Candle V3](17a-historical-candle-v3.md).

## Backtest F&O (Expired Contracts)

For derivatives, including handling expiry.

**Step 1 — Resolve the underlying**

```bash
curl --location 'https://api.upstox.com/v2/instruments/search?query=NIFTY&exchanges=NSE&segments=INDEX&records=5' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer {your_access_token}'
```

**Step 2 — List expiries**

```bash
curl --location 'https://api.upstox.com/v2/expired-instruments/expiries?instrument_key=NSE_INDEX%7CNifty%2050' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer {your_access_token}'
```

**Step 3 — Get expired option contracts**

```bash
curl --location 'https://api.upstox.com/v2/expired-instruments/option/contract?instrument_key=NSE_INDEX%7CNifty%2050&expiry_date=2025-04-24' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer {your_access_token}'
```

**Step 4 — Fetch expired historical candles**

```bash
curl --location 'https://api.upstox.com/v2/expired-instruments/historical-candle/NSE_FO%7C53806%7C24-04-2025/day/2025-04-24/2025-03-24' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer {your_access_token}'
```

> Expired instrument APIs require an **Upstox Plus** subscription. Instrument Search and Historical Candle Data V3 are available on all plans.

## Response Format

Both historical-candle endpoints return an OHLC array under `data.candles`:

```json
{
  "status": "success",
  "data": {
    "candles": [
      [
        "2025-04-24T00:00:00+05:30",
        125.35,
        126.8,
        122.1,
        123.45,
        1542678,
        184632
      ]
    ]
  }
}
```

| Index | Field | Description |
|-------|-------|-------------|
| 0 | Timestamp | Start time of the candle |
| 1 | Open | Opening price |
| 2 | High | Highest traded price |
| 3 | Low | Lowest traded price |
| 4 | Close | Closing price |
| 5 | Volume | Total quantity traded |
| 6 | Open Interest | Outstanding derivative contracts |

## Best Practices

- Resolve instrument keys once and cache them — avoid repeating search queries.
- Respect each interval's history limits for long backtests.
- Handle rate limits with retry/backoff logic. See [Rate Limits](04-rate-limits.md).

## Related Pages

- [Instrument Search](07a-instrument-search.md)
- [Expired Instruments](08-expired-instruments.md)
- [Historical Data](17-historical-data.md)
- [Rate Limits](04-rate-limits.md)
