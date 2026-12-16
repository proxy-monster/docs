# Usage

Traffic usage per service and per day.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `GET` | `/services/{id}/usage` | [Get service usage](#get-service-usage) |
| `GET` | `/usage` | [Get usage](#get-usage) |

## Get service usage

`GET /services/{id}/usage`

Traffic used by one service, per day.

**Scope:** `read`  
**Operation id:** `getServiceUsage`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | string | yes |  |
| `from` | query | string | no | First day, YYYY-MM-DD (default: 30 days ago). |
| `to` | query | string | no | Last day, YYYY-MM-DD (default: today). |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/usage" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/usage",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/usage", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get service usage

```json
{
  "service_id": "abc123",
  "from": "2026-12-08T12:00:00Z",
  "to": "2026-12-08T12:00:00Z",
  "days": [
    {
      "day": "string",
      "bytes": 1,
      "requests": 1
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `service_id` | string |  |
| `from` | string |  |
| `to` | string |  |
| `days` | array of object |  |
| `days[].day` | string | YYYY-MM-DD (UTC). |
| `days[].bytes` | integer |  |
| `days[].requests` | integer |  |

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

## Get usage

`GET /usage`

Traffic used per service and per day over a date range.

**Scope:** `read`  
**Operation id:** `getUsage`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `from` | query | string | no | First day, YYYY-MM-DD (default: 30 days ago). |
| `to` | query | string | no | Last day, YYYY-MM-DD (default: today). |
| `service_id` | query | string | no |  |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/usage" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/usage",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/usage", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get usage

```json
{
  "from": "2026-12-08T12:00:00Z",
  "to": "2026-12-08T12:00:00Z",
  "data": [
    {
      "service_id": "abc123",
      "product": "residential",
      "day": "string",
      "bytes": 1,
      "requests": 1
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `from` | string |  |
| `to` | string |  |
| `data` | array of object |  |
| `data[].service_id` | string |  |
| `data[].product` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `data[].day` | string |  |
| `data[].bytes` | integer |  |
| `data[].requests` | integer |  |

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
