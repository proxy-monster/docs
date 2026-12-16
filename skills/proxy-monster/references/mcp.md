# MCP server

- Endpoint: `https://mcp.proxy.monster/mcp` (streamable HTTP)
- Auth: OAuth sign-in window, or `Authorization: Bearer <API key>`
- Claude Code: `claude mcp add --transport http proxy-monster https://mcp.proxy.monster/mcp`

| Tool | Spends |
|---|---|
| `get_account` (call first; returns `can_spend`) | no |
| `list_products`, `get_quote`, `list_locations` | no |
| `list_services`, `get_service`, `get_usage` | no |
| `generate_proxies`, `get_code_sample` | no |
| `create_topup_link` | no |
| `create_order`, `renew_service` (need `confirm: true` and `idempotency_key`) | yes |

Spending is off until the account owner allows it, comes from the balance only, and must be confirmed by the user with the price shown.
