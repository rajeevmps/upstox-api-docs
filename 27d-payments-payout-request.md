# Payout Request API

## Overview

The Payout Request API allows authenticated users to initiate a fund withdrawal to their primary registered bank account, using either NEFT (Standard) or IMPS (Instant) mode.

## Endpoint

**POST** `https://api.upstox.com/v2/user/payments/payout`

## Request Headers

```
Content-Type: application/json
Accept: application/json
Authorization: Bearer {your_access_token}
```

## Request Body Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| mode | Yes | string | Withdrawal mode. One of `NEFT` (Standard) or `IMPS` (Instant) |
| amount | Yes | number | Withdrawal amount in INR. Must satisfy the min/max bounds for the selected mode |

## Request Body Example

```json
{
  "mode": "IMPS",
  "amount": 5000.0
}
```

## Response (200)

```json
{
  "status": "success",
  "data": {
    "transaction_id": "ABC123XYZ-GC0173-7HIMPSABC",
    "status": "received",
    "mode": "IMPS",
    "amount": 5000.0,
    "currency": "INR",
    "eta": "2026-04-19 13:30:00",
    "created_at": "2026-04-19 13:25:56",
    "bank_name": "AXIS BANK",
    "message": "Your instant withdrawal request has been received. Funds will be credited within 5 minutes."
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request |
| data | object | Payout transaction record |
| data.transaction_id | string | Unique identifier for the payout transaction |
| data.status | string | Current state of the payout (RECEIVED, VALIDATING, APPROVED, TRANSFER_IN_PROGRESS, COMPLETED, REJECTED, REVERSED) |
| data.mode | string | Resolved payout mode (`NEFT` or `IMPS`) |
| data.amount | number | Withdrawal amount in INR |
| data.currency | string | Currency code, always INR |
| data.eta | string | Estimated completion time (yyyy-MM-dd HH:mm:ss) |
| data.created_at | string | Transaction creation timestamp (yyyy-MM-dd HH:mm:ss) |
| data.bank_name | string | Display name of the destination bank |
| data.message | string | User-facing status message |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1215 | Payout mode is required |
| UDAPI1216 | Payout mode must be `NEFT` or `IMPS` |
| UDAPI1217 | Payout amount is required |
| UDAPI1218 | Payout amount must be at least 100 |
| UDAPI100072 | The Funds service is accessible from 5:30 AM to 12:00 AM IST daily. Please try again during these service hours. |
| UDAPI100500 | Insufficient balance, an active withdrawal already exists, the account is inactive, or no bank account is registered |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/user/payments/payout'
headers = {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}'
}
data = {
    'mode': 'IMPS',
    'amount': 5000.0
}
response = requests.post(url, headers=headers, json=data)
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
const data = {
  mode: 'IMPS',
  amount: 5000.0
};
axios.post(url, data, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
