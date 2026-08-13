# Get IPOs API

## Overview

The Get IPOs API retrieves a list of IPOs available on Indian exchanges. By default it returns currently open IPOs.

## Endpoint

**GET** `https://api.upstox.com/v2/ipos`

## Request Headers

```
Accept: application/json
Authorization: Bearer {your_access_token}
```

## Query Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| status | No | string | IPO status filter. Allowed values: `open`, `closed`, `listed`, `upcoming` (default: `open`) |
| issue_type | No | string | Issue type filter. Allowed values: `regular` (mainboard IPOs), `sme` (SME IPOs) (default: both) |
| page_number | No | integer | Page number for pagination (default: 1) |
| records | No | integer | Records per page (default: 20, max: 30) |

## Response (200)

```json
{
  "status": "success",
  "data": [
    {
      "id": "yaashvi-jewellers-limited-ipo",
      "symbol": "YAASHVI",
      "name": "Yaashvi Jewellers IPO",
      "status": "open",
      "isin": "INE1T6L01010",
      "issue_type": "sme",
      "issue_size": 44,
      "industry": "Diamond & Jewellery",
      "minimum_price": 83,
      "maximum_price": 83,
      "bidding_start_date": "2026-05-25",
      "bidding_end_date": "2026-05-27",
      "total_subscription": "0.0"
    }
  ],
  "meta_data": {
    "page": {
      "page_number": 1,
      "total_pages": 1,
      "records": 2,
      "total_records": 2
    }
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Outcome of the request. Possible values: `success`, `error` |
| data | array | Array of IPO objects matching the filter criteria |
| data[].id | string | Unique IPO identifier for use in the Get IPO Details endpoint |
| data[].symbol | string | Stock exchange ticker symbol |
| data[].name | string | Full name of the IPO |
| data[].status | string | Current IPO status. Possible values: `open`, `closed`, `listed`, `upcoming` |
| data[].isin | string | International Securities Identification Number |
| data[].issue_type | string | `regular` (mainboard) or `sme` |
| data[].issue_size | number | Total issue size in crores (INR) |
| data[].industry | string | Industry sector of the company |
| data[].minimum_price | number | Minimum price of the price band (in INR). `0` if not yet announced |
| data[].maximum_price | number | Maximum price of the price band (in INR). `0` if not yet announced |
| data[].bidding_start_date | string | Bidding open date in `YYYY-MM-DD` format |
| data[].bidding_end_date | string | Bidding close date in `YYYY-MM-DD` format |
| data[].total_subscription | string | Overall subscription multiple as a decimal string |
| meta_data.page.page_number | integer | Current page number returned |
| meta_data.page.total_pages | integer | Total number of pages available |
| meta_data.page.records | integer | Number of records in the current page |
| meta_data.page.total_records | integer | Total matching IPOs across all pages |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1219 | Invalid IPO status - the provided `status` value is not valid |
| UDAPI1220 | Invalid issue type - the provided `issue_type` value is not valid |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/ipos'
headers = {
    'Accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}'
}
params = {
    'status': 'open',
    'issue_type': 'regular',
    'page_number': 1,
    'records': 30
}
response = requests.get(url, headers=headers, params=params)
print(response.json())
```

## Node.js Example

```javascript
const axios = require('axios');
const url = 'https://api.upstox.com/v2/ipos';
const headers = {
  'Accept': 'application/json',
  'Authorization': 'Bearer {your_access_token}'
};
const params = {
  status: 'open',
  issue_type: 'regular',
  page_number: 1,
  records: 30
};
axios.get(url, { headers, params })
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```
