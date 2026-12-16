# Invoices

Invoices of your account.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `GET` | `/invoices` | [List invoices](#list-invoices) |
| `GET` | `/invoices/{id}` | [Get an invoice](#get-an-invoice) |

## List invoices

`GET /invoices`

Your invoices, newest first.

**Scope:** `read`  
**Operation id:** `listInvoices`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Page size (default 25, at most the documented maximum). |
| `cursor` | query | string | no | Opaque cursor from `next_cursor` of the previous page. |
| `status` | query | `unpaid` \| `paid` \| `cancelled` \| `refunded` | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/invoices" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/invoices",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/invoices", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List invoices

```json
{
  "data": [
    {
      "id": "abc123",
      "number": 1,
      "status": "unpaid",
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
      "refunded": {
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
          "service_id": "abc123"
        }
      ],
      "via_api": false,
      "created_at": "2026-12-08T12:00:00Z",
      "due_at": "2026-12-08T12:00:00Z",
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
| `data[].number` | integer |  |
| `data[].status` | `unpaid` \| `paid` \| `cancelled` \| `refunded` |  |
| `data[].subtotal` | object |  |
| `data[].subtotal.amount_cents` | integer | Integer amount in cents. |
| `data[].subtotal.currency` | `"USD"` |  |
| `data[].discount` | object |  |
| `data[].discount.amount_cents` | integer | Integer amount in cents. |
| `data[].discount.currency` | `"USD"` |  |
| `data[].total` | object |  |
| `data[].total.amount_cents` | integer | Integer amount in cents. |
| `data[].total.currency` | `"USD"` |  |
| `data[].refunded` | object |  |
| `data[].refunded.amount_cents` | integer | Integer amount in cents. |
| `data[].refunded.currency` | `"USD"` |  |
| `data[].items` | array of object |  |
| `data[].items[].type` | `new_service` \| `renewal` \| `traffic_top_up` \| `balance_top_up` \| `adjustment` |  |
| `data[].items[].description` | string |  |
| `data[].items[].quantity` | integer |  |
| `data[].items[].amount` | object |  |
| `data[].items[].service_id` | string \| null |  |
| `data[].via_api` | boolean |  |
| `data[].created_at` | string | ISO 8601 date-time, UTC. |
| `data[].due_at` | string | ISO 8601 date-time, UTC. |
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

## Get an invoice

`GET /invoices/{id}`

One invoice with its lines.

**Scope:** `read`  
**Operation id:** `getInvoice`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/invoices/ID" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/invoices/ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/invoices/ID", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get an invoice

```json
{
  "id": "abc123",
  "number": 1,
  "status": "unpaid",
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
  "refunded": {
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
      "service_id": "abc123"
    }
  ],
  "via_api": false,
  "created_at": "2026-12-08T12:00:00Z",
  "due_at": "2026-12-08T12:00:00Z",
  "paid_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `number` | integer |  |
| `status` | `unpaid` \| `paid` \| `cancelled` \| `refunded` |  |
| `subtotal` | object |  |
| `subtotal.amount_cents` | integer | Integer amount in cents. |
| `subtotal.currency` | `"USD"` |  |
| `discount` | object |  |
| `discount.amount_cents` | integer | Integer amount in cents. |
| `discount.currency` | `"USD"` |  |
| `total` | object |  |
| `total.amount_cents` | integer | Integer amount in cents. |
| `total.currency` | `"USD"` |  |
| `refunded` | object |  |
| `refunded.amount_cents` | integer | Integer amount in cents. |
| `refunded.currency` | `"USD"` |  |
| `items` | array of object |  |
| `items[].type` | `new_service` \| `renewal` \| `traffic_top_up` \| `balance_top_up` \| `adjustment` |  |
| `items[].description` | string |  |
| `items[].quantity` | integer |  |
| `items[].amount` | object |  |
| `items[].amount.amount_cents` | integer | Integer amount in cents. |
| `items[].amount.currency` | `"USD"` |  |
| `items[].service_id` | string \| null |  |
| `via_api` | boolean |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `due_at` | string | ISO 8601 date-time, UTC. |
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
