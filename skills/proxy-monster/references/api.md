# REST API essentials

- Base URL: `https://dashboard.proxy.monster/api/v1`
- Auth header: `Authorization: Bearer pm_live_...` (token scopes: `read`, `orders`, `manage`, `reseller`)
- OpenAPI: `https://dashboard.proxy.monster/api/v1/openapi.json`
- Money: `{ "amount_cents": 1250, "currency": "USD" }`. Dates: ISO 8601 UTC.
- Lists: `data`, `has_more`, `next_cursor`; pass `limit` and `cursor`.
- Purchases (`POST /orders`, `/services/{id}/renew`, `/services/{id}/top-up`, reseller sub-users and traffic moves) need an `Idempotency-Key` header.
- Errors: `{ "error": { "code", "message", "details", "request_id" } }`. Key codes: `insufficient_balance` (402), `insufficient_scope` (403), `spend_limit_exceeded` (403, above the limit set on the token, nothing bought), `out_of_stock` (409), `service_preparing` (409), `rate_limited` (429, honour `Retry-After`).

## Main endpoints

| Call | Use |
|---|---|
| `GET /account/balance` | Balance |
| `GET /products` | Catalogue and prices |
| `POST /quotes` | Exact price, buys nothing |
| `POST /orders` | Buy (scope `orders`), no `quote_id` needed |
| `GET /services` | The user's services |
| `GET /services/{id}` | Status and `access` (host, ports, username, password) |
| `GET /services/{id}/proxy-list` | Lines: `format`, `protocol`, `country`, `state`, `city`, `session`, `session_minutes`, `quantity`, `output` |
| `GET /services/{id}/usage`, `GET /usage` | Traffic |
| `POST /services/{id}/renew` | Renew (scope `orders`) |

## Order bodies

```json
{"product": "residential", "gb": 10}
{"product": "isp", "quantity": 20, "country": "DE", "months": 1}
{"product": "datacenter", "quantity": 5, "country": "US", "months": 1}
{"product": "rotating_datacenter", "days": 7}
{"product": "ipv6", "threads": 500, "months": 1}
{"product": "unlimited", "mbps": 200, "days": 30}
```

## Python

```python
import os
import uuid

import requests

API = "https://dashboard.proxy.monster/api/v1"
H = {"Authorization": f"Bearer {os.environ['PM_TOKEN']}"}
spec = {"product": "residential", "gb": 10}

quote = requests.post(f"{API}/quotes", headers=H, json=spec, timeout=30).json()
# show quote["total"] to the user and wait for an explicit yes before ordering
order = requests.post(f"{API}/orders", headers={**H, "Idempotency-Key": str(uuid.uuid4())}, json=spec, timeout=60).json()
```
