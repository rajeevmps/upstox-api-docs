# Get News API

## Overview

Retrieve news articles for one or more instruments. Returns news published in the past 7 days (one week). News can be fetched by instrument keys, or scoped to your current positions or holdings.

## Endpoint

**GET** `https://api.upstox.com/v2/news`

## Request Headers

```
Accept: application/json
Authorization: Bearer {your_access_token}
```

## Query Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| category | Yes | string | Category of news to fetch. Allowed values: `instrument_keys`, `positions`, `holdings`. |
| instrument_keys | No | string | Comma-separated list of instrument keys. Required when `category` is `instrument_keys`. Maximum 30 keys per request. |
| page_number | No | integer | Page number for pagination. Range: 1-100. Default: 1. |
| page_size | No | integer | Number of records per page. Range: 1-100. Default: 100. |

## Response (200)

```json
{
  "status": "success",
  "data": {
    "NSE_EQ|INE040H01021": [
      {
        "heading": "SMIDs outperform: Nifty Smallcap 100, Nifty Midcap 100 rise over 2%; Suzlon Energy, Afcons Infra top gainers",
        "summary": "On a year-on-year basis, the Nifty Midcap 100 index has gained 13%, while the Nifty Smallcap 100 gauge rose 6%",
        "thumbnail": "https://assets.upstox.com/content/assets/images/news/traders-assemble-hero.webp",
        "article_link": "https://upstox.com/news/market-news/latest-updates/smids-outperform/article-181757/",
        "published_time": 1776251261821
      }
    ]
  },
  "metadata": {
    "page": {
      "page_number": 1,
      "page_size": 10,
      "total_records": 1,
      "total_pages": 1
    }
  }
}
```

## Response Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| data | object | Map keyed by instrument key (or grouping key), each holding an array of news articles |
| heading | string | News article headline |
| summary | string | Short summary of the article |
| thumbnail | string | URL of the article's thumbnail image |
| article_link | string | URL of the full article |
| published_time | integer | Publish timestamp, in epoch milliseconds |
| metadata.page | object | Pagination metadata: page_number, page_size, total_records, total_pages |

## Error Codes

| Code | Description |
|------|-------------|
| UDAPI1189 | Invalid category - the provided category is not valid. Allowed values: `instrument_keys`, `positions`, `holdings`. |
| UDAPI1190 | `instrument_keys` parameter is required when `category` is `instrument_keys`. |
| UDAPI1193 | News can be fetched for a maximum of 30 instrument keys per request. |

## Python Example

```python
import requests

url = 'https://api.upstox.com/v2/news'
params = {
    'category': 'instrument_keys',
    'instrument_keys': 'NSE_EQ|INE040H01021,NSE_EQ|INE002A01018'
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

axios.get('https://api.upstox.com/v2/news', {
  params: { category: 'positions' },
  headers: {
    'Accept': 'application/json',
    'Authorization': 'Bearer {your_access_token}'
  }
}).then(response => console.log(response.data))
  .catch(error => console.error('Error:', error));
```
