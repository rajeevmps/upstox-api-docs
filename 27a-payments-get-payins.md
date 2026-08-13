# Get Payins API

## Overview

The Get Payins API retrieves fund deposit (pay-in) transactions for the authenticated user, including amount, payment mode, status, bank name, and transaction ID. The response includes the most recent 20 transactions.

## Endpoint

**GET** `https://api.upstox.com/v2/user/payments/payin`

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
  "data": [
    {
      "amount": 16995.00,
      "mode": "NEFT",
      "status": "SUCCESS",
      "currency": "INR",
      "bank_name": "AXIS BANK",
      "transaction_id": "qws_0426_9680091",
      "created_at": "2026-04-19 16:35:36"
    },
    {
      "amount": 100,
      "mode": "UPI",
      "status": "SUCCESS",
      "currency": "INR",
      "bank_name": "AXIS BANK",
      "transaction_id": "order_Sx67XZ8jTEAHiJ",
      "created_at": "2026-06-03 14:17:27"
    }
  ]
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request |
| data | array | List of pay-in transaction records (most recent 20) |
| data[].amount | number | Transaction amount in rupees |
| data[].mode | string | Payment mode used (e.g. NET_BANKING, UPI, QR, NEFT) |
| data[].status | string | Transaction status (PENDING, SUCCESS, FAILED, CANCELLED) |
| data[].currency | string | Currency code, always INR |
| data[].bank_name | string | Name of the bank associated with the transaction |
| data[].transaction_id | string | Unique identifier for the transaction |
| data[].created_at | string | Timestamp of transaction creation (yyyy-MM-dd HH:mm:ss) |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/user/payments/payin'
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
const url = 'https://api.upstox.com/v2/user/payments/payin';
const headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
axios.get(url, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
