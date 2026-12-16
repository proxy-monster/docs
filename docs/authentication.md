# Authentication

The REST API and the MCP server both accept a proxy.monster **API token** sent as a bearer token:

```http
Authorization: Bearer pm_live_...
```

## Create a token

1. Sign in to [dashboard.proxy.monster](https://dashboard.proxy.monster). Confirm your e-mail address first: tokens and webhook endpoints cannot be created before that (`email_not_verified`).
2. Open **Developers → API tokens**.
3. Choose the scopes and, optionally, an IP allowlist. Copy the token: it is shown once.

Live tokens start with `pm_live_`. The `pm_test_` prefix is reserved for a future sandbox and is refused today (`test_mode_unavailable`).

## Scopes

| Scope | Grants |
|---|---|
| `read` | Every `GET` outside the reseller area: account, catalog, services, usage, invoices. |
| `orders` | Spend the balance: orders, renewals, traffic top-ups. |
| `manage` | Changes that cost nothing: labels, auto-renew, IP allowlists, credentials, webhooks. |
| `reseller` | The `/reseller` area: sub-users, traffic allocation, bulk orders, exports. Needs reseller access on the account. |

A call outside the token's scopes answers `403 insufficient_scope`. Each endpoint of the [API reference](api-reference/README.md) states its scope.

## IP allowlist

A token can be locked to a list of IP addresses. A call from any other address answers `403 ip_not_allowed`.

## Store tokens safely

- Keep tokens in environment variables or a secret manager, never in source code or in a public repository.
- Give each integration its own token with the smallest set of scopes it needs.
- Revoke a token from **Developers → API tokens** as soon as it leaks.

## Examples

```bash
curl https://dashboard.proxy.monster/api/v1/account \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os
import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/account",
    headers={"Authorization": f"Bearer {os.environ['PM_TOKEN']}"},
    timeout=30,
)
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/account", {
  headers: { Authorization: `Bearer ${process.env.PM_TOKEN}` },
});
console.log(await resp.json());
```

## MCP clients

MCP clients that support sign-in (Claude, ChatGPT, other connector-based clients) open a proxy.monster sign-in window instead (OAuth), so they need no token. Command-line clients send the same `Authorization: Bearer` header. See [MCP setup](mcp/setup.md).
