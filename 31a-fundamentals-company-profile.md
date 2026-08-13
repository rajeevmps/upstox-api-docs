# Get Company Profile API

## Overview

The Get Company Profile API retrieves company profile data for a company identified by its ISIN, including business description, sector classification, and sector market capitalization in Indian Rupees and US Dollars.

## Endpoint

**GET** `https://api.upstox.com/v2/fundamentals/:isin/profile`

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
  "data": {
    "company_profile": "Reliance Industries Limited is engaged in the activities of hydrocarbon exploration and production, petroleum refining and marketing, petrochemicals, advanced materials and composites, renewables, retail and digital services.",
    "sector": "Refineries",
    "sector_market_cap_inr": {
      "value": 1942866.05,
      "unit": "crore",
      "formatted": "1,942,866.05 Cr"
    },
    "sector_market_cap_usd": {
      "value": 215.87,
      "unit": "billion",
      "formatted": "$215.87B"
    }
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request. Possible values: `success`, `error` |
| data.company_profile | string | Detailed business description of the company |
| data.sector | string | The sector to which the company belongs |
| data.sector_market_cap_inr | object | Total market capitalisation of the sector in Indian Rupees |
| data.sector_market_cap_inr.value | number | Numeric market cap value in Crore |
| data.sector_market_cap_inr.unit | string | Unit of the value. Value: `crore` |
| data.sector_market_cap_inr.formatted | string | Human-readable formatted value, e.g. `1,942,866.05 Cr` |
| data.sector_market_cap_usd | object | Total market capitalisation of the sector in US Dollars |
| data.sector_market_cap_usd.value | number | Numeric market cap value in the specified unit |
| data.sector_market_cap_usd.unit | string | Unit of the value. Possible values: `billion`, `million` |
| data.sector_market_cap_usd.formatted | string | Human-readable formatted value, e.g. `$215.87B` |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1206 | Invalid ISIN - The provided ISIN is invalid |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/profile'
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
const url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/profile';
const headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
axios.get(url, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
