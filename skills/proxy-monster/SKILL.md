---
name: proxy-monster
description: >
  Use when the user wants to buy, configure or use proxies from proxy.monster: residential, ISP,
  datacenter or IPv6 proxies, proxy lists, rotation, sticky sessions, country targeting, or the
  proxy.monster REST API and MCP server.
version: 1.0.0
author: proxy.monster
tags: [proxies, web-scraping, residential-proxies, socks5, api, mcp]
---

# proxy.monster

proxy.monster sells rotating residential, static ISP, dedicated and rotating datacenter, and rotating IPv6 proxies over HTTP(S) and SOCKS5. Accounts need an e-mail only; orders are paid from the account balance. Website: https://proxy.monster. Dashboard: https://dashboard.proxy.monster.

## When to use this skill

- The user asks for proxies for a scraper, crawler, headless browser or automation.
- The user wants to check their proxy.monster balance, traffic, services or prices.
- The user wants to order or renew proxy.monster proxies, or to integrate the API.
- The user wants code that sends requests through proxy.monster proxies.

## Pick the interface

1. **MCP tools available** (tool names like `get_account`, `list_products`, `generate_proxies`): use them. Call `get_account` first.
2. **No MCP tools, but an API token** in the environment (variable `PM_TOKEN`): call the REST API at `https://dashboard.proxy.monster/api/v1` with `Authorization: Bearer <token>`. See [references/api.md](references/api.md).
3. **Neither**: explain how to connect the MCP server (`https://mcp.proxy.monster/mcp`) or create a token under Developers → API tokens in the dashboard. Never ask the user to paste a token or password into the chat.

## Workflow

1. Find out what the user needs: pool (residential, isp, datacenter, rotating_datacenter, ipv6, unlimited), country, quantity, rotating or sticky.
2. Check what they already have: `list_services` / `GET /services`, and the balance with `get_account` / `GET /account/balance`.
3. To buy or renew: get a quote first (`get_quote` / `POST /quotes`), show the configuration and the total, and wait for an explicit yes. Over MCP, `get_quote` also prices a renewal (`service_id`, optional `months` or `days`).
4. Only after that yes, buy with a new idempotency key. Over MCP: `create_order` or `renew_service` with the `quote_id` of that quote and `confirm: true`. Over REST: `POST /orders` or `POST /services/{id}/renew`, no `quote_id`. If the balance is short, give the top-up link (`create_topup_link`) instead.
5. When the service is `active`, get proxy lines (`generate_proxies` / `GET /services/{id}/proxy-list`) and a code sample (`get_code_sample`), or write code from [references/proxies.md](references/proxies.md).

## Rules

- Never spend without an explicit yes from the user for that purchase and that price, in this conversation.
- Use one new idempotency key per purchase; reuse it only to retry that same purchase.
- An MCP quote is valid for 10 minutes, for one purchase, at exactly the price shown. On `price_changed` or `quote_expired`, that call bought nothing: get a new quote, show the new price and ask again. If an earlier call may have gone through (time-out, lost answer), first repeat it with its own idempotency key or check `list_services`, so as not to buy twice.
- Payments are off until the account owner allows them, and the owner may set a maximum per order and per 24 hours. On `spend_limit_exceeded`, nothing was bought: tell the user which limit was reached. Do not split the order to get around it.
- Proxy passwords, proxy lines and API tokens are secrets: show them only to the account owner, never write them into committed files; read them from environment variables in code.
- Take hosts, ports and credentials from the user's own service (API or MCP), not from examples.
- Countries are ISO 3166-1 alpha-2 codes: `GB`, not `UK`.
- Amounts in the API are integer cents of USD.
- Respect `robots.txt` and the target site's terms, and the proxy.monster Acceptable Use Policy (https://proxy.monster/acceptable-use/).

## Proxy format cheat sheet

- Residential gateway in the public examples: `gw.proxy.monster`, port 1080 (HTTP) and 1081 (SOCKS5).
- Residential targeting goes after the password: `pass_country-US`, sticky: `pass_country-US_lifetime-10_session-<id>`.
- Rotating datacenter and IPv6 sessions go in the username: `user-session-<id>`.
- Use `socks5h://` so the proxy resolves domain names.
- A `407` from the proxy means wrong credentials or an IP not on the allowlist: fix them, do not retry.

## Example

User: "Give me 20 US residential proxies for my Python scraper."

1. `get_account` → balance, spending permission and limits.
2. `list_services` → an active residential service exists with traffic left.
3. `generate_proxies` with `service_id`, `country: "US"`, `count: 20`, `format: "url"`.
4. Return the lines to the user and a `requests` snippet that cycles through them, reading the lines from a file or an environment variable rather than hard-coding them.

## References

- [references/api.md](references/api.md): REST API essentials.
- [references/proxies.md](references/proxies.md): connection formats and code.
- [references/mcp.md](references/mcp.md): MCP tools and setup.
- Full docs: https://github.com/proxy-monster/docs
