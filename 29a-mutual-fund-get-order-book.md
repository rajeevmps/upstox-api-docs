# Get Order Book API

## Overview

Retrieves a paginated list of mutual fund orders for the user. The response can be filtered by order status and transaction type, with pagination managed through the `page_number` and `records` parameters.

## Endpoint

**GET** `https://api.upstox.com/v2/mf/orders`

## Request Headers

- `accept: application/json`
- `Authorization: Bearer {your_access_token}`

## Query Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| status | No | string | Filter by order status: `ALL`, `ARCHIVED`, `NEW`, `PENDING`, `OPEN`, `INPROCESS`, `COMPLETED`, `PLACED`, `REJECTED`, `CREATED`, `PAYMENT_PENDING`, `FAILED`, `CANCELLED`, `VERIFIED`. Default: `ALL` |
| transaction_type | No | string | Filter by transaction type: `BUY`, `SELL`, `ALL`. Default: `ALL` |
| page_number | No | integer | Page number, starting from 1. Default: 1 |
| records | No | integer | Records per page. Default: 10, Max: 30 |

## Response (200)

```json
{
  "status": "success",
  "data": [
    {
      "instrument_key": "INF109K01Q49",
      "status": "INPROCESS",
      "status_message": "",
      "folio": "",
      "fund": "ICICI Prudential Liquid Fund Direct Plan Growth",
      "amount": 1000.0,
      "quantity": 0.0,
      "price": 0.0,
      "order_id": "ABC123-a9b52e90-3de6-4674-84b9-e3bcced7ec30",
      "exchange_order_id": "254657127",
      "order_timestamp": "2026-03-12 15:17:42",
      "exchange_timestamp": null,
      "transaction_type": "BUY",
      "last_price": 0.0,
      "average_price": 0.0,
      "settlement_id": "254657127",
      "variety": "REGULAR",
      "purchase_type": "FRESH",
      "last_price_date": "2026-03-06"
    }
  ],
  "meta_data": {
    "page": {
      "page_number": 1,
      "total_pages": 1,
      "records": 10,
      "total_records": 3
    }
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request. Typically `success` or `error` |
| data | array | List of mutual fund order objects |
| data[].instrument_key | string | Fund ISIN when available |
| data[].status | string | Current order status |
| data[].status_message | string | Human-readable status or rejection reason |
| data[].folio | string | Folio number when allotted |
| data[].fund | string | Fund or scheme display name |
| data[].amount | number | Order amount |
| data[].quantity | number | Units allotted or sold |
| data[].price | number | Price or NAV when available |
| data[].order_id | string | Unique order identifier |
| data[].exchange_order_id | string | Exchange order ID when available |
| data[].order_timestamp | string | When the order was registered, format `YYYY-MM-DD HH:mm:ss` |
| data[].exchange_timestamp | string | Exchange update time when available, format `YYYY-MM-DD HH:mm:ss` |
| data[].transaction_type | string | `BUY` or `SELL` |
| data[].last_price | number | Last known NAV |
| data[].average_price | number | Allotted or sold NAV |
| data[].settlement_id | string | Settlement ID when available |
| data[].variety | string | Order variety: `REGULAR` or `SIP` |
| data[].purchase_type | string | `FRESH` or `ADDITIONAL` when applicable |
| data[].last_price_date | string | Date for last NAV when available, format `YYYY-MM-DD` |
| meta_data | object | Pagination metadata |
| meta_data.page.page_number | integer | Current page |
| meta_data.page.total_pages | integer | Total pages |
| meta_data.page.records | integer | Page size used |
| meta_data.page.total_records | integer | Total rows across pages |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1173 | Records exceeds 30 limit |
| UDAPI1174 | page_number must be greater than or equal to 1 |
| UDAPI1196 | records must be greater than or equal to 1 |
| UDAPI1197 | Invalid status value |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/mf/orders'
params = {
    'page_number': 1,
    'records': 10,
}
headers = {
    'accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}',
}
try:
    response = requests.get(url, params=params, headers=headers)
    print('Response Code:', response.status_code)
    print('Response Body:', response.json())
except Exception as e:
    print('Error:', str(e))
```

## Node.js Example

```javascript
const axios = require('axios');

const url = 'https://api.upstox.com/v2/mf/orders';
const params = {
  page_number: 1,
  records: 10,
};
const headers = {
  accept: 'application/json',
  Authorization: 'Bearer {your_access_token}',
};

axios.get(url, { headers, params })
  .then(response => console.log('Response:', response.data))
  .catch(error => console.error('Error:', error.message));
```
