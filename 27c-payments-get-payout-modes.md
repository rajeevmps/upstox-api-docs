# Get Payout Modes API

## Overview

The Get Payout Modes API retrieves the fund withdrawal modes available to the authenticated user — NEFT (Standard) and IMPS (Instant) — along with eligibility status and minimum/maximum withdrawal limits for each mode.

## Endpoint

**GET** `https://api.upstox.com/v2/user/payments/payout/modes`

## Request Headers

```
Content-Type: application/json
Accept: application/json
Authorization: Bearer {your_access_token}
```

## Response (200)

```json
{
  "status": "success",
  "data": {
    "neft": {
      "status": "ENABLED",
      "eligible": true,
      "min_amount": 100.0,
      "max_amount": 200000000.0,
      "currency": "INR",
      "eligible_amount": 15000.0
    },
    "imps": {
      "status": "ENABLED",
      "eligible": false,
      "min_amount": 100.0,
      "max_amount": 500000.0,
      "currency": "INR",
      "eligible_amount": 0.0
    }
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request |
| data | object | Map of available payout modes |
| data.neft | object | Standard (NEFT) withdrawal mode details |
| data.neft.status | string | Availability status of NEFT mode (`ENABLED` or `DISABLED`) |
| data.neft.eligible | boolean | Whether the user is eligible for NEFT withdrawal |
| data.neft.min_amount | number | Minimum withdrawal amount in INR |
| data.neft.max_amount | number | Maximum withdrawal amount in INR |
| data.neft.currency | string | Currency code, always INR |
| data.neft.eligible_amount | number | Amount currently available for NEFT withdrawal |
| data.imps | object | Instant (IMPS) withdrawal mode details |
| data.imps.status | string | Availability status of IMPS mode (`ENABLED` or `DISABLED`) |
| data.imps.eligible | boolean | Whether the user is eligible for IMPS withdrawal |
| data.imps.min_amount | number | Minimum withdrawal amount in INR |
| data.imps.max_amount | number | Maximum withdrawal amount in INR |
| data.imps.currency | string | Currency code, always INR |
| data.imps.eligible_amount | number | Amount currently available for IMPS withdrawal |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/user/payments/payout/modes'
headers = {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}'
}
response = requests.get(url, headers=headers)
print(response.json())
```

## Node.js Example

```javascript
const axios = require('axios');
const url = 'https://api.upstox.com/v2/user/payments/payout/modes';
const headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
axios.get(url, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
