# Cancel Payout API

## Overview

The Cancel Payout API cancels a pending fund withdrawal request. Only requests currently in `RECEIVED` status can be cancelled — once a request moves to processing it can no longer be cancelled. IMPS requests cannot be cancelled once initiated.

## Endpoint

**DELETE** `https://api.upstox.com/v2/user/payments/payout/{transaction_id}`

## Request Headers

```
Content-Type: application/json
Accept: application/json
Authorization: Bearer {your_access_token}
```

## Path Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| transaction_id | Yes | string | Unique identifier returned by the Payout Request API for the transaction to be cancelled |

## Response (200)

```json
{
  "status": "success",
  "data": {
    "transaction_id": "ABC123XYZ-GC0173-7HIMPSABC",
    "message": "Your withdrawal request of Amount 110.10 is deleted successfully."
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request |
| data | object | Cancellation confirmation record |
| data.transaction_id | string | Unique identifier of the cancelled payout transaction |
| data.message | string | User-facing confirmation message |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI100500 | Withdrawal request cannot be cancelled (no longer in received status), or the transaction was not found / does not belong to the authenticated user |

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
response = requests.delete(url, headers=headers)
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
axios.delete(url, { headers })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
