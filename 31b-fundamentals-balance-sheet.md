# Get Balance Sheet API

## Overview

The Get Balance Sheet API retrieves historical balance sheet data for a company identified by its ISIN. The response contains total assets and total liabilities across multiple reporting periods, and can be filtered by statement type (`consolidated` or `standalone`). All monetary values are in Indian Rupees (Crore).

## Endpoint

**GET** `https://api.upstox.com/v2/fundamentals/:isin/balance-sheet`

## Request Headers

```
Accept: application/json
Authorization: Bearer {your_access_token}
```

## Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| isin | string | International Securities Identification Number (ISIN) of the company. Example: `INE002A01018`. Required. |

## Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| type | string | Financial statement type. Allowed values: `consolidated`, `standalone`. Default: `consolidated`. Optional. |
| fs | boolean | When set to `true`, the response includes a detailed line-item breakdown in the `full_statement` field. Optional. |

## Response (200)

```json
{
  "status": "success",
  "data": {
    "type": "consolidated",
    "time_period": "yearly",
    "units_in": "crore",
    "history": [
      {
        "total_asset": 1950121,
        "total_liability": 940495,
        "period": "Mar 2025"
      },
      {
        "total_asset": 1755986,
        "total_liability": 830198,
        "period": "Mar 2024"
      },
      {
        "total_asset": 1607431,
        "total_liability": 778550,
        "period": "Mar 2023"
      },
      {
        "total_asset": 1499665,
        "total_liability": 610681,
        "period": "Mar 2022"
      }
    ],
    "full_statement": [
      {
        "particular": "Non-Current Assets",
        "history": [
          { "period": "Mar 2025", "value": 1450851 },
          { "period": "Mar 2024", "value": 1285886 },
          { "period": "Mar 2023", "value": 1182135 },
          { "period": "Mar 2022", "value": 1152646 }
        ]
      },
      {
        "particular": "Current Assets",
        "history": [
          { "period": "Mar 2025", "value": 499270 },
          { "period": "Mar 2024", "value": 470100 },
          { "period": "Mar 2023", "value": 425296 },
          { "period": "Mar 2022", "value": 347019 }
        ]
      },
      {
        "particular": "Total Assets",
        "history": [
          { "period": "Mar 2025", "value": 1950121 },
          { "period": "Mar 2024", "value": 1755986 },
          { "period": "Mar 2023", "value": 1607431 },
          { "period": "Mar 2022", "value": 1499665 }
        ]
      },
      {
        "particular": "Current Liabilities",
        "history": [
          { "period": "Mar 2025", "value": 453737 },
          { "period": "Mar 2024", "value": 397367 },
          { "period": "Mar 2023", "value": 395743 },
          { "period": "Mar 2022", "value": 308662 }
        ]
      },
      {
        "particular": "Net Current Asset",
        "history": [
          { "period": "Mar 2025", "value": 45533 },
          { "period": "Mar 2024", "value": 72733 },
          { "period": "Mar 2023", "value": 29553 },
          { "period": "Mar 2022", "value": 38357 }
        ]
      },
      {
        "particular": "Non-Current Liabilities",
        "history": [
          { "period": "Mar 2025", "value": 486758 },
          { "period": "Mar 2024", "value": 432831 },
          { "period": "Mar 2023", "value": 382807 },
          { "period": "Mar 2022", "value": 302019 }
        ]
      },
      {
        "particular": "Equity Capital",
        "history": [
          { "period": "Mar 2025", "value": 1009626 },
          { "period": "Mar 2024", "value": 925788 },
          { "period": "Mar 2023", "value": 828881 },
          { "period": "Mar 2022", "value": 888984 }
        ]
      },
      {
        "particular": "Total Equity & Liabilities",
        "history": [
          { "period": "Mar 2025", "value": 1950121 },
          { "period": "Mar 2024", "value": 1755986 },
          { "period": "Mar 2023", "value": 1607431 },
          { "period": "Mar 2022", "value": 1499665 }
        ]
      }
    ]
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request. Possible values: `success`, `error` |
| data.type | string | Financial statement type. Possible values: `consolidated`, `standalone` |
| data.time_period | string | Reporting period. Possible values: `yearly`, `quarterly` |
| data.units_in | string | Unit of monetary values. Value: `crore` |
| data.history | array | Summary balance sheet records ordered by reporting period (most recent first) |
| data.history[].total_asset | number | Total assets of the company for the period (in Crore) |
| data.history[].total_liability | number | Total liabilities of the company for the period (in Crore) |
| data.history[].period | string | Reporting period label, e.g. `Mar 2025` |
| data.full_statement | array | Detailed line-item breakdown of the balance sheet. Present only when `fs=true` is passed |
| data.full_statement[].particular | string | Label for the balance sheet line item, e.g. `Non-Current Assets`, `Current Assets` |
| data.full_statement[].history | array | Historical values for the line item across reporting periods |
| data.full_statement[].history[].period | string | Reporting period label, e.g. `Mar 2025` |
| data.full_statement[].history[].value | number | Monetary value for the period (in Crore) |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1206 | Invalid ISIN - The provided ISIN is invalid |
| UDAPI1207 | Invalid type - Allowed values: `consolidated`, `standalone` |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/balance-sheet'
params = {
    'type': 'consolidated',
    'fs': 'true'
}
headers = {
    'Accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}'
}
response = requests.get(url, params=params, headers=headers)
print(response.json())
```

## Node.js Example

```javascript
const axios = require('axios');
const url = 'https://api.upstox.com/v2/fundamentals/INE002A01018/balance-sheet';
axios.get(url, {
  params: { type: 'consolidated', fs: 'true' },
  headers: {
    'Accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}'
  }
}).then(response => console.log(response.data))
  .catch(error => console.error(error));
```
