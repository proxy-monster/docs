# Account

Your account, balance and balance movements.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `GET` | `/account` | [Get your account](#get-your-account) |
| `GET` | `/account/balance` | [Get your balance](#get-your-balance) |
| `GET` | `/account/transactions` | [List balance movements](#list-balance-movements) |

## Get your account

`GET /account`

Account id, email, balance, reseller status and the scopes of the token in use.

**Scope:** `read`  
**Operation id:** `getAccount`

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/account" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/account",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/account", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get your account

```json
{
  "id": "abc123",
  "email": "string",
  "name": "string",
  "created_at": "2026-12-08T12:00:00Z",
  "balance": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "reseller": {
    "enabled": false
  },
  "token": {
    "id": "abc123",
    "scopes": [
      "string"
    ],
    "expires_at": "2026-12-08T12:00:00Z"
  }
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `email` | string |  |
| `name` | string \| null |  |
| `created_at` | string | ISO 8601 date-time, UTC. |
| `balance` | object |  |
| `balance.amount_cents` | integer | Integer amount in cents. |
| `balance.currency` | `"USD"` |  |
| `reseller` | object |  |
| `reseller.enabled` | boolean |  |
| `token` | object |  |
| `token.id` | string |  |
| `token.scopes` | array of string |  |
| `token.expires_at` | string \| null |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Get your balance

`GET /account/balance`

Current balance in cents.

**Scope:** `read`  
**Operation id:** `getBalance`

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/account/balance" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/account/balance",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/account/balance", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get your balance

```json
{
  "available": {
    "amount_cents": 1250,
    "currency": "USD"
  }
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `available` | object |  |
| `available.amount_cents` | integer | Integer amount in cents. |
| `available.currency` | `"USD"` |  |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## List balance movements

`GET /account/transactions`

Credits and debits of your balance, newest first.

**Scope:** `read`  
**Operation id:** `listTransactions`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer | no | Page size (default 25, at most the documented maximum). |
| `cursor` | query | string | no | Opaque cursor from `next_cursor` of the previous page. |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/account/transactions" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/account/transactions",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/account/transactions", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List balance movements

```json
{
  "data": [
    {
      "id": "abc123",
      "type": "top_up",
      "amount": {
        "amount_cents": 1250,
        "currency": "USD"
      },
      "balance_after": {
        "amount_cents": 1250,
        "currency": "USD"
      },
      "note": "string",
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
| `data[].type` | `top_up` \| `invoice_payment` \| `refund` \| `commission` \| `withdrawal` \| `adjustment` \| `payment_credit` |  |
| `data[].amount` | object |  |
| `data[].amount.amount_cents` | integer | Integer amount in cents. |
| `data[].amount.currency` | `"USD"` |  |
| `data[].balance_after` | object |  |
| `data[].balance_after.amount_cents` | integer | Integer amount in cents. |
| `data[].balance_after.currency` | `"USD"` |  |
| `data[].note` | string \| null |  |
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
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.
