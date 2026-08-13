# Get Order SIPs API

## Overview

Provides the mutual fund SIP registrations for the user, including active and paused SIPs. Use `page_number` and `records` for pagination.

## Endpoint

**GET** `https://api.upstox.com/v2/mf/sips`

## Request Headers

- `accept: application/json`
- `Authorization: Bearer {your_access_token}`

## Query Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| page_number | No | integer | Page number, starting from 1. Default: 1 |
| records | No | integer | Records per page. Default: 10, Max: 30 |

## Response (200)

```json
{
  "status": "success",
  "data": [
    {
      "instrument_key": "INF179KB15Q6",
      "fund": "HDFC Ultra S/T Fund Direct Growth",
      "dividend_type": "Growth",
      "status": "ACTIVE",
      "created": "2025-03-11 00:00:00.0",
      "frequency": "MONTHLY",
      "instalments": 999,
      "sip_id": "133321093",
      "transaction_type": "BUY",
      "next_instalment": "2025-04-11 00:00:00.0",
      "instalment_amount": 300.0,
      "last_instalment": "2025-03-11 00:00:00.0",
      "pending_instalments": 0,
      "instalment_day": 11,
      "trigger_price": 0.0,
      "sip_type": "Auto",
      "completed_instalments": 0
    }
  ],
  "meta_data": {
    "page": {
      "page_number": 1,
      "total_pages": 1,
      "records": 10,
      "total_records": 2
    }
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request |
| data | array | List of SIP registrations |
| data[].sip_id | string | SIP identifier |
| data[].instrument_key | string | Fund ISIN when available |
| data[].fund | string | Scheme display name |
| data[].dividend_type | string | Dividend option: `Dividend Payout`, `Dividend Reinvestment`, or `Growth` |
| data[].transaction_type | string | Typically `BUY` or `SELL` |
| data[].status | string | SIP status: `ACTIVE`, `ARCHIVED`, `CANCEL_REQUESTED`, `CANCELLED`, `CREATED`, `FAILED`, `NEW`, `PAUSE`, `PAUSED`, `PENDING`, `REGISTERED`, `REJECTED`, or `SUSPENDED` |
| data[].created | string | When the SIP was registered, format `YYYY-MM-DD HH:mm:ss` |
| data[].frequency | string | Typically `MONTHLY` or `WEEKLY` |
| data[].next_instalment | string | Next instalment date, format `YYYY-MM-DD` |
| data[].instalment_amount | number | Amount per instalment |
| data[].instalments | integer | Total instalments, or `-1` when open-ended |
| data[].last_instalment | string | Last triggered instalment time, format `YYYY-MM-DD` |
| data[].pending_instalments | integer | Pending count when applicable |
| data[].instalment_day | integer | Day of month for monthly SIPs when applicable |
| data[].completed_instalments | integer | Completed count when available |
| data[].trigger_price | number | Trigger price when applicable |
| data[].sip_type | string | SIP type: `Manual` or `Auto` |
| meta_data | object | Pagination metadata (same shape as Order Book API) |
| meta_data.page.page_number | integer | Current page |
| meta_data.page.total_pages | integer | Total pages |
| meta_data.page.records | integer | Page size used |
| meta_data.page.total_records | integer | Total rows across pages |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1173 | Page records exceeds limit; `records` must not exceed 30 |
| UDAPI1174 | Page number must be greater than or equal to 1 |
| UDAPI1196 | Records must be greater than or equal to 1 |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/mf/sips'
params = {'page_number': 1, 'records': 10}
headers = {
    'accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}',
}
print(requests.get(url, params=params, headers=headers).json())
```

## Node.js Example

```javascript
const axios = require('axios');

axios.get('https://api.upstox.com/v2/mf/sips', {
  params: { page_number: 1, records: 10 },
  headers: {
    accept: 'application/json',
    Authorization: 'Bearer {your_access_token}',
  },
}).then(r => console.log(r.data));
```
