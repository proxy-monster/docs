# Services

Your proxies: access details, proxy lists, usage, renewals, IP allow-lists and credentials.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `GET` | `/services` | [List services](#list-services) |
| `GET` | `/services/{id}` | [Get a service](#get-a-service) |
| `PATCH` | `/services/{id}` | [Update a service](#update-a-service) |
| `GET` | `/services/{id}/proxy-list` | [Export a proxy list](#export-a-proxy-list) |
| `POST` | `/services/{id}/renew` | [Renew a service](#renew-a-service) |
| `POST` | `/services/{id}/top-up` | [Add traffic](#add-traffic) |
| `POST` | `/services/{id}/ip-allowlist` | [Allow an IP](#allow-an-ip) |
| `DELETE` | `/services/{id}/ip-allowlist/{ip}` | [Remove an allowed IP](#remove-an-allowed-ip) |
| `POST` | `/services/{id}/credentials/reset` | [Reset credentials](#reset-credentials) |
| `POST` | `/services/{id}/swap` | [Replace the IP addresses](#replace-the-ip-addresses) |

## List services

`GET /services`

Your proxy services, newest first.

**Scope:** `read`  
**Operation id:** `listServices`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Page size (default 25, at most the documented maximum). |
| `cursor` | query | string | no | Opaque cursor from `next_cursor` of the previous page. |
| `product` | query | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | no | Product id. |
| `status` | query | `pending` \| `provisioning` \| `preparing` \| `active` \| `suspended` \| `expired` \| `cancelled` \| `failed` | no |  |
| `external_ref` | query | string | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/services" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/services",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List services

```json
{
  "data": [
    {
      "id": "abc123",
      "product": "residential",
      "status": "pending",
      "label": "string",
      "external_ref": "string",
      "quantity": 1,
      "unit": "string",
      "country": "string",
      "auto_renew": false,
      "starts_at": "2026-12-08T12:00:00Z",
      "expires_at": "2026-12-08T12:00:00Z",
      "created_at": "2026-12-08T12:00:00Z",
      "traffic": {
        "purchased_bytes": 1,
        "used_bytes": 1,
        "remaining_bytes": 1
      },
      "capabilities": {
        "ip_allowlist": false,
        "credentials_reset": false,
        "renew": false,
        "auto_renew": false,
        "top_up": false
      },
      "error": {
        "code": "string",
        "message": "string"
      }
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
| `data[].product` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `data[].status` | `pending` \| `provisioning` \| `preparing` \| `active` \| `suspended` \| `expired` \| `cancelled` \| `failed` | `preparing`: paid and delivered, but its gateway address is not published yet. |
| `data[].label` | string \| null |  |
| `data[].external_ref` | string \| null |  |
| `data[].quantity` | integer |  |
| `data[].unit` | string |  |
| `data[].country` | string \| null |  |
| `data[].auto_renew` | boolean |  |
| `data[].starts_at` | string \| null |  |
| `data[].expires_at` | string \| null |  |
| `data[].created_at` | string | ISO 8601 date-time, UTC. |
| `data[].traffic` | object \| null | Residential traffic (bytes; 1 GB = 1,000 MB of 1,048,576 bytes). |
| `data[].capabilities` | object |  |
| `data[].capabilities.ip_allowlist` | boolean |  |
| `data[].capabilities.credentials_reset` | boolean |  |
| `data[].capabilities.renew` | boolean |  |
| `data[].capabilities.auto_renew` | boolean |  |
| `data[].capabilities.top_up` | boolean |  |
| `data[].error` | object \| null |  |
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

## Get a service

`GET /services/{id}`

One service with its access details (gateway, ports, credentials). A service still being set up is reported as preparing.

**Scope:** `read`  
**Operation id:** `getService`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get a service

```json
{
  "id": "abc123",
  "product": "residential",
  "status": "pending",
  "label": "string",
  "external_ref": "string",
  "quantity": 1,
  "unit": "string",
  "country": "string",
  "auto_renew": false,
  "starts_at": "2026-12-08T12:00:00Z",
  "expires_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z",
  "traffic": {
    "purchased_bytes": 1,
    "used_bytes": 1,
    "remaining_bytes": 1
  },
  "capabilities": {
    "ip_allowlist": false,
    "credentials_reset": false,
    "renew": false,
    "auto_renew": false,
    "top_up": false
  },
  "error": {
    "code": "string",
    "message": "string"
  },
  "access": {
    "host": "string",
    "ports": {
      "http": 1,
      "socks5": 1
    },
    "username": "string",
    "password": "string",
    "ip_allowlist": [
      "string"
    ]
  }
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `product` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `status` | `pending` \| `provisioning` \| `preparing` \| `active` \| `suspended` \| `expired` \| `cancelled` \| `failed` | `preparing`: paid and delivered, but its gateway address is not published yet. |
| `label` | string \| null |  |
| `external_ref` | string \| null |  |
| `quantity` | integer |  |
| `unit` | string |  |
| `country` | string \| null |  |
| `auto_renew` | boolean |  |
| `starts_at` | string \| null |  |
| `expires_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `traffic` | object \| null | Residential traffic (bytes; 1 GB = 1,000 MB of 1,048,576 bytes). |
| `capabilities` | object |  |
| `capabilities.ip_allowlist` | boolean |  |
| `capabilities.credentials_reset` | boolean |  |
| `capabilities.renew` | boolean |  |
| `capabilities.auto_renew` | boolean |  |
| `capabilities.top_up` | boolean |  |
| `error` | object \| null |  |
| `access` | object \| null |  |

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

## Update a service

`PATCH /services/{id}`

Changes the label or the automatic renewal of a service.

**Scope:** `manage`  
**Operation id:** `updateService`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `label` | string \| null | no |  |
| `auto_renew` | boolean | no |  |

### Example request

```bash
curl -X PATCH "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"auto_renew": true}'
```

```python
import os

import requests

resp = requests.patch(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    json={"auto_renew": true},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID", {
  method: "PATCH",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"auto_renew": true}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Update a service

```json
{
  "id": "abc123",
  "product": "residential",
  "status": "pending",
  "label": "string",
  "external_ref": "string",
  "quantity": 1,
  "unit": "string",
  "country": "string",
  "auto_renew": false,
  "starts_at": "2026-12-08T12:00:00Z",
  "expires_at": "2026-12-08T12:00:00Z",
  "created_at": "2026-12-08T12:00:00Z",
  "traffic": {
    "purchased_bytes": 1,
    "used_bytes": 1,
    "remaining_bytes": 1
  },
  "capabilities": {
    "ip_allowlist": false,
    "credentials_reset": false,
    "renew": false,
    "auto_renew": false,
    "top_up": false
  },
  "error": {
    "code": "string",
    "message": "string"
  }
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `product` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `status` | `pending` \| `provisioning` \| `preparing` \| `active` \| `suspended` \| `expired` \| `cancelled` \| `failed` | `preparing`: paid and delivered, but its gateway address is not published yet. |
| `label` | string \| null |  |
| `external_ref` | string \| null |  |
| `quantity` | integer |  |
| `unit` | string |  |
| `country` | string \| null |  |
| `auto_renew` | boolean |  |
| `starts_at` | string \| null |  |
| `expires_at` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `traffic` | object \| null | Residential traffic (bytes; 1 GB = 1,000 MB of 1,048,576 bytes). |
| `capabilities` | object |  |
| `capabilities.ip_allowlist` | boolean |  |
| `capabilities.credentials_reset` | boolean |  |
| `capabilities.renew` | boolean |  |
| `capabilities.auto_renew` | boolean |  |
| `capabilities.top_up` | boolean |  |
| `error` | object \| null |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 409 | `action_not_supported` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Export a proxy list

`GET /services/{id}/proxy-list`

Builds a ready-to-use proxy list in the format, protocol and targeting you choose, as JSON, text or CSV.

**Scope:** `read`  
**Operation id:** `getProxyList`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `format` | query | `host_port_user_pass` \| `user_pass_at_host_port` \| `url` \| `host_port` | no | Default `host_port_user_pass`. |
| `protocol` | query | `http` \| `https` \| `socks5` | no | https = TLS to the proxy itself (residential). Default `http`. |
| `output` | query | `json` \| `txt` \| `csv` | no | json, or a file: txt (one line per proxy) or csv. Default `json`. |
| `quantity` | query | integer | no | Gateway products: number of lines (default 1; sticky sessions get one id per line). |
| `country` | query | string | no | Exit country for gateway products, ISO 3166-1 alpha-2, e.g. DE. An unknown code is refused. A country without an available IP still gives a line, and the gateway then answers 502. |
| `state` | query | string | no |  |
| `city` | query | string | no |  |
| `session` | query | `rotating` \| `sticky` | no |  |
| `session_minutes` | query | integer | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/proxy-list?format=host_port_user_pass&country=US&session=sticky&quantity=10" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/proxy-list?format=host_port_user_pass&country=US&session=sticky&quantity=10",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/proxy-list?format=host_port_user_pass&country=US&session=sticky&quantity=10", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Export a proxy list

```json
{
  "service_id": "abc123",
  "product": "residential",
  "format": "string",
  "protocol": "http",
  "count": 1,
  "lines": [
    "string"
  ],
  "warnings": [
    "string"
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `service_id` | string |  |
| `product` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `format` | string |  |
| `protocol` | `http` \| `https` \| `socks5` |  |
| `count` | integer |  |
| `lines` | array of string |  |
| `warnings` | array of string | Settings that were ignored, usually empty. `targeting_ignored_with_ip_auth`: `format=host_port` carries no credentials, so targeting and sticky sessions do not apply. `targeting_ignored_static_ips`: isp and datacenter services list their own IPs, so targeting and sessions do not apply. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 409 | `service_preparing`, `service_not_active` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Renew a service

`POST /services/{id}/renew`

Extends a service and pays the renewal from your balance.

**Scope:** `orders` (spends from your balance)  
**Operation id:** `renewService`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `Idempotency-Key` | header | string | yes | Unique key for this operation (8 to 255 printable ASCII characters, a UUID works). Retrying with the same key returns the first response instead of buying twice. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `months` | integer | no |  |
| `days` | integer | no |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/renew" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"months": 1}'
```

```python
import os
import uuid

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/renew",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
        "Idempotency-Key": str(uuid.uuid4()),
    },
    json={"months": 1},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/renew", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Idempotency-Key": crypto.randomUUID(),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"months": 1}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`201` Renew a service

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
| 404 | `not_found` |
| 409 | `action_not_supported`, `idempotency_in_progress` |
| 422 | `quote_refused`, `idempotency_key_reused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Add traffic

`POST /services/{id}/top-up`

Adds traffic (GB) to a residential plan and pays it from your balance.

**Scope:** `orders` (spends from your balance)  
**Operation id:** `topUpService`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `Idempotency-Key` | header | string | yes | Unique key for this operation (8 to 255 printable ASCII characters, a UUID works). Retrying with the same key returns the first response instead of buying twice. |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `gb` | integer | yes |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/top-up" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"gb": 50}'
```

```python
import os
import uuid

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/top-up",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
        "Idempotency-Key": str(uuid.uuid4()),
    },
    json={"gb": 50},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/top-up", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Idempotency-Key": crypto.randomUUID(),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"gb": 50}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`201` Add traffic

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
| 404 | `not_found` |
| 409 | `action_not_supported`, `idempotency_in_progress` |
| 422 | `quote_refused`, `idempotency_key_reused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Allow an IP

`POST /services/{id}/ip-allowlist`

Adds an IP to the service's allow-list so it can connect without a password.

**Scope:** `manage`  
**Operation id:** `addAllowedIp`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `ip` | string | yes | Public IPv4 or IPv6 address. The address shown in the example is a documentation placeholder and is refused: send your own. |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/ip-allowlist" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ip": "203.0.113.10"}'
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/ip-allowlist",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    json={"ip": "203.0.113.10"},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/ip-allowlist", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"ip": "203.0.113.10"}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`202` Allow an IP

```json
{
  "service_id": "abc123",
  "ip": "string",
  "status": "applied"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `service_id` | string |  |
| `ip` | string |  |
| `status` | `applied` \| `queued` |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 409 | `action_not_supported`, `service_not_active` |
| 429 | `rate_limited` |
| 500 | `internal_error` |
| 503 | `action_unavailable` |

See [Errors](../errors.md) for every code.

## Remove an allowed IP

`DELETE /services/{id}/ip-allowlist/{ip}`

Removes an IP from the service's allow-list.

**Scope:** `manage`  
**Operation id:** `removeAllowedIp`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `ip` | path | string | yes |  |

### Example request

```bash
curl -X DELETE "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/ip-allowlist/203.0.113.7" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.delete(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/ip-allowlist/203.0.113.7",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/ip-allowlist/203.0.113.7", {
  method: "DELETE",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`202` Remove an allowed IP

```json
{
  "service_id": "abc123",
  "ip": "string",
  "status": "applied"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `service_id` | string |  |
| `ip` | string |  |
| `status` | `applied` \| `queued` |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 409 | `action_not_supported` |
| 429 | `rate_limited` |
| 500 | `internal_error` |
| 503 | `action_unavailable` |

See [Errors](../errors.md) for every code.

## Reset credentials

`POST /services/{id}/credentials/reset`

Issues a new proxy password for the service. The old one stops working.

**Scope:** `manage`  
**Operation id:** `resetCredentials`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/credentials/reset" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/credentials/reset",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/credentials/reset", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`202` Reset credentials

```json
{
  "service_id": "abc123",
  "status": "applied",
  "requested_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `service_id` | string |  |
| `status` | `applied` \| `queued` |  |
| `requested_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 409 | `action_not_supported`, `service_not_active` |
| 429 | `rate_limited` |
| 500 | `internal_error` |
| 503 | `action_unavailable` |

See [Errors](../errors.md) for every code.

## Replace the IP addresses

`POST /services/{id}/swap`

Replaces every address of a static ISP service with new ones (new IPs, possibly new credentials). Swaps per service are limited; `swaps_remaining` says how many are left.

**Scope:** `manage`  
**Operation id:** `swapIps`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/swap" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/swap",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/swap", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Replace the IP addresses

```json
{
  "service_id": "abc123",
  "swapped": 1,
  "swaps_remaining": 1,
  "swapped_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `service_id` | string |  |
| `swapped` | integer | Addresses replaced. Every address of the service changes at once. |
| `swaps_remaining` | integer \| null | Swaps left for this service; null when not reported. |
| `swapped_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 409 | `action_not_supported`, `limit_reached`, `service_not_active` |
| 429 | `rate_limited` |
| 500 | `internal_error` |
| 503 | `action_unavailable` |

See [Errors](../errors.md) for every code.
