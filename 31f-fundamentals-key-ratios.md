# Get Key Ratios API

## Overview

The Get Key Ratios API retrieves key financial ratios for a company identified by its ISIN, benchmarked against the corresponding sector value. Ratios include P/E, P/B, ROA, ROE, ROCE, and EV/EBITDA.

## Endpoint

**GET** `https://api.upstox.com/v2/fundamentals/:isin/key-ratios`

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
    { "name": "P/E", "company_value": "20.15", "sector_value": "12.46" },
    { "name": "P/B", "company_value": "2.13", "sector_value": "1.53" },
    { "name": "ROA", "company_value": "4.39%", "sector_value": "7.54%" },
    { "name": "ROE", "company_value": "8.94%", "sector_value": "16.46%" },
    { "name": "ROCE", "company_value": "10.39%", "sector_value": "16.9%" },
    { "name": "EV/EBITDA", "company_value": "10.25", "sector_value": "6.94" }
  ]
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request. Possible values: `success`, `error` |
| data | array | List of key financial ratio entries |
| data[].name | string | Ratio name. Possible values: `P/E`, `P/B`, `ROA`, `ROE`, `ROCE`, `EV/EBITDA` |
| data[].company_value | string | Current ratio value for the requested company |
| data[].sector_value | string | Sector benchmark value for the same ratio |

### Ratio Definitions

- **P/E** - Price-to-Earnings ratio: market price per share divided by earnings per share.
- **P/B** - Price-to-Book ratio: market price per share divided by book value per share.
- **ROA** - Return on Assets: net income as a percentage of total assets.
- **ROE** - Return on Equity: net income as a percentage of shareholders' equity.
- **ROCE** - Return on Capital Employed: EBIT as a percentage of capital employed.
- **EV/EBITDA** - Enterprise Value divided by Earnings Before Interest, Taxes, Depreciation, and Amortisation.

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1206 | Invalid ISIN - The provided ISIN is invalid |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/key-ratios'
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
const url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/key-ratios';
const headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
axios.get(url, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
