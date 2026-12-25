# Errors

Errors use one envelope. Use `code` in your logic (it is stable), show `message` to people, and quote `request_id` when you contact us.

```json
{
  "error": {
    "code": "insufficient_balance",
    "message": "Your balance does not cover this order. Top up your balance and retry.",
    "details": {},
    "request_id": "req_..."
  }
}
```

`details` is present when there is more to say: for `validation_error`, `details.issues` lists each invalid field.

## Codes

| Status | Code | Meaning |
|---|---|---|
| 401 | `unauthorized` | Missing, unknown, revoked or expired API token. |
| 401 | `test_mode_unavailable` | Test-mode tokens (pm_test_) are not available yet. Use a live token. |
| 403 | `account_disabled` | This account is disabled. |
| 403 | `email_not_verified` | Confirm the e-mail address of this account before creating API tokens or webhook endpoints. |
| 403 | `ip_not_allowed` | This token cannot be used from this IP address. |
| 403 | `insufficient_scope` | This token does not have the scope this endpoint requires. |
| 403 | `spend_limit_exceeded` | This purchase is above the spending limit set for this API key or connection. Nothing was bought. |
| 403 | `reseller_required` | The reseller programme is not enabled on this account. |
| 404 | `not_found` | Resource not found. |
| 405 | `method_not_allowed` | Method not allowed on this path. |
| 400 | `invalid_json` | The request body is not valid JSON. |
| 400 | `validation_error` | The request is invalid. See details.issues. |
| 400 | `idempotency_key_required` | This endpoint moves money: send an Idempotency-Key header. |
| 400 | `idempotency_key_invalid` | The Idempotency-Key must be 8 to 255 printable ASCII characters. |
| 402 | `insufficient_balance` | Your balance does not cover this order. Top up your balance and retry. |
| 409 | `idempotency_in_progress` | A request with this Idempotency-Key is still being processed. Retry in a few seconds. |
| 409 | `conflict` | The resource changed meanwhile. Reload it and retry. |
| 409 | `price_changed` | The price is no longer the quoted one. Nothing was bought. Ask for a new quote. |
| 409 | `quote_expired` | This quote has expired, was already used, or does not exist. Nothing was bought. Ask for a new quote. |
| 409 | `out_of_stock` | Not enough stock for this order right now. |
| 409 | `service_preparing` | This service is being prepared. Its access details will be available shortly. |
| 409 | `service_not_active` | This service is not active. |
| 409 | `action_not_supported` | This product does not support that action. |
| 409 | `limit_reached` | You have reached the limit for this resource. |
| 409 | `reseller_pool_missing` | You need an active residential plan to share traffic with sub-users. |
| 409 | `pool_exceeded` | Not enough unallocated traffic in your residential pool. |
| 409 | `reclaim_exceeds_unused` | You can only reclaim traffic the sub-user has not used yet. |
| 409 | `sub_user_not_active` | This sub-user is not active. |
| 422 | `idempotency_key_reused` | This Idempotency-Key was already used with a different request. |
| 422 | `quote_refused` | This configuration cannot be priced. See details. |
| 422 | `order_refused` | The order was refused. See details. |
| 422 | `webhook_url_refused` | Webhook URLs must be public https addresses. |
| 429 | `rate_limited` | Too many requests. Wait for the time in Retry-After. |
| 500 | `internal_error` | Something went wrong on our side. Retry later; quote the request_id if it persists. |
| 503 | `action_unavailable` | This action is temporarily unavailable. Retry later. |

## Handling errors

- **400**: fix the request; retrying the same request will fail again.
- **401 / 403**: check the token, its scopes and its IP allowlist.
- **403 `spend_limit_exceeded`**: nothing was bought. `details.limit` says which limit was reached (`per_order` or `per_24_hours`), with `details.maximum` and `details.requested`. Buy less, or raise the limit in the dashboard, then send the order again with a new `Idempotency-Key`. See [Spending limits](authentication.md#spending-limits).
- **402 `insufficient_balance`**: top up the balance in the dashboard, then retry with the same `Idempotency-Key`.
- **409**: the state does not allow the action right now; read the code (`out_of_stock`, `service_preparing`, ...).
- **409 `price_changed` / `quote_expired`**: only for purchases made from a quote through the [MCP server](mcp/README.md#quote-then-buy). REST API orders need no `quote_id`.
- **429**: wait for `Retry-After` seconds.
- **500 / 503**: retry later with back-off, with the same `Idempotency-Key` for purchases.

```python
import os, time, uuid
import requests

def place_order(spec, tries=4):
    key = str(uuid.uuid4())  # one key for every retry of this purchase
    for attempt in range(tries):
        r = requests.post(
            "https://dashboard.proxy.monster/api/v1/orders",
            headers={"Authorization": f"Bearer {os.environ['PM_TOKEN']}", "Idempotency-Key": key},
            json=spec,
            timeout=60,
        )
        if r.status_code in (429, 500, 503) or (r.status_code == 409 and r.json()["error"]["code"] == "idempotency_in_progress"):
            time.sleep(int(r.headers.get("Retry-After", 2 ** attempt)))
            continue
        if not r.ok:
            err = r.json()["error"]
            raise RuntimeError(f"{err['code']}: {err['message']} (request {err['request_id']})")
        return r.json()
    raise RuntimeError("gave up")
```
