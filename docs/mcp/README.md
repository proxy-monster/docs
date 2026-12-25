# MCP server

The proxy.monster MCP server connects AI assistants and coding agents (Claude, Claude Code, ChatGPT, Cursor, VS Code, Codex, Gemini CLI, or any [Model Context Protocol](https://modelcontextprotocol.io) client) to your proxy.monster account. Ask in plain words; the assistant checks your balance, gets quotes, hands you proxy lists and the code to use them, and buys only if you let it.

- **Endpoint:** `https://mcp.proxy.monster/mcp`
- **Transport:** streamable HTTP
- **Authentication:** sign in with your proxy.monster account in the window the client opens (OAuth), or send `Authorization: Bearer <API key>` (key created under **Developers** in the [dashboard](https://dashboard.proxy.monster)).

Setup for each client: [setup.md](setup.md).

## Tools

| Tool | What it does | Spends money |
|---|---|---|
| `get_account` | The signed-in account: e-mail, balance, whether this connection may pay from the balance, and the spending limits its owner set. Call it first. | no |
| `list_products` | Proxy products with public prices (volume tiers, plans, speeds), quantities, durations and countries. | no |
| `get_quote` | Exact price of an order (volume tiers, reseller discount, promo code) or of a renewal, and whether the balance covers it. When this connection may pay, it also returns the `quote_id` to buy with. Never buys. | no |
| `list_locations` | For each product: countries at order time, and the targeting (country / state / city), session types and protocols `generate_proxies` accepts. | no |
| `list_services` | The account's proxy services with status, expiry and residential traffic left. | no |
| `get_service` | One service: status, expiry, traffic and how to connect (host, ports, username, password, allowed IPs). | no |
| `get_usage` | Traffic used over the last days (default 30) per service; for residential, GB bought, used and left. | no |
| `generate_proxies` | Ready-to-paste proxy lines for an active service, with country / state / city targeting and rotating or sticky sessions. | no |
| `get_code_sample` | A working cURL, Python (requests) and Node.js snippet that sends a request through the service and prints the exit IP. | no |
| `create_order` | Buys what a quote describes, paid from the balance. Needs `quote_id`, `confirm: true` and an `idempotency_key`. | **yes** |
| `renew_service` | Extends a service (isp, datacenter, unlimited, rotating_datacenter, ipv6) as a renewal quote describes, paid from the balance. Needs `quote_id`, `confirm: true` and an `idempotency_key`. | **yes** |
| `create_topup_link` | The link to the add-funds page, where the user pays by card or crypto themselves. | no |

### Quote, then buy

Every purchase starts with a quote. `get_quote` prices either a new order or a renewal.

For a **new order**, give the fields of the chosen product only:

| Field | Products | Meaning |
|---|---|---|
| `product` | all | `residential`, `unlimited`, `isp`, `datacenter`, `rotating_datacenter`, `ipv6` |
| `gb` | residential | Traffic in GB (never expires) |
| `mbps`, `days` | unlimited | Speed, and 1 / 7 / 30 / 60 days (0 = 1 hour at 200 Mbps) |
| `days` | rotating_datacenter | 1, 7 or 30 |
| `quantity`, `months`, `country` | isp (1, 3 or 6 months), datacenter (1 month); country required for both | Number of IPs, duration, ISO country code (`GB`, not `UK`) |
| `threads`, `months` | ipv6 | Threads, 1 month |
| `promo_code` | all | Optional |

For a **renewal**, give the service instead:

| Field | Meaning |
|---|---|
| `service_id` | The service to extend, from `list_services` |
| `months` or `days` | Optional: how long to add |

When payments are allowed for this connection, the answer carries a `quote_id` and its `expires_at`. When they are off, it gives the price only.

`create_order` (new order) and `renew_service` (renewal) then take:

| Field | Tool | Meaning |
|---|---|---|
| `quote_id` | both | The quote the account owner agreed to |
| `label` | `create_order` | Optional name for the new service |
| `confirm` | both | `true`, only after an explicit yes from the account owner |
| `idempotency_key` | both | A new key for each purchase; the same key again only to retry that same purchase |

A quote is valid for 10 minutes and for one purchase, at exactly the price it shows. If the price has moved in the meantime, nothing is bought and the answer is `price_changed`. A quote that has expired, was already used or is unknown answers `quote_expired`. In both cases, ask for a new quote and show the new price.

If an earlier call may have gone through (a time-out, a lost answer), do not start with a new quote: repeat that call with its own `idempotency_key`, or look at `list_services` first. Otherwise you could buy twice.

Automatic renewal cannot be switched on through MCP, because a renewal may charge a saved card. The account owner can switch it on in the dashboard, on the page of the service.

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

- **Payments are off by default.** A connected app cannot spend anything until the account owner allows it. `get_account` returns `can_spend` and `spending_limits`.
- **Allowing payments takes a confirmation.** We ask the owner to confirm it is them: password, plus the two-step code when two-step verification is on, or a code by e-mail when the account has neither. We then send an e-mail to say that payments were allowed.
- **You set the limits.** When allowing payments, the owner chooses a maximum per order and per 24 hours, or no limit. Lowering a limit takes effect at once; raising one asks for the same confirmation. A purchase above a limit answers `spend_limit_exceeded` and nothing is bought.
- **Balance only.** When it may pay, it pays from the account balance, never from a card.
- **The price you saw is the price you pay.** Each purchase uses a quote, once, at exactly the price shown.
- **Ask before buying.** The server instructs the assistant to show the quote and get an explicit yes before calling `create_order` or `renew_service` with `confirm: true`.
- **Disconnect any time** from the dashboard. A connection you stop using expires on its own after 30 days.
- **API keys follow the same rules.** A client that connects with an API key can order and renew when that key has the Orders permission, within the limits set on the key. See [Spending limits](../authentication.md#spending-limits).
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
3. *Yes, go ahead.* → `create_order` with the `quote_id`, `generate_proxies`, `get_code_sample`

## Protocol details

The server speaks JSON-RPC 2.0 over streamable HTTP. The OAuth protected-resource metadata is at `https://mcp.proxy.monster/.well-known/oauth-protected-resource/mcp`, for clients that discover sign-in on their own.

```bash
curl -s https://mcp.proxy.monster/mcp \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```
