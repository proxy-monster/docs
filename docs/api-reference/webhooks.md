# Webhooks

Endpoints we call when something happens on your account, signed with HMAC-SHA256.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `GET` | `/webhooks/events` | [List event types](#list-event-types) |
| `GET` | `/webhooks` | [List webhook endpoints](#list-webhook-endpoints) |
| `POST` | `/webhooks` | [Create a webhook endpoint](#create-a-webhook-endpoint) |
| `GET` | `/webhooks/{id}` | [Get a webhook endpoint](#get-a-webhook-endpoint) |
| `PATCH` | `/webhooks/{id}` | [Update a webhook endpoint](#update-a-webhook-endpoint) |
| `DELETE` | `/webhooks/{id}` | [Delete a webhook endpoint](#delete-a-webhook-endpoint) |
| `POST` | `/webhooks/{id}/rotate-secret` | [Rotate the signing secret](#rotate-the-signing-secret) |
| `POST` | `/webhooks/{id}/test` | [Send a test event](#send-a-test-event) |
| `GET` | `/webhooks/{id}/deliveries` | [List deliveries](#list-deliveries) |
| `POST` | `/webhooks/{id}/deliveries/{delivery_id}/retry` | [Retry a delivery](#retry-a-delivery) |

## List event types

`GET /webhooks/events`

Every event type you can subscribe to, with a sample payload.

**Scope:** `read`  
**Operation id:** `listWebhookEvents`

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/webhooks/events" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/webhooks/events",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks/events", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List event types

```json
{
  "data": [
    {
      "type": "order.delivered",
      "example": {}
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `data` | array of object |  |
| `data[].type` | `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` |  |
| `data[].example` | object |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## List webhook endpoints

`GET /webhooks`

Your webhook endpoints.

**Scope:** `read`  
**Operation id:** `listWebhooks`

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/webhooks" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/webhooks",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List webhook endpoints

```json
{
  "data": [
    {
      "id": "abc123",
      "url": "https://dashboard.proxy.monster/...",
      "events": [
        "order.delivered"
      ],
      "description": "string",
      "active": false,
      "disabled_at": "2026-12-08T12:00:00Z",
      "consecutive_failures": 1,
      "last_success_at": "2026-12-08T12:00:00Z",
      "last_failure_at": "2026-12-08T12:00:00Z",
      "secret_rotated_until": "string",
      "created_at": "2026-12-08T12:00:00Z"
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `data` | array of object |  |
| `data[].id` | string |  |
| `data[].url` | string |  |
| `data[].events` | array of `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` |  |
| `data[].description` | string \| null |  |
| `data[].active` | boolean |  |
| `data[].disabled_at` | string \| null | Set when we switched the endpoint off after too many failed attempts; PATCH active=true to resume. |
| `data[].consecutive_failures` | integer |  |
| `data[].last_success_at` | string \| null |  |
| `data[].last_failure_at` | string \| null |  |
| `data[].secret_rotated_until` | string \| null | Until then, deliveries carry a second v1 signature made with the previous secret. |
| `data[].created_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Create a webhook endpoint

`POST /webhooks`

Registers an https URL for the events you choose. The signing secret is returned once.

**Scope:** `manage`  
**Operation id:** `createWebhook`

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | yes |  |
| `events` | array of `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` | yes |  |
| `description` | string \| null | no |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/webhooks" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/hooks/proxies", "events": ["order.delivered", "traffic.low"], "description": "Production"}'
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/webhooks",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    json={"url": "https://example.com/hooks/proxies", "events": ["order.delivered", "traffic.low"], "description": "Production"},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"url": "https://example.com/hooks/proxies", "events": ["order.delivered", "traffic.low"], "description": "Production"}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`201` Create a webhook endpoint

```json
{
  "id": "abc123",
  "url": "https://dashboard.proxy.monster/...",
  "events": [
    "order.delivered"
  ],
  "description": "string",
  "active": false,
  "disabled_at": "2026-12-08T12:00:00Z",
  "consecutive_failures": 1,
  "last_success_at": "2026-12-08T12:00:00Z",
  "last_failure_at": "2026-12-08T12:00:00Z",
  "secret_rotated_until": "string",
  "created_at": "2026-12-08T12:00:00Z",
  "secret": "string"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `events` | array of `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` |  |
| `description` | string \| null |  |
| `active` | boolean |  |
| `disabled_at` | string \| null | Set when we switched the endpoint off after too many failed attempts; PATCH active=true to resume. |
| `consecutive_failures` | integer |  |
| `last_success_at` | string \| null |  |
| `last_failure_at` | string \| null |  |
| `secret_rotated_until` | string \| null | Until then, deliveries carry a second v1 signature made with the previous secret. |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `secret` | string | Signing secret. Shown once: store it now. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope`, `email_not_verified` |
| 409 | `limit_reached` |
| 422 | `webhook_url_refused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Get a webhook endpoint

`GET /webhooks/{id}`

One webhook endpoint.

**Scope:** `read`  
**Operation id:** `getWebhook`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get a webhook endpoint

```json
{
  "id": "abc123",
  "url": "https://dashboard.proxy.monster/...",
  "events": [
    "order.delivered"
  ],
  "description": "string",
  "active": false,
  "disabled_at": "2026-12-08T12:00:00Z",
  "consecutive_failures": 1,
  "last_success_at": "2026-12-08T12:00:00Z",
  "last_failure_at": "2026-12-08T12:00:00Z",
  "secret_rotated_until": "string",
  "created_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `events` | array of `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` |  |
| `description` | string \| null |  |
| `active` | boolean |  |
| `disabled_at` | string \| null | Set when we switched the endpoint off after too many failed attempts; PATCH active=true to resume. |
| `consecutive_failures` | integer |  |
| `last_success_at` | string \| null |  |
| `last_failure_at` | string \| null |  |
| `secret_rotated_until` | string \| null | Until then, deliveries carry a second v1 signature made with the previous secret. |
| `created_at` | string | ISO 8601 date-time, UTC. |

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

## Update a webhook endpoint

`PATCH /webhooks/{id}`

Changes the URL, the events, the description or switches the endpoint on or off.

**Scope:** `manage`  
**Operation id:** `updateWebhook`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | no |  |
| `events` | array of `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` | no |  |
| `description` | string \| null | no |  |
| `active` | boolean | no |  |

### Example request

```bash
curl -X PATCH "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"events": ["order.delivered", "order.failed"], "active": true}'
```

```python
import os

import requests

resp = requests.patch(
    "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    json={"events": ["order.delivered", "order.failed"], "active": true},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID", {
  method: "PATCH",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"events": ["order.delivered", "order.failed"], "active": true}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Update a webhook endpoint

```json
{
  "id": "abc123",
  "url": "https://dashboard.proxy.monster/...",
  "events": [
    "order.delivered"
  ],
  "description": "string",
  "active": false,
  "disabled_at": "2026-12-08T12:00:00Z",
  "consecutive_failures": 1,
  "last_success_at": "2026-12-08T12:00:00Z",
  "last_failure_at": "2026-12-08T12:00:00Z",
  "secret_rotated_until": "string",
  "created_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `events` | array of `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` |  |
| `description` | string \| null |  |
| `active` | boolean |  |
| `disabled_at` | string \| null | Set when we switched the endpoint off after too many failed attempts; PATCH active=true to resume. |
| `consecutive_failures` | integer |  |
| `last_success_at` | string \| null |  |
| `last_failure_at` | string \| null |  |
| `secret_rotated_until` | string \| null | Until then, deliveries carry a second v1 signature made with the previous secret. |
| `created_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 422 | `webhook_url_refused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Delete a webhook endpoint

`DELETE /webhooks/{id}`

Deletes the endpoint and stops its deliveries.

**Scope:** `manage`  
**Operation id:** `deleteWebhook`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl -X DELETE "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.delete(
    "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID", {
  method: "DELETE",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Delete a webhook endpoint

```json
{
  "id": "abc123",
  "deleted": true
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `deleted` | `true` |  |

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

## Rotate the signing secret

`POST /webhooks/{id}/rotate-secret`

Issues a new signing secret, returned once. The previous secret keeps signing in parallel for a grace period.

**Scope:** `manage`  
**Operation id:** `rotateWebhookSecret`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/rotate-secret" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/rotate-secret",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/rotate-secret", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Rotate the signing secret

```json
{
  "id": "abc123",
  "url": "https://dashboard.proxy.monster/...",
  "events": [
    "order.delivered"
  ],
  "description": "string",
  "active": false,
  "disabled_at": "2026-12-08T12:00:00Z",
  "consecutive_failures": 1,
  "last_success_at": "2026-12-08T12:00:00Z",
  "last_failure_at": "2026-12-08T12:00:00Z",
  "secret_rotated_until": "string",
  "created_at": "2026-12-08T12:00:00Z",
  "secret": "string"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `events` | array of `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` |  |
| `description` | string \| null |  |
| `active` | boolean |  |
| `disabled_at` | string \| null | Set when we switched the endpoint off after too many failed attempts; PATCH active=true to resume. |
| `consecutive_failures` | integer |  |
| `last_success_at` | string \| null |  |
| `last_failure_at` | string \| null |  |
| `secret_rotated_until` | string \| null | Until then, deliveries carry a second v1 signature made with the previous secret. |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `secret` | string | Signing secret. Shown once: store it now. |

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

## Send a test event

`POST /webhooks/{id}/test`

Sends a sample event, marked test, to the endpoint and returns the outcome.

**Scope:** `manage`  
**Operation id:** `testWebhook`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |

### Request body

| Field | Type | Required | Description |
|---|---|---|---|
| `event` | `order.delivered` \| `order.failed` \| `service.expiring` \| `service.expired` \| `traffic.low` \| `balance.low` | no |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/test" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"event": "order.delivered"}'
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/test",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    json={"event": "order.delivered"},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/test", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"event": "order.delivered"}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Send a test event

```json
{
  "delivery_id": "abc123",
  "outcome": "delivered",
  "status_code": 1,
  "error": "string"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `delivery_id` | string |  |
| `outcome` | `delivered` \| `retry` \| `gave_up` \| `skipped` |  |
| `status_code` | integer \| null |  |
| `error` | string \| null |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## List deliveries

`GET /webhooks/{id}/deliveries`

Recent delivery attempts of an endpoint with their status codes.

**Scope:** `read`  
**Operation id:** `listWebhookDeliveries`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `limit` | query | integer | no | Page size (default 25, at most the documented maximum). |
| `cursor` | query | string | no | Opaque cursor from `next_cursor` of the previous page. |
| `status` | query | `pending` \| `delivered` \| `gave_up` | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/deliveries" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/deliveries",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/deliveries", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List deliveries

```json
{
  "data": [
    {
      "id": "abc123",
      "endpoint_id": "abc123",
      "event": "string",
      "event_id": "abc123",
      "status": "pending",
      "attempts": 1,
      "last_status_code": 1,
      "last_error": "string",
      "duration_ms": 1,
      "next_attempt_at": "2026-12-08T12:00:00Z",
      "delivered_at": "2026-12-08T12:00:00Z",
      "test": false,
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
| `data[].endpoint_id` | string |  |
| `data[].event` | string |  |
| `data[].event_id` | string |  |
| `data[].status` | `pending` \| `delivered` \| `failed` \| `gave_up` |  |
| `data[].attempts` | integer |  |
| `data[].last_status_code` | integer \| null |  |
| `data[].last_error` | string \| null |  |
| `data[].duration_ms` | integer \| null |  |
| `data[].next_attempt_at` | string \| null |  |
| `data[].delivered_at` | string \| null |  |
| `data[].test` | boolean |  |
| `data[].created_at` | string | ISO 8601 date-time, UTC. |
| `has_more` | boolean |  |
| `next_cursor` | string \| null | Pass as `cursor` to read the next page; null on the last page. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Retry a delivery

`POST /webhooks/{id}/deliveries/{delivery_id}/retry`

Sends a delivery again now.

**Scope:** `manage`  
**Operation id:** `retryWebhookDelivery`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `delivery_id` | path | string | yes |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/deliveries/DELIVERY_ID/retry" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/deliveries/DELIVERY_ID/retry",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/webhooks/WEBHOOK_ID/deliveries/DELIVERY_ID/retry", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`202` Retry a delivery

```json
{
  "delivery_id": "abc123",
  "status": "pending"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `delivery_id` | string |  |
| `status` | `"pending"` |  |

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
