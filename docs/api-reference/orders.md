# Orders

Orders are paid from your balance at once. Always send an Idempotency-Key.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `POST` | `/orders` | [Place an order](#place-an-order) |
| `GET` | `/orders` | [List orders](#list-orders) |
| `GET` | `/orders/{id}` | [Get an order](#get-an-order) |

## Place an order

`POST /orders`

Buys one product and pays it from your balance at once. Returns 402 insufficient_balance when the balance does not cover it. Replays with the same Idempotency-Key return the first response and never buy twice.

**Scope:** `orders` (spends from your balance)  
**Operation id:** `createOrder`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `Idempotency-Key` | header | string | yes | Unique key for this operation (8 to 255 printable ASCII characters, a UUID works). Retrying with the same key returns the first response instead of buying twice. |

### Request body

One of the following shapes, chosen by `product`:

**`residential`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"residential"` | yes |  |
| `gb` | integer | yes | Traffic in GB (never expires). |

**`unlimited`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"unlimited"` | yes |  |
| `mbps` | integer | yes | Speed in Mbps. |
| `days` | `0` \| `1` \| `7` \| `30` \| `60` | yes | Days, or 0 for 1 hour (200 Mbps only, cannot be renewed). |

**`isp`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"isp"` | yes |  |
| `quantity` | integer | yes | Number of IPs. |
| `months` | integer | no |  |
| `country` | string | yes | ISO 3166-1 alpha-2 country code (GB, not UK). |

**`datacenter`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"datacenter"` | yes |  |
| `quantity` | integer | yes | Number of IPs. |
| `months` | integer | no |  |
| `country` | string | yes | ISO 3166-1 alpha-2 country code (GB, not UK). |

**`rotating_datacenter`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"rotating_datacenter"` | yes |  |
| `days` | `1` \| `7` \| `30` | yes |  |

**`ipv6`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"ipv6"` | yes |  |
| `threads` | integer | yes |  |
| `months` | integer | no |  |

Plus, for every product:

| Field | Type | Required | Description |
|---|---|---|---|
| `label` | string \| null | no | Your name for the service (shown in lists and the dashboard). |
| `external_ref` | string \| null | no | Your own reference (e.g. your customer's order id); returned on the order and in webhooks. |
| `auto_renew` | boolean | no | Renew automatically before expiry: from the balance, then from the card saved for automatic payments, if there is one (default false for API orders). |
| `promo_code` | string \| null | no |  |
| `whitelist_ips` | array of string | no | IPs (or CIDR ranges) allowed to use the proxies without a password, set at delivery. Products without IP authorisation ignore it. |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/orders" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"product": "datacenter", "quantity": 5, "months": 1, "country": "US", "label": "shop-42", "external_ref": "SO-1042"}'
```

```python
import os
import uuid

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/orders",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
        "Idempotency-Key": str(uuid.uuid4()),
    },
    json={"product": "datacenter", "quantity": 5, "months": 1, "country": "US", "label": "shop-42", "external_ref": "SO-1042"},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/orders", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Idempotency-Key": crypto.randomUUID(),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"product": "datacenter", "quantity": 5, "months": 1, "country": "US", "label": "shop-42", "external_ref": "SO-1042"}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`201` Place an order

```json
{
  "id": "abc123",
  "number": 1,
  "status": "awaiting_payment",
  "fulfilment": "not_started",
  "error": {
    "code": "string",
    "message": "string"
  },
  "subtotal": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "discount": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "total": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "items": [
    {
      "type": "new_service",
      "description": "string",
      "quantity": 1,
      "amount": {
        "amount_cents": 1250,
        "currency": "USD"
      },
      "service_id": "abc123",
      "label": "string",
      "external_ref": "string"
    }
  ],
  "created_at": "2026-12-08T12:00:00Z",
  "paid_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `number` | integer | Invoice number. |
| `status` | `awaiting_payment` \| `paid` \| `cancelled` \| `refunded` |  |
| `fulfilment` | `not_started` \| `processing` \| `delivered` \| `partially_delivered` \| `failed` |  |
| `error` | object \| null | First delivery failure of the order, when fulfilment is `failed` or `partially_delivered`. |
| `subtotal` | object |  |
| `subtotal.amount_cents` | integer | Integer amount in cents. |
| `subtotal.currency` | `"USD"` |  |
| `discount` | object |  |
| `discount.amount_cents` | integer | Integer amount in cents. |
| `discount.currency` | `"USD"` |  |
| `total` | object |  |
| `total.amount_cents` | integer | Integer amount in cents. |
| `total.currency` | `"USD"` |  |
| `items` | array of object |  |
| `items[].type` | `new_service` \| `renewal` \| `traffic_top_up` \| `balance_top_up` \| `adjustment` |  |
| `items[].description` | string |  |
| `items[].quantity` | integer |  |
| `items[].amount` | object |  |
| `items[].amount.amount_cents` | integer | Integer amount in cents. |
| `items[].amount.currency` | `"USD"` |  |
| `items[].service_id` | string \| null |  |
| `items[].label` | string \| null |  |
| `items[].external_ref` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `paid_at` | string \| null |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json`, `idempotency_key_required` |
| 401 | `unauthorized` |
| 402 | `insufficient_balance` |
| 403 | `insufficient_scope`, `spend_limit_exceeded` |
| 409 | `out_of_stock`, `idempotency_in_progress` |
| 422 | `quote_refused`, `order_refused`, `idempotency_key_reused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## List orders

`GET /orders`

Your orders, newest first. Filter by status or by your external_ref.

**Scope:** `read`  
**Operation id:** `listOrders`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Page size (default 25, at most the documented maximum). |
| `cursor` | query | string | no | Opaque cursor from `next_cursor` of the previous page. |
| `status` | query | `awaiting_payment` \| `paid` \| `cancelled` \| `refunded` | no |  |
| `external_ref` | query | string | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/orders" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/orders",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/orders", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List orders

```json
{
  "data": [
    {
      "id": "abc123",
      "number": 1,
      "status": "awaiting_payment",
      "fulfilment": "not_started",
      "error": {
        "code": "string",
        "message": "string"
      },
      "subtotal": {
        "amount_cents": 1250,
        "currency": "USD"
      },
      "discount": {
        "amount_cents": 1250,
        "currency": "USD"
      },
      "total": {
        "amount_cents": 1250,
        "currency": "USD"
      },
      "items": [
        {
          "type": "new_service",
          "description": "string",
          "quantity": 1,
          "amount": {
            "amount_cents": null,
            "currency": null
          },
          "service_id": "abc123",
          "label": "string",
          "external_ref": "string"
        }
      ],
      "created_at": "2026-12-08T12:00:00Z",
      "paid_at": "2026-12-08T12:00:00Z"
    }
  ],
  "has_more": false,
  "next_cursor": "string"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `data` | array of object |  |
| `data[].id` | string |  |
| `data[].number` | integer | Invoice number. |
| `data[].status` | `awaiting_payment` \| `paid` \| `cancelled` \| `refunded` |  |
| `data[].fulfilment` | `not_started` \| `processing` \| `delivered` \| `partially_delivered` \| `failed` |  |
| `data[].error` | object \| null | First delivery failure of the order, when fulfilment is `failed` or `partially_delivered`. |
| `data[].subtotal` | object |  |
| `data[].subtotal.amount_cents` | integer | Integer amount in cents. |
| `data[].subtotal.currency` | `"USD"` |  |
| `data[].discount` | object |  |
| `data[].discount.amount_cents` | integer | Integer amount in cents. |
| `data[].discount.currency` | `"USD"` |  |
| `data[].total` | object |  |
| `data[].total.amount_cents` | integer | Integer amount in cents. |
| `data[].total.currency` | `"USD"` |  |
| `data[].items` | array of object |  |
| `data[].items[].type` | `new_service` \| `renewal` \| `traffic_top_up` \| `balance_top_up` \| `adjustment` |  |
| `data[].items[].description` | string |  |
| `data[].items[].quantity` | integer |  |
| `data[].items[].amount` | object |  |
| `data[].items[].service_id` | string \| null |  |
| `data[].items[].label` | string \| null |  |
| `data[].items[].external_ref` | string \| null |  |
| `data[].created_at` | string | ISO 8601 date-time, UTC. |
| `data[].paid_at` | string \| null |  |
| `has_more` | boolean |  |
| `next_cursor` | string \| null | Pass as `cursor` to read the next page; null on the last page. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Get an order

`GET /orders/{id}`

One order with its payment status and delivery progress.

**Scope:** `read`  
**Operation id:** `getOrder`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/orders/ID" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/orders/ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/orders/ID", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get an order

```json
{
  "id": "abc123",
  "number": 1,
  "status": "awaiting_payment",
  "fulfilment": "not_started",
  "error": {
    "code": "string",
    "message": "string"
  },
  "subtotal": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "discount": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "total": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "items": [
    {
      "type": "new_service",
      "description": "string",
      "quantity": 1,
      "amount": {
        "amount_cents": 1250,
        "currency": "USD"
      },
      "service_id": "abc123",
      "label": "string",
      "external_ref": "string"
    }
  ],
  "created_at": "2026-12-08T12:00:00Z",
  "paid_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `number` | integer | Invoice number. |
| `status` | `awaiting_payment` \| `paid` \| `cancelled` \| `refunded` |  |
| `fulfilment` | `not_started` \| `processing` \| `delivered` \| `partially_delivered` \| `failed` |  |
| `error` | object \| null | First delivery failure of the order, when fulfilment is `failed` or `partially_delivered`. |
| `subtotal` | object |  |
| `subtotal.amount_cents` | integer | Integer amount in cents. |
| `subtotal.currency` | `"USD"` |  |
| `discount` | object |  |
| `discount.amount_cents` | integer | Integer amount in cents. |
| `discount.currency` | `"USD"` |  |
| `total` | object |  |
| `total.amount_cents` | integer | Integer amount in cents. |
| `total.currency` | `"USD"` |  |
| `items` | array of object |  |
| `items[].type` | `new_service` \| `renewal` \| `traffic_top_up` \| `balance_top_up` \| `adjustment` |  |
| `items[].description` | string |  |
| `items[].quantity` | integer |  |
| `items[].amount` | object |  |
| `items[].amount.amount_cents` | integer | Integer amount in cents. |
| `items[].amount.currency` | `"USD"` |  |
| `items[].service_id` | string \| null |  |
| `items[].label` | string \| null |  |
| `items[].external_ref` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `paid_at` | string \| null |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.
