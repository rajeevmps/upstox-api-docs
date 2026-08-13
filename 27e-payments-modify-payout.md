# Modify Payout API

## Overview

The Modify Payout API updates the amount of an existing pending fund withdrawal (payout) request. Only requests currently in `RECEIVED` status can be modified.

## Endpoint

**PUT** `https://api.upstox.com/v2/user/payments/payout/{transaction_id}`

## Request Headers

```
Content-Type: application/json
Accept: application/json
Authorization: Bearer {your_access_token}
```

## Path Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| transaction_id | Yes | string | Unique identifier of the pending payout transaction to modify |

## Request Body Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| amount | Yes | number | Updated withdrawal amount in INR. Must satisfy the min/max bounds for the mode of the original request |

## Request Body Example

```json
{
  "amount": 10000.0
}
```

## Response (200)

```json
{
  "status": "success",
  "data": {
    "transaction_id": "ABC123XYZ-GC0173-7HIMPSABC",
    "status": "received",
    "mode": "NEFT",
    "amount": 10000.0,
    "currency": "INR",
    "eta": "2026-04-19 14:00:00",
    "created_at": "2026-04-19 13:25:56",
    "bank_name": "AXIS BANK",
    "message": "Your withdrawal request has been updated successfully."
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request |
| data | object | Updated payout transaction record |
| data.transaction_id | string | Unique identifier for the payout transaction |
| data.status | string | Current state of the payout (RECEIVED, VALIDATING, APPROVED, TRANSFER_IN_PROGRESS, COMPLETED, REJECTED, REVERSED) |
| data.mode | string | Resolved payout mode of the original request (`NEFT` or `IMPS`) |
| data.amount | number | Updated withdrawal amount in INR |
| data.currency | string | Currency code, always INR |
| data.eta | string | Updated estimated completion time (yyyy-MM-dd HH:mm:ss) |
| data.created_at | string | Original transaction creation timestamp (yyyy-MM-dd HH:mm:ss) |
| data.bank_name | string | Display name of the destination bank |
| data.message | string | User-facing status message |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1217 | Payout amount is required |
| UDAPI1218 | Payout amount must be at least 100 |
| UDAPI100500 | Withdrawal request cannot be modified, or the withdrawal amount is greater than the available balance |
| UDAPI100072 | The Funds service is accessible from 5:30 AM to 12:00 AM IST daily |

## Python Example

```python
import requests

transaction_id = 'ABC123XYZ-GC0173-7HIMPSABC'
url = f'https://api.upstox.com/v2/user/payments/payout/{transaction_id}'
headers = {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}'
}
data = {
    'amount': 10000.0
}
response = requests.put(url, headers=headers, json=data)
print(response.json())
```

## Node.js Example

```javascript
const axios = require('axios');
const transactionId = 'ABC123XYZ-GC0173-7HIMPSABC';
const url = `https://api.upstox.com/v2/user/payments/payout/${transactionId}`;
const headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
const data = {
  amount: 10000.0
};
axios.put(url, data, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
