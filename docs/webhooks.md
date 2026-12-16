# Webhooks

Webhooks tell your server when something happens on your account, so you do not have to poll. Manage endpoints with the [Webhooks API](api-reference/webhooks.md) (scope `manage`) or in the dashboard under **Developers**.

## Events

| Event | When |
|---|---|
| `order.delivered` | An ordered service is delivered and ready to use. |
| `order.failed` | An ordered service could not be delivered; the amount is credited back. |
| `service.expiring` | A service expires soon and will not renew automatically. |
| `service.expired` | A service has expired. |
| `traffic.low` | A residential pool or a sub-user is running low on traffic. |
| `balance.low` | Your balance fell under the alert threshold. |

`GET /webhooks/events` lists them too.

## Payload

```json
{
  "id": "evt_...",
  "type": "order.delivered",
  "created_at": "2026-12-08T12:00:00Z",
  "api_version": "2026-12-08",
  "test": false,
  "data": {}
}
```

## Delivery

- We `POST` each event as JSON to your endpoints, signed in the `PM-Signature` header.
- Answer with any `2xx` within 10 seconds.
- Failures are retried with back-off (30 s, 2 min, 8 min, 32 min, then up to every 6 h) for 8 attempts.
- Use the event `id` to ignore duplicates.
- Webhook URLs must be public `https` addresses (`422 webhook_url_refused` otherwise).
- `POST /webhooks/{id}/test` sends a test event (`"test": true`); `GET /webhooks/{id}/deliveries` shows past attempts and `POST .../retry` sends one again.

## Create an endpoint

```bash
curl -X POST https://dashboard.proxy.monster/api/v1/webhooks \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/hooks/proxy-monster","events":["order.delivered","balance.low"]}'
```

The answer includes the endpoint `secret`, shown once. Rotate it with `POST /webhooks/{id}/rotate-secret`.

## Verify the signature

The `PM-Signature` header looks like `t=1765195200,v1=5257a869...`. Compute HMAC-SHA256 of `"<t>.<raw body>"` with your endpoint secret (hex) and compare it, in constant time, with each `v1` value. During a secret rotation the header carries two `v1` values: accept either. Refuse timestamps older than 5 minutes.

Always verify against the **raw** request body, before any JSON parsing.

```python
import hashlib
import hmac
import time

def verify(secret: str, header: str, body: bytes, tolerance: int = 300) -> bool:
    parts = [p.split("=", 1) for p in header.split(",")]
    t = next((v for k, v in parts if k == "t"), None)
    sigs = [v for k, v in parts if k == "v1"]
    if not t or not sigs or abs(time.time() - int(t)) > tolerance:
        return False
    expected = hmac.new(secret.encode(), f"{t}.".encode() + body, hashlib.sha256).hexdigest()
    return any(hmac.compare_digest(expected, s) for s in sigs)
```

```javascript
import { createHmac, timingSafeEqual } from "node:crypto";

export function verify(secret, header, rawBody, tolerance = 300) {
  const parts = header.split(",").map((p) => p.split("="));
  const t = parts.find(([k]) => k === "t")?.[1];
  const sigs = parts.filter(([k]) => k === "v1").map(([, v]) => v);
  if (!t || !sigs.length || Math.abs(Date.now() / 1000 - Number(t)) > tolerance) return false;
  const expected = Buffer.from(createHmac("sha256", secret).update(`${t}.${rawBody}`).digest("hex"));
  return sigs.some((s) => s.length === expected.length && timingSafeEqual(Buffer.from(s), expected));
}
```

### Flask receiver

```python
import os
from flask import Flask, abort, request

app = Flask(__name__)
SECRET = os.environ["PM_WEBHOOK_SECRET"]
seen = set()

@app.post("/hooks/proxy-monster")
def hook():
    if not verify(SECRET, request.headers.get("PM-Signature", ""), request.get_data()):
        abort(400)
    event = request.get_json()
    if event["id"] in seen:
        return "", 200
    seen.add(event["id"])
    if event["type"] == "order.delivered":
        ...  # fetch the proxy list of the delivered service
    return "", 200
```
