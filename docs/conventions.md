# Conventions

Base URL: `https://dashboard.proxy.monster/api/v1`. API version: `2026-12-08`.

## JSON

Requests and responses are JSON (UTF-8). Unknown fields in a request are ignored.

## Money

Money is an object `{ "amount_cents": 1250, "currency": "USD" }` with an integer amount in cents of US dollars.

## Dates

Dates are ISO 8601 strings in UTC, such as `2026-12-08T12:00:00Z`.

## Pagination

Lists are paginated. Pass `limit` (default 25; the maximum is given per endpoint in the [API reference](api-reference/README.md)) and, for the next page, the `next_cursor` of the previous page as `cursor`. `has_more` tells whether another page exists.

```bash
curl "https://dashboard.proxy.monster/api/v1/services?limit=50" -H "Authorization: Bearer $PM_TOKEN"
curl "https://dashboard.proxy.monster/api/v1/services?limit=50&cursor=NEXT_CURSOR" -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os
import requests

def all_services():
    url = "https://dashboard.proxy.monster/api/v1/services"
    headers = {"Authorization": f"Bearer {os.environ['PM_TOKEN']}"}
    params = {"limit": 100}
    while True:
        page = requests.get(url, headers=headers, params=params, timeout=30).json()
        yield from page["data"]
        if not page.get("has_more"):
            break
        params["cursor"] = page["next_cursor"]
```

## Services being prepared

A service whose gateway address is being set up has the status `preparing`: its access details arrive shortly. Calls that need them answer `409 service_preparing` meanwhile. Subscribe to the `order.delivered` [webhook](webhooks.md) to know when a service is ready.

## Idempotency

Every request that spends money (orders, renewals, top-ups, sub-users, traffic moves) needs an `Idempotency-Key` header: 8 to 255 printable ASCII characters; a UUID works.

- Retrying with the same key returns the first answer, with the header `Idempotent-Replayed: true`, and never buys twice.
- Keys are kept 7 days.
- Reusing a key with a different body is refused with `422 idempotency_key_reused`.
- A key still being processed answers `409 idempotency_in_progress`: retry a few seconds later.

Generate a new key for each new purchase, and reuse it only to retry that same purchase after a network failure.

## Rate limits

Each token may send 120 requests per minute by default, and each IP 600. Every answer carries:

| Header | Meaning |
|---|---|
| `RateLimit-Limit` | Requests allowed in the current window |
| `RateLimit-Remaining` | Requests left in the current window |
| `RateLimit-Reset` | Seconds until the window resets |

A refused request answers `429 rate_limited` with `Retry-After` (seconds).

## Request ids

Every answer carries a `Request-Id` header, also present in error bodies as `request_id`. Quote it when you contact support.
