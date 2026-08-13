# Get Payouts API

## Overview

The Get Payouts API retrieves fund withdrawal (payout) transactions for the authenticated user, including amount, payment mode, status, bank name, transaction ID, and estimated completion time. The response includes the most recent 20 transactions.

## Endpoint

**GET** `https://api.upstox.com/v2/user/payments/payout`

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
      "transaction_id": "qws_0426_9680091",
      "status": "COMPLETED",
      "mode": "NEFT",
      "amount": 16995.00,
      "currency": "INR",
      "eta": "2026-04-19 13:30:00",
      "created_at": "2026-04-19 13:25:56",
      "bank_name": "AXIS BANK"
    }
  ]
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request |
| data | array | List of payout transaction records (most recent 20) |
| data[].transaction_id | string | Unique identifier for the transaction |
| data[].status | string | Payout status (RECEIVED, VALIDATING, APPROVED, TRANSFER_IN_PROGRESS, COMPLETED, REJECTED, REVERSED) |
| data[].mode | string | Payment mode used (NEFT or IMPS) |
| data[].amount | number | Withdrawal amount in rupees |
| data[].currency | string | Currency code, always INR |
| data[].eta | string | Estimated completion time (yyyy-MM-dd HH:mm:ss) |
| data[].created_at | string | Timestamp of transaction creation (yyyy-MM-dd HH:mm:ss) |
| data[].bank_name | string | Name of the destination bank |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/user/payments/payout'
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
const url = 'https://api.upstox.com/v2/user/payments/payout';
const headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
axios.get(url, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
