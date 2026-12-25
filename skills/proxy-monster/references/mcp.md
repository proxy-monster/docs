# MCP server

- Endpoint: `https://mcp.proxy.monster/mcp` (streamable HTTP)
- Auth: OAuth sign-in window, or `Authorization: Bearer <API key>`
- Claude Code: `claude mcp add --transport http proxy-monster https://mcp.proxy.monster/mcp`

| Tool | Spends |
|---|---|
| `get_account` (call first; returns `can_spend` and `spending_limits`) | no |
| `list_products`, `get_quote`, `list_locations` | no |
| `list_services`, `get_service`, `get_usage` | no |
| `generate_proxies`, `get_code_sample` | no |
| `create_topup_link` | no |
| `create_order` (`quote_id`, optional `label`, `confirm: true`, `idempotency_key`) | yes |
| `renew_service` (`quote_id`, `confirm: true`, `idempotency_key`) | yes |

## Buying

1. `get_quote` with the order (`product` and its fields) or the renewal (`service_id`, optional `months` or `days`). When payments are allowed, it returns `quote_id` and `expires_at`.
2. Show the price and wait for an explicit yes.
3. `create_order` or `renew_service` with that `quote_id`.

A quote is valid for 10 minutes, for one purchase, at exactly the price shown.

| Refusal | Meaning (this call bought nothing) |
|---|---|
| `price_changed` | The price moved: get a new quote and ask again |
| `quote_expired` | Expired, already used or unknown quote: if an earlier call may have gone through, check `list_services` first; otherwise get a new one and ask again |
| `spend_limit_exceeded` | Above the owner's maximum per order or per 24 hours: tell the user |

Payments are off until the account owner allows them. They come from the balance only, within the limits the owner chose.
