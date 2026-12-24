# MCP server

The proxy.monster MCP server connects AI assistants and coding agents (Claude, Claude Code, ChatGPT, Cursor, VS Code, Codex, Gemini CLI, or any [Model Context Protocol](https://modelcontextprotocol.io) client) to your proxy.monster account. Ask in plain words; the assistant checks your balance, gets quotes, hands you proxy lists and the code to use them, and buys only if you let it.

- **Endpoint:** `https://mcp.proxy.monster/mcp`
- **Transport:** streamable HTTP
- **Authentication:** sign in with your proxy.monster account in the window the client opens (OAuth), or send `Authorization: Bearer <API key>` (key created under **Developers** in the [dashboard](https://dashboard.proxy.monster)).

Setup for each client: [setup.md](setup.md).

## Tools

| Tool | What it does | Spends money |
|---|---|---|
| `get_account` | The signed-in account: e-mail, balance, and whether this connection may pay from the balance. Call it first. | no |
| `list_products` | Proxy products with public prices (volume tiers, plans, speeds), quantities, durations and countries. | no |
| `get_quote` | Exact price of a configuration (volume tiers, reseller discount, promo code) and whether the balance covers it. Never buys. | no |
| `list_locations` | For each product: countries at order time, and the targeting (country / state / city), session types and protocols `generate_proxies` accepts. | no |
| `list_services` | The account's proxy services with status, expiry and residential traffic left. | no |
| `get_service` | One service: status, expiry, traffic and how to connect (host, ports, username, password, allowed IPs). | no |
| `get_usage` | Traffic used over the last days (default 30) per service; for residential, GB bought, used and left. | no |
| `generate_proxies` | Ready-to-paste proxy lines for an active service, with country / state / city targeting and rotating or sticky sessions. | no |
| `get_code_sample` | A working cURL, Python (requests) and Node.js snippet that sends a request through the service and prints the exit IP. | no |
| `create_order` | Places an order paid from the balance. Needs `confirm: true` and an `idempotency_key`. | **yes** |
| `renew_service` | Extends a service (isp, datacenter, unlimited, rotating_datacenter, ipv6) paid from the balance. Needs `confirm: true` and an `idempotency_key`. | **yes** |
| `create_topup_link` | The link to the add-funds page, where the user pays by card or crypto themselves. | no |

### Order and quote arguments

`get_quote` and `create_order` take the fields of the chosen product only:

| Field | Products | Meaning |
|---|---|---|
| `product` | all | `residential`, `unlimited`, `isp`, `datacenter`, `rotating_datacenter`, `ipv6` |
| `gb` | residential | Traffic in GB (never expires) |
| `mbps`, `days` | unlimited | Speed, and 1 / 7 / 30 / 60 days (0 = 1 hour at 200 Mbps) |
| `days` | rotating_datacenter | 1, 7 or 30 |
| `quantity`, `months`, `country` | isp (country required, 1–24 months), datacenter (1–12 months) | Number of IPs, duration, ISO country code (`GB`, not `UK`) |
| `threads`, `months` | ipv6 | Threads, 1–12 months |
| `promo_code` | all | Optional |

`create_order` adds `label`, `confirm` and `idempotency_key`.

Automatic renewal cannot be switched on through MCP, because a renewal may charge a saved card. `create_order` refuses `auto_renew: true` and buys nothing. The account owner can switch renewal on in the dashboard, on the page of the service.

### `generate_proxies` arguments

| Field | Meaning |
|---|---|
| `service_id` | From `list_services` |
| `format` | `host_port_user_pass` (default), `user_pass_at_host_port`, `url`, `host_port` |
| `protocol` | `http` (default), `https`, `socks5` |
| `count` | Lines for gateway products (default 10); sticky sessions get one session id per line |
| `country`, `state`, `city` | Targeting, see `list_locations` |
| `session`, `session_minutes` | `rotating` or `sticky`, and minutes (1–1440) |

## You stay in charge

- **Spending is off by default.** A connected app cannot spend anything until the account owner ticks the box that lets it pay. `get_account` returns `can_spend`.
- **Balance only.** When it may pay, it pays from the account balance, never from a card.
- **Ask before buying.** The server instructs the assistant to show the quote and get an explicit yes before calling `create_order` or `renew_service` with `confirm: true`.
- **Disconnect any time** from the dashboard. A connection you stop using expires on its own after 30 days.
- **Credentials are secrets.** `get_service`, `generate_proxies` and `get_code_sample` return passwords; the assistant is told to show them only to the account owner.

## Example prompts

- "How much residential traffic do I have left?"
- "Which countries can I target with static ISP proxies?"
- "Quote me 100 dedicated datacenter IPs for a month."
- "Give me 50 US residential proxies as host:port:user:pass."
- "Write a Python snippet that rotates through my proxies."
- "Renew my IPv6 plan and send me a top-up link for later."

A typical exchange:

1. *How much residential traffic do I have left?* → `get_account`, `get_usage`
2. *Add 10 GB, then give me 50 US proxies for Python requests.* → `get_quote`, then the assistant states the price and asks
3. *Yes, go ahead.* → `create_order`, `generate_proxies`, `get_code_sample`

## Protocol details

The server speaks JSON-RPC 2.0 over streamable HTTP. The OAuth protected-resource metadata is at `https://mcp.proxy.monster/.well-known/oauth-protected-resource/mcp`, for clients that discover sign-in on their own.

```bash
curl -s https://mcp.proxy.monster/mcp \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```
