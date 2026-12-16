# System

Health check and this API description.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `GET` | `/health` | [Health and server time](#health-and-server-time) |
| `GET` | `/openapi.json` | [OpenAPI document](#openapi-document) |

## Health and server time

`GET /health`

Returns the API status, version and the server time. No token needed.

**Authentication:** none.

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/health" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/health",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/health", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Health and server time

```json
{
  "status": "ok",
  "time": "2026-12-08T12:00:00Z",
  "version": "string"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `status` | `"ok"` |  |
| `time` | string | ISO 8601 date-time, UTC. |
| `version` | string |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## OpenAPI document

`GET /openapi.json`

This API described as OpenAPI 3.1. No token needed.

**Authentication:** none.

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/openapi.json" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/openapi.json",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/openapi.json", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` OpenAPI document

```json
{}
```

<details><summary>Response fields</summary>

</details>

### Errors

| Status | Codes |
|---|---|
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.
