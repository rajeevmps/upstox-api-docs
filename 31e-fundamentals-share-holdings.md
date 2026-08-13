# Get Share Holdings API

## Overview

The Get Share Holdings API retrieves the quarterly shareholding pattern for a company identified by its ISIN, breaking down ownership across shareholder categories (Promoters, FII, DII, Mutual Funds, Retail and Others) as percentages.

## Endpoint

**GET** `https://api.upstox.com/v2/fundamentals/:isin/share-holdings`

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
      "category": "promoters",
      "history": [
        { "period": "Mar 2026", "value": 50.0 },
        { "period": "Dec 2025", "value": 50.01 }
      ]
    },
    {
      "category": "fii",
      "history": [
        { "period": "Mar 2026", "value": 18.67 }
      ]
    },
    {
      "category": "other_dii",
      "history": [
        { "period": "Mar 2026", "value": 10.77 }
      ]
    },
    {
      "category": "mutual_funds",
      "history": [
        { "period": "Mar 2026", "value": 9.78 }
      ]
    },
    {
      "category": "retail_and_other",
      "history": [
        { "period": "Mar 2026", "value": 10.79 }
      ]
    }
  ]
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request. Possible values: `success`, `error` |
| data | array | List of shareholding entries per category |
| data[].category | string | Shareholder type. Possible values: `promoters`, `fii`, `other_dii`, `mutual_funds`, `retail_and_other` |
| data[].history | array | Quarterly shareholding records |
| data[].history[].period | string | Reporting quarter, e.g. `Mar 2026` |
| data[].history[].value | number | Percentage of shares held for the period |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1206 | Invalid ISIN - The provided ISIN is invalid |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/share-holdings'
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
const url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/share-holdings';
const headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
axios.get(url, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
