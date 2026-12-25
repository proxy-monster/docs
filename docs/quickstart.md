# API quick start

From zero to a working proxy list in five calls. Every call below uses `https://dashboard.proxy.monster/api/v1`.

## 1. Create a token

In your [dashboard](https://dashboard.proxy.monster), open **Developers → API tokens**, create a token with the `read` and `orders` scopes, and keep it in an environment variable. Because `orders` lets the token pay from your balance, we ask you to confirm it is you and to choose [spending limits](authentication.md#spending-limits), or no limit.

```bash
export PM_TOKEN="pm_live_..."
```

## 2. Check your balance

API orders are paid from your balance. Top it up in the dashboard first.

```bash
curl https://dashboard.proxy.monster/api/v1/account/balance \
  -H "Authorization: Bearer $PM_TOKEN"
```

## 3. Get a quote

A quote prices the order exactly as it will be charged, without buying anything.

```bash
curl -X POST https://dashboard.proxy.monster/api/v1/quotes \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"product":"datacenter","quantity":5,"months":1,"country":"US"}'
```

## 4. Place the order

Send a fresh `Idempotency-Key` with each new order: if the network fails, retry with the same key and you will never be charged twice.

```bash
curl -X POST https://dashboard.proxy.monster/api/v1/orders \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"product":"datacenter","quantity":5,"months":1,"country":"US","external_ref":"SO-1042"}'
```

The answer is the order. Its `items[].service_id` is the service that holds your proxies.

## 5. Get your proxies

Once the order is delivered, export the proxy list in the format your tool expects. Subscribe to the `order.delivered` [webhook](webhooks.md) to know when.

```bash
curl "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/proxy-list?format=host_port_user_pass&output=txt" \
  -H "Authorization: Bearer $PM_TOKEN"
```

## The same flow in Python

```python
import os
import time
import uuid

import requests

API = "https://dashboard.proxy.monster/api/v1"
H = {"Authorization": f"Bearer {os.environ['PM_TOKEN']}"}
spec = {"product": "datacenter", "quantity": 5, "months": 1, "country": "US"}

quote = requests.post(f"{API}/quotes", headers=H, json=spec, timeout=30).json()
print("total:", quote["total"]["amount_cents"] / 100, "USD")

order = requests.post(
    f"{API}/orders",
    headers={**H, "Idempotency-Key": str(uuid.uuid4())},
    json=spec,
    timeout=60,
).json()
service_id = order["items"][0]["service_id"]

while True:
    service = requests.get(f"{API}/services/{service_id}", headers=H, timeout=30).json()
    if service["status"] == "active":
        break
    time.sleep(10)

lines = requests.get(
    f"{API}/services/{service_id}/proxy-list",
    headers=H,
    params={"format": "host_port_user_pass"},
    timeout=30,
).json()["lines"]
print("\n".join(lines))
```

## The same flow in Node.js

```javascript
const API = "https://dashboard.proxy.monster/api/v1";
const H = { Authorization: `Bearer ${process.env.PM_TOKEN}`, "Content-Type": "application/json" };
const spec = { product: "datacenter", quantity: 5, months: 1, country: "US" };

const quote = await (await fetch(`${API}/quotes`, { method: "POST", headers: H, body: JSON.stringify(spec) })).json();
console.log("total:", quote.total.amount_cents / 100, "USD");

const order = await (
  await fetch(`${API}/orders`, {
    method: "POST",
    headers: { ...H, "Idempotency-Key": crypto.randomUUID() },
    body: JSON.stringify(spec),
  })
).json();
const serviceId = order.items[0].service_id;

let service;
do {
  await new Promise((r) => setTimeout(r, 10_000));
  service = await (await fetch(`${API}/services/${serviceId}`, { headers: H })).json();
} while (service.status !== "active");

const list = await (await fetch(`${API}/services/${serviceId}/proxy-list?format=host_port_user_pass`, { headers: H })).json();
console.log(list.lines.join("\n"));
```

Next: the full [API reference](api-reference/README.md), [webhooks](webhooks.md), and [how to connect to the proxies](proxies/connection.md).
