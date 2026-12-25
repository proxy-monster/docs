# Reseller

Sub-users, traffic allocation, bulk orders, reseller prices and exports. Needs the reseller scope.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `GET` | `/reseller` | [Reseller overview](#reseller-overview) |
| `GET` | `/reseller/prices` | [Reseller price list](#reseller-price-list) |
| `GET` | `/reseller/sub-users` | [List sub-users](#list-sub-users) |
| `POST` | `/reseller/sub-users` | [Create a sub-user](#create-a-sub-user) |
| `GET` | `/reseller/sub-users/{id}` | [Get a sub-user](#get-a-sub-user) |
| `PATCH` | `/reseller/sub-users/{id}` | [Update a sub-user](#update-a-sub-user) |
| `DELETE` | `/reseller/sub-users/{id}` | [Delete a sub-user](#delete-a-sub-user) |
| `POST` | `/reseller/sub-users/{id}/suspend` | [Suspend a sub-user](#suspend-a-sub-user) |
| `POST` | `/reseller/sub-users/{id}/resume` | [Resume a sub-user](#resume-a-sub-user) |
| `POST` | `/reseller/sub-users/{id}/credentials/reset` | [Reset a sub-user password](#reset-a-sub-user-password) |
| `POST` | `/reseller/sub-users/{id}/allocate` | [Allocate traffic](#allocate-traffic) |
| `POST` | `/reseller/sub-users/{id}/reclaim` | [Reclaim traffic](#reclaim-traffic) |
| `POST` | `/reseller/orders` | [Bulk order](#bulk-order) |
| `GET` | `/reseller/exports/usage` | [Export usage](#export-usage) |
| `GET` | `/reseller/exports/billing` | [Export billing](#export-billing) |

## Reseller overview

`GET /reseller`

Your reseller tier, residential pool and sub-user counts.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `getReseller`

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/reseller" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/reseller",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Reseller overview

```json
{
  "tier": {
    "key": "string",
    "discount_pct": 1.5
  },
  "next_tier": {
    "key": "string",
    "discount_pct": 1.5,
    "remaining_to_reach": {
      "amount_cents": 1250,
      "currency": "USD"
    }
  },
  "paid_last_30_days": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "pool": {
    "capacity_mb": 1,
    "allocated_mb": 1,
    "available_mb": 1,
    "service_id": "abc123"
  },
  "sub_users": {
    "active": 1,
    "suspended": 1,
    "pending": 1
  },
  "gateway_host": "string"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `tier` | object |  |
| `tier.key` | string |  |
| `tier.discount_pct` | number |  |
| `next_tier` | object \| null |  |
| `paid_last_30_days` | object |  |
| `paid_last_30_days.amount_cents` | integer | Integer amount in cents. |
| `paid_last_30_days.currency` | `"USD"` |  |
| `pool` | object |  |
| `pool.capacity_mb` | integer |  |
| `pool.allocated_mb` | integer |  |
| `pool.available_mb` | integer |  |
| `pool.service_id` | string \| null |  |
| `sub_users` | object |  |
| `sub_users.active` | integer |  |
| `sub_users.suspended` | integer |  |
| `sub_users.pending` | integer |  |
| `gateway_host` | string \| null | Your own gateway host name when the white-label option is enabled for your account. |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Reseller price list

`GET /reseller/prices`

Your discount tier, the next tier and the spend left to reach it, with unit prices after discount.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `getResellerPrices`

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/reseller/prices" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/reseller/prices",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/prices", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Reseller price list

```json
{
  "tier": {
    "key": "string",
    "discount_pct": 1.5
  },
  "products": [
    {
      "product": "residential",
      "discount_pct": 1.5,
      "tiers": [
        {
          "min_quantity": 1,
          "list_unit_price": {
            "amount_cents": null,
            "currency": null
          },
          "your_unit_price": {
            "amount_cents": null,
            "currency": null
          }
        }
      ],
      "plans": [
        {
          "days": 1,
          "list_price": {
            "amount_cents": null,
            "currency": null
          },
          "your_price": {
            "amount_cents": null,
            "currency": null
          }
        }
      ]
    }
  ],
  "note": "string"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `tier` | object |  |
| `tier.key` | string |  |
| `tier.discount_pct` | number |  |
| `products` | array of object |  |
| `products[].product` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `products[].discount_pct` | number |  |
| `products[].tiers` | array of object |  |
| `products[].tiers[].min_quantity` | integer |  |
| `products[].tiers[].list_unit_price` | object |  |
| `products[].tiers[].your_unit_price` | object |  |
| `products[].plans` | array of object |  |
| `products[].plans[].days` | integer |  |
| `products[].plans[].list_price` | object |  |
| `products[].plans[].your_price` | object |  |
| `note` | string |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## List sub-users

`GET /reseller/sub-users`

Your residential sub-users with their allocated and used traffic.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `listSubUsers`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Page size (default 25, at most the documented maximum). |
| `cursor` | query | string | no | Opaque cursor from `next_cursor` of the previous page. |
| `status` | query | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` | no | Deleted sub-users are only listed when asked for. |
| `external_ref` | query | string | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/reseller/sub-users" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List sub-users

```json
{
  "data": [
    {
      "id": "abc123",
      "label": "string",
      "external_ref": "string",
      "status": "pending",
      "traffic": {
        "allocated_mb": 1,
        "used_mb": 1,
        "remaining_mb": 1
      },
      "low_traffic_mb": 1,
      "last_synced_at": "2026-12-08T12:00:00Z",
      "created_at": "2026-12-08T12:00:00Z"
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
| `data[].label` | string |  |
| `data[].external_ref` | string \| null |  |
| `data[].status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `data[].traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `data[].traffic.allocated_mb` | integer |  |
| `data[].traffic.used_mb` | integer |  |
| `data[].traffic.remaining_mb` | integer |  |
| `data[].low_traffic_mb` | integer \| null |  |
| `data[].last_synced_at` | string \| null |  |
| `data[].created_at` | string | ISO 8601 date-time, UTC. |
| `has_more` | boolean |  |
| `next_cursor` | string \| null | Pass as `cursor` to read the next page; null on the last page. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Create a sub-user

`POST /reseller/sub-users`

Creates a residential sub-user with its own credentials, optionally with traffic taken from your pool.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `createSubUser`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `Idempotency-Key` | header | string | yes | Unique key for this operation (8 to 255 printable ASCII characters, a UUID works). Retrying with the same key returns the first response instead of buying twice. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `label` | string | yes |  |
| `external_ref` | string \| null | no |  |
| `mb` | integer | no | Traffic to allocate from your pool right away (MB). |
| `low_traffic_mb` | integer \| null | no | Send traffic.low when the sub-user has less than this left. |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/reseller/sub-users" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"label": "customer-981", "external_ref": "C-981", "mb": 5000}'
```

```python
import os
import uuid

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
        "Idempotency-Key": str(uuid.uuid4()),
    },
    json={"label": "customer-981", "external_ref": "C-981", "mb": 5000},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Idempotency-Key": crypto.randomUUID(),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"label": "customer-981", "external_ref": "C-981", "mb": 5000}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`201` Create a sub-user

```json
{
  "id": "abc123",
  "label": "string",
  "external_ref": "string",
  "status": "pending",
  "traffic": {
    "allocated_mb": 1,
    "used_mb": 1,
    "remaining_mb": 1
  },
  "low_traffic_mb": 1,
  "last_synced_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z",
  "access": {
    "host": "string",
    "ports": {
      "http": 1,
      "socks5": 1
    },
    "username": "string",
    "password": "string"
  },
  "usage_days": [
    {
      "day": "string",
      "bytes": 1
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `label` | string |  |
| `external_ref` | string \| null |  |
| `status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `traffic.allocated_mb` | integer |  |
| `traffic.used_mb` | integer |  |
| `traffic.remaining_mb` | integer |  |
| `low_traffic_mb` | integer \| null |  |
| `last_synced_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `access` | object | Gateway credentials of this sub-user; host is null while the gateway address is being prepared. |
| `access.host` | string \| null |  |
| `access.ports` | object |  |
| `access.ports.http` | integer \| null |  |
| `access.ports.socks5` | integer \| null |  |
| `access.username` | string \| null |  |
| `access.password` | string \| null |  |
| `usage_days` | array of object | Traffic used per UTC day, last 30 days (days without traffic are left out). |
| `usage_days[].day` | string |  |
| `usage_days[].bytes` | integer |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json`, `idempotency_key_required` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 409 | `reseller_pool_missing`, `pool_exceeded`, `limit_reached`, `conflict`, `idempotency_in_progress` |
| 422 | `idempotency_key_reused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Get a sub-user

`GET /reseller/sub-users/{id}`

One sub-user with its credentials, traffic and status.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `getSubUser`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get a sub-user

```json
{
  "id": "abc123",
  "label": "string",
  "external_ref": "string",
  "status": "pending",
  "traffic": {
    "allocated_mb": 1,
    "used_mb": 1,
    "remaining_mb": 1
  },
  "low_traffic_mb": 1,
  "last_synced_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z",
  "access": {
    "host": "string",
    "ports": {
      "http": 1,
      "socks5": 1
    },
    "username": "string",
    "password": "string"
  },
  "usage_days": [
    {
      "day": "string",
      "bytes": 1
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `label` | string |  |
| `external_ref` | string \| null |  |
| `status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `traffic.allocated_mb` | integer |  |
| `traffic.used_mb` | integer |  |
| `traffic.remaining_mb` | integer |  |
| `low_traffic_mb` | integer \| null |  |
| `last_synced_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `access` | object | Gateway credentials of this sub-user; host is null while the gateway address is being prepared. |
| `access.host` | string \| null |  |
| `access.ports` | object |  |
| `access.ports.http` | integer \| null |  |
| `access.ports.socks5` | integer \| null |  |
| `access.username` | string \| null |  |
| `access.password` | string \| null |  |
| `usage_days` | array of object | Traffic used per UTC day, last 30 days (days without traffic are left out). |
| `usage_days[].day` | string |  |
| `usage_days[].bytes` | integer |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 404 | `not_found` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Update a sub-user

`PATCH /reseller/sub-users/{id}`

Changes the label, external reference or low-traffic threshold.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `updateSubUser`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `label` | string | no |  |
| `external_ref` | string \| null | no |  |
| `low_traffic_mb` | integer \| null | no |  |

### Example request

```bash
curl -X PATCH "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"low_traffic_mb": 500}'
```

```python
import os

import requests

resp = requests.patch(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    json={"low_traffic_mb": 500},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID", {
  method: "PATCH",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"low_traffic_mb": 500}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Update a sub-user

```json
{
  "id": "abc123",
  "label": "string",
  "external_ref": "string",
  "status": "pending",
  "traffic": {
    "allocated_mb": 1,
    "used_mb": 1,
    "remaining_mb": 1
  },
  "low_traffic_mb": 1,
  "last_synced_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `label` | string |  |
| `external_ref` | string \| null |  |
| `status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `traffic.allocated_mb` | integer |  |
| `traffic.used_mb` | integer |  |
| `traffic.remaining_mb` | integer |  |
| `low_traffic_mb` | integer \| null |  |
| `last_synced_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 404 | `not_found` |
| 409 | `conflict` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Delete a sub-user

`DELETE /reseller/sub-users/{id}`

Deletes the sub-user. Its unused traffic returns to your pool.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `deleteSubUser`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl -X DELETE "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.delete(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID", {
  method: "DELETE",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`202` Delete a sub-user

```json
{
  "id": "abc123",
  "label": "string",
  "external_ref": "string",
  "status": "pending",
  "traffic": {
    "allocated_mb": 1,
    "used_mb": 1,
    "remaining_mb": 1
  },
  "low_traffic_mb": 1,
  "last_synced_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `label` | string |  |
| `external_ref` | string \| null |  |
| `status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `traffic.allocated_mb` | integer |  |
| `traffic.used_mb` | integer |  |
| `traffic.remaining_mb` | integer |  |
| `low_traffic_mb` | integer \| null |  |
| `last_synced_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 404 | `not_found` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Suspend a sub-user

`POST /reseller/sub-users/{id}/suspend`

Blocks the sub-user's access until you resume it. Its credentials are changed.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `suspendSubUser`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/suspend" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/suspend",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/suspend", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Suspend a sub-user

```json
{
  "id": "abc123",
  "label": "string",
  "external_ref": "string",
  "status": "pending",
  "traffic": {
    "allocated_mb": 1,
    "used_mb": 1,
    "remaining_mb": 1
  },
  "low_traffic_mb": 1,
  "last_synced_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `label` | string |  |
| `external_ref` | string \| null |  |
| `status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `traffic.allocated_mb` | integer |  |
| `traffic.used_mb` | integer |  |
| `traffic.remaining_mb` | integer |  |
| `low_traffic_mb` | integer \| null |  |
| `last_synced_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 404 | `not_found` |
| 409 | `sub_user_not_active` |
| 429 | `rate_limited` |
| 500 | `internal_error` |
| 503 | `action_unavailable` |

See [Errors](../errors.md) for every code.

## Resume a sub-user

`POST /reseller/sub-users/{id}/resume`

Gives access back to a suspended sub-user.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `resumeSubUser`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/resume" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/resume",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/resume", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Resume a sub-user

```json
{
  "id": "abc123",
  "label": "string",
  "external_ref": "string",
  "status": "pending",
  "traffic": {
    "allocated_mb": 1,
    "used_mb": 1,
    "remaining_mb": 1
  },
  "low_traffic_mb": 1,
  "last_synced_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z",
  "access": {
    "host": "string",
    "ports": {
      "http": 1,
      "socks5": 1
    },
    "username": "string",
    "password": "string"
  },
  "usage_days": [
    {
      "day": "string",
      "bytes": 1
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `label` | string |  |
| `external_ref` | string \| null |  |
| `status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `traffic.allocated_mb` | integer |  |
| `traffic.used_mb` | integer |  |
| `traffic.remaining_mb` | integer |  |
| `low_traffic_mb` | integer \| null |  |
| `last_synced_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `access` | object | Gateway credentials of this sub-user; host is null while the gateway address is being prepared. |
| `access.host` | string \| null |  |
| `access.ports` | object |  |
| `access.ports.http` | integer \| null |  |
| `access.ports.socks5` | integer \| null |  |
| `access.username` | string \| null |  |
| `access.password` | string \| null |  |
| `usage_days` | array of object | Traffic used per UTC day, last 30 days (days without traffic are left out). |
| `usage_days[].day` | string |  |
| `usage_days[].bytes` | integer |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 404 | `not_found` |
| 409 | `sub_user_not_active` |
| 429 | `rate_limited` |
| 500 | `internal_error` |
| 503 | `action_unavailable` |

See [Errors](../errors.md) for every code.

## Reset a sub-user password

`POST /reseller/sub-users/{id}/credentials/reset`

Issues a new password for the sub-user.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `resetSubUserPassword`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/credentials/reset" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/credentials/reset",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/credentials/reset", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Reset a sub-user password

```json
{
  "id": "abc123",
  "label": "string",
  "external_ref": "string",
  "status": "pending",
  "traffic": {
    "allocated_mb": 1,
    "used_mb": 1,
    "remaining_mb": 1
  },
  "low_traffic_mb": 1,
  "last_synced_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z",
  "access": {
    "host": "string",
    "ports": {
      "http": 1,
      "socks5": 1
    },
    "username": "string",
    "password": "string"
  },
  "usage_days": [
    {
      "day": "string",
      "bytes": 1
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `label` | string |  |
| `external_ref` | string \| null |  |
| `status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `traffic.allocated_mb` | integer |  |
| `traffic.used_mb` | integer |  |
| `traffic.remaining_mb` | integer |  |
| `low_traffic_mb` | integer \| null |  |
| `last_synced_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `access` | object | Gateway credentials of this sub-user; host is null while the gateway address is being prepared. |
| `access.host` | string \| null |  |
| `access.ports` | object |  |
| `access.ports.http` | integer \| null |  |
| `access.ports.socks5` | integer \| null |  |
| `access.username` | string \| null |  |
| `access.password` | string \| null |  |
| `usage_days` | array of object | Traffic used per UTC day, last 30 days (days without traffic are left out). |
| `usage_days[].day` | string |  |
| `usage_days[].bytes` | integer |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 404 | `not_found` |
| 409 | `sub_user_not_active` |
| 429 | `rate_limited` |
| 500 | `internal_error` |
| 503 | `action_unavailable` |

See [Errors](../errors.md) for every code.

## Allocate traffic

`POST /reseller/sub-users/{id}/allocate`

Moves traffic (MB) from your pool to the sub-user. The total allocated can never exceed your pool.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `allocateTraffic`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `Idempotency-Key` | header | string | yes | Unique key for this operation (8 to 255 printable ASCII characters, a UUID works). Retrying with the same key returns the first response instead of buying twice. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `mb` | integer | yes | Traffic in MB (1 GB = 1,000 MB). |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/allocate" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"mb": 2000}'
```

```python
import os
import uuid

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/allocate",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
        "Idempotency-Key": str(uuid.uuid4()),
    },
    json={"mb": 2000},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/allocate", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Idempotency-Key": crypto.randomUUID(),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"mb": 2000}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`202` Allocate traffic

```json
{
  "move_id": "abc123",
  "sub_user": {
    "id": "abc123",
    "label": "string",
    "external_ref": "string",
    "status": "pending",
    "traffic": {
      "allocated_mb": 1,
      "used_mb": 1,
      "remaining_mb": 1
    },
    "low_traffic_mb": 1,
    "last_synced_at": "2026-12-08T12:00:00Z",
    "created_at": "2026-12-08T12:00:00Z"
  }
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `move_id` | string |  |
| `sub_user` | object |  |
| `sub_user.id` | string |  |
| `sub_user.label` | string |  |
| `sub_user.external_ref` | string \| null |  |
| `sub_user.status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `sub_user.traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `sub_user.traffic.allocated_mb` | integer |  |
| `sub_user.traffic.used_mb` | integer |  |
| `sub_user.traffic.remaining_mb` | integer |  |
| `sub_user.low_traffic_mb` | integer \| null |  |
| `sub_user.last_synced_at` | string \| null |  |
| `sub_user.created_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json`, `idempotency_key_required` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 404 | `not_found` |
| 409 | `pool_exceeded`, `sub_user_not_active`, `idempotency_in_progress` |
| 422 | `idempotency_key_reused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Reclaim traffic

`POST /reseller/sub-users/{id}/reclaim`

Moves unused traffic (MB) from the sub-user back to your pool.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `reclaimTraffic`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `Idempotency-Key` | header | string | yes | Unique key for this operation (8 to 255 printable ASCII characters, a UUID works). Retrying with the same key returns the first response instead of buying twice. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `mb` | integer | yes | Traffic in MB (1 GB = 1,000 MB). |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/reclaim" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"mb": 500}'
```

```python
import os
import uuid

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/reclaim",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
        "Idempotency-Key": str(uuid.uuid4()),
    },
    json={"mb": 500},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/sub-users/SUB_USER_ID/reclaim", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Idempotency-Key": crypto.randomUUID(),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"mb": 500}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`202` Reclaim traffic

```json
{
  "move_id": "abc123",
  "sub_user": {
    "id": "abc123",
    "label": "string",
    "external_ref": "string",
    "status": "pending",
    "traffic": {
      "allocated_mb": 1,
      "used_mb": 1,
      "remaining_mb": 1
    },
    "low_traffic_mb": 1,
    "last_synced_at": "2026-12-08T12:00:00Z",
    "created_at": "2026-12-08T12:00:00Z"
  }
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `move_id` | string |  |
| `sub_user` | object |  |
| `sub_user.id` | string |  |
| `sub_user.label` | string |  |
| `sub_user.external_ref` | string \| null |  |
| `sub_user.status` | `pending` \| `active` \| `suspended` \| `deleting` \| `deleted` |  |
| `sub_user.traffic` | object | 1 GB = 1,000 MB; 1 MB = 1,048,576 bytes. |
| `sub_user.traffic.allocated_mb` | integer |  |
| `sub_user.traffic.used_mb` | integer |  |
| `sub_user.traffic.remaining_mb` | integer |  |
| `sub_user.low_traffic_mb` | integer \| null |  |
| `sub_user.last_synced_at` | string \| null |  |
| `sub_user.created_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json`, `idempotency_key_required` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 404 | `not_found` |
| 409 | `reclaim_exceeds_unused`, `sub_user_not_active`, `idempotency_in_progress` |
| 422 | `idempotency_key_reused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Bulk order

`POST /reseller/orders`

Buys several static products at once, each with its own label and external reference, paid from your balance in one go.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `createBulkOrder`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `Idempotency-Key` | header | string | yes | Unique key for this operation (8 to 255 printable ASCII characters, a UUID works). Retrying with the same key returns the first response instead of buying twice. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `items` | array of object | yes | One order per line; paid together from the balance (all or nothing on the payment). |
| `items[].label` | string \| null | no | Your name for the service (shown in lists and the dashboard). |
| `items[].external_ref` | string \| null | no | Your own reference (e.g. your customer's order id); returned on the order and in webhooks. |
| `items[].auto_renew` | boolean | no | Renew automatically before expiry: from the balance, then from the card saved for automatic payments, if there is one (default false for API orders). |
| `items[].promo_code` | string \| null | no |  |
| `items[].whitelist_ips` | array of string | no | IPs (or CIDR ranges) allowed to use the proxies without a password, set at delivery. Products without IP authorisation ignore it. |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/reseller/orders" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"items": [{"product": "isp", "quantity": 10, "months": 1, "country": "US", "external_ref": "C-981-1"}, {"product": "datacenter", "quantity": 5, "months": 1, "country": "DE", "label": "scraper-eu"}]}'
```

```python
import os
import uuid

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/reseller/orders",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
        "Idempotency-Key": str(uuid.uuid4()),
    },
    json={"items": [{"product": "isp", "quantity": 10, "months": 1, "country": "US", "external_ref": "C-981-1"}, {"product": "datacenter", "quantity": 5, "months": 1, "country": "DE", "label": "scraper-eu"}]},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/orders", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Idempotency-Key": crypto.randomUUID(),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"items": [{"product": "isp", "quantity": 10, "months": 1, "country": "US", "external_ref": "C-981-1"}, {"product": "datacenter", "quantity": 5, "months": 1, "country": "DE", "label": "scraper-eu"}]}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`201` Bulk order

```json
{
  "batch_id": "abc123",
  "total": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "orders": [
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
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `batch_id` | string |  |
| `total` | object |  |
| `total.amount_cents` | integer | Integer amount in cents. |
| `total.currency` | `"USD"` |  |
| `orders` | array of object |  |
| `orders[].id` | string |  |
| `orders[].number` | integer | Invoice number. |
| `orders[].status` | `awaiting_payment` \| `paid` \| `cancelled` \| `refunded` |  |
| `orders[].fulfilment` | `not_started` \| `processing` \| `delivered` \| `partially_delivered` \| `failed` |  |
| `orders[].error` | object \| null | First delivery failure of the order, when fulfilment is `failed` or `partially_delivered`. |
| `orders[].subtotal` | object |  |
| `orders[].subtotal.amount_cents` | integer | Integer amount in cents. |
| `orders[].subtotal.currency` | `"USD"` |  |
| `orders[].discount` | object |  |
| `orders[].discount.amount_cents` | integer | Integer amount in cents. |
| `orders[].discount.currency` | `"USD"` |  |
| `orders[].total` | object |  |
| `orders[].total.amount_cents` | integer | Integer amount in cents. |
| `orders[].total.currency` | `"USD"` |  |
| `orders[].items` | array of object |  |
| `orders[].items[].type` | `new_service` \| `renewal` \| `traffic_top_up` \| `balance_top_up` \| `adjustment` |  |
| `orders[].items[].description` | string |  |
| `orders[].items[].quantity` | integer |  |
| `orders[].items[].amount` | object |  |
| `orders[].items[].service_id` | string \| null |  |
| `orders[].items[].label` | string \| null |  |
| `orders[].items[].external_ref` | string \| null |  |
| `orders[].created_at` | string | ISO 8601 date-time, UTC. |
| `orders[].paid_at` | string \| null |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json`, `idempotency_key_required` |
| 401 | `unauthorized` |
| 402 | `insufficient_balance` |
| 403 | `insufficient_scope`, `spend_limit_exceeded`, `reseller_required` |
| 409 | `out_of_stock`, `idempotency_in_progress` |
| 422 | `quote_refused`, `order_refused`, `idempotency_key_reused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Export usage

`GET /reseller/exports/usage`

Sub-user traffic usage over a date range, as JSON or CSV.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `exportResellerUsage`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `format` | query | `json` \| `csv` | no | Default `json`. |
| `from` | query | string | no |  |
| `to` | query | string | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/reseller/exports/usage" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/reseller/exports/usage",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/exports/usage", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Export usage

```json
{
  "from": "2026-12-08T12:00:00Z",
  "to": "2026-12-08T12:00:00Z",
  "services": [
    {
      "service_id": "abc123",
      "product": "residential",
      "label": "string",
      "external_ref": "string",
      "day": "string",
      "bytes": 1,
      "requests": 1
    }
  ],
  "sub_users": [
    {
      "sub_user_id": "abc123",
      "label": "string",
      "external_ref": "string",
      "status": "string",
      "allocated_mb": 1,
      "used_mb": 1,
      "remaining_mb": 1
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `from` | string |  |
| `to` | string |  |
| `services` | array of object |  |
| `services[].service_id` | string |  |
| `services[].product` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `services[].label` | string \| null |  |
| `services[].external_ref` | string \| null |  |
| `services[].day` | string |  |
| `services[].bytes` | integer |  |
| `services[].requests` | integer |  |
| `sub_users` | array of object |  |
| `sub_users[].sub_user_id` | string |  |
| `sub_users[].label` | string |  |
| `sub_users[].external_ref` | string \| null |  |
| `sub_users[].status` | string |  |
| `sub_users[].allocated_mb` | integer |  |
| `sub_users[].used_mb` | integer |  |
| `sub_users[].remaining_mb` | integer |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Export billing

`GET /reseller/exports/billing`

Invoices and balance movements over a date range, as JSON or CSV.

**Scope:** `reseller` (reseller programme must be enabled on the account)  
**Operation id:** `exportResellerBilling`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `format` | query | `json` \| `csv` | no | Default `json`. |
| `from` | query | string | no |  |
| `to` | query | string | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/reseller/exports/billing" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/reseller/exports/billing",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/reseller/exports/billing", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Export billing

```json
{
  "from": "2026-12-08T12:00:00Z",
  "to": "2026-12-08T12:00:00Z",
  "invoices": [
    {
      "id": "abc123",
      "number": 1,
      "status": "string",
      "created_at": "2026-12-08T12:00:00Z",
      "paid_at": "2026-12-08T12:00:00Z",
      "total": {
        "amount_cents": 1250,
        "currency": "USD"
      },
      "items": 1,
      "external_refs": [
        "string"
      ]
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `from` | string |  |
| `to` | string |  |
| `invoices` | array of object |  |
| `invoices[].id` | string |  |
| `invoices[].number` | integer |  |
| `invoices[].status` | string |  |
| `invoices[].created_at` | string | ISO 8601 date-time, UTC. |
| `invoices[].paid_at` | string \| null |  |
| `invoices[].total` | object |  |
| `invoices[].total.amount_cents` | integer | Integer amount in cents. |
| `invoices[].total.currency` | `"USD"` |  |
| `invoices[].items` | integer |  |
| `invoices[].external_refs` | array of string |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `reseller_required` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.
