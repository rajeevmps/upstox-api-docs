# Get Competitors API

## Overview

The Get Competitors API retrieves the list of competitor companies for a company identified by its ISIN, including each competitor's instrument key, business profile, sector, and sector market capitalization in Indian Rupees and US Dollars.

## Endpoint

**GET** `https://api.upstox.com/v2/fundamentals/:isin/competitors`

## Request Headers

```
Accept: application/json
Authorization: Bearer {your_access_token}
```

## Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| isin | string | International Securities Identification Number (ISIN) of the company. Example: `INE002A01018`. Required. |

## Response (200)

```json
{
  "status": "success",
  "data": [
    {
      "instrument_key": "NSE_EQ|INE242A01010",
      "company_profile": "Indian Oil Corporation Limited is an India-based oil company...",
      "sector": "Refineries",
      "sector_market_cap_inr": {
        "value": 204334.32,
        "unit": "crore",
        "formatted": "204,334.32 Cr"
      },
      "sector_market_cap_usd": {
        "value": 22.7,
        "unit": "billion",
        "formatted": "$22.70B"
      }
    },
    {
      "instrument_key": "NSE_EQ|INE029A01011",
      "company_profile": "Bharat Petroleum Corporation Limited is an India-based company...",
      "sector": "Refineries",
      "sector_market_cap_inr": {
        "value": 131391.64,
        "unit": "crore",
        "formatted": "131,391.64 Cr"
      },
      "sector_market_cap_usd": {
        "value": 14.6,
        "unit": "billion",
        "formatted": "$14.60B"
      }
    }
  ]
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request. Possible values: `success`, `error` |
| data | array | List of competitor company profiles |
| data[].instrument_key | string | Instrument key in format `EXCHANGE\|ISIN`, e.g. `NSE_EQ\|INE242A01010` |
| data[].company_profile | string | Brief business description of the competitor |
| data[].sector | string | Competitor's sector classification |
| data[].sector_market_cap_inr | object | Total market capitalisation of the sector in Indian Rupees |
| data[].sector_market_cap_inr.value | number | Numeric market cap value in Crore |
| data[].sector_market_cap_inr.unit | string | Unit of the value. Value: `crore` |
| data[].sector_market_cap_inr.formatted | string | Human-readable formatted value, e.g. `204,334.32 Cr` |
| data[].sector_market_cap_usd | object | Total market capitalisation of the sector in US Dollars |
| data[].sector_market_cap_usd.value | number | Numeric market cap value in the specified unit |
| data[].sector_market_cap_usd.unit | string | Unit of the value. Possible values: `billion`, `million` |
| data[].sector_market_cap_usd.formatted | string | Human-readable formatted value, e.g. `$14.60B` |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1206 | Invalid ISIN - The provided ISIN is invalid |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/competitors'
headers = {
    'Accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}'
}
response = requests.get(url, headers=headers)
print(response.json())
```

## Node.js Example

```javascript
const axios = require('axios');
const url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/competitors';
const headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
axios.get(url, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
