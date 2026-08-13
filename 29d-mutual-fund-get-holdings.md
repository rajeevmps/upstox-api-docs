# Get Holdings API

## Overview

Retrieves the list of mutual fund holdings for the user. The data reflects the user's current mutual fund portfolio, enabling tracking of investment performance and allocation.

## Endpoint

**GET** `https://api.upstox.com/v2/mf/holdings`

## Request Headers

- `accept: application/json`
- `Authorization: Bearer {your_access_token}`

## Response (200)

```json
{
  "status": "success",
  "data": [
    {
      "instrument_key": "INF200K01T51",
      "folio": "3108290884",
      "fund": "SBI SMALL CAP FUND - DIRECT PLAN - GROWTH",
      "pnl": -703.68,
      "quantity": 110.0,
      "average_price": 181.80,
      "last_price": 175.43,
      "last_price_date": "2026-03-06",
      "pledged_quantity": 0
    }
  ]
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request |
| data | array | List of mutual fund holdings |
| data[].instrument_key | string | Fund ISIN when available |
| data[].folio | string | Folio number when available |
| data[].fund | string | Fund display name |
| data[].pnl | number | Unrealized profit or loss |
| data[].quantity | number | Units held |
| data[].average_price | number | Average cost per unit |
| data[].last_price | number | Last available NAV |
| data[].last_price_date | string | Date for which last NAV applies, format `YYYY-MM-DD` |
| data[].pledged_quantity | number | Units pledged when applicable |

## Error Codes

Errors follow the standard API error format. Ensure the request is authenticated and your account has access to mutual fund data.

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/mf/holdings'
headers = {
    'accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}',
}
print(requests.get(url, headers=headers).json())
```

## Node.js Example

```javascript
const axios = require('axios');

axios.get('https://api.upstox.com/v2/mf/holdings', {
  headers: {
    accept: 'application/json',
    Authorization: 'Bearer {your_access_token}',
  },
}).then(r => console.log(r.data));
```
