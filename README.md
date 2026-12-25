# proxy.monster developer documentation

[proxy.monster](https://proxy.monster) is a proxy provider: rotating residential, static residential (ISP), dedicated and rotating datacenter, and rotating IPv6 proxies, over HTTP(S) and SOCKS5. Sign-up needs an e-mail address only, and you pay in crypto or by card.

This repository is the developer documentation for:

- the **REST API** (`https://dashboard.proxy.monster/api/v1`): buy, manage and resell proxies from your own code;
- the **MCP server** (`https://mcp.proxy.monster/mcp`): connect Claude, ChatGPT, Cursor or any MCP client to your proxy.monster account;
- the **proxy gateways**: how to plug your proxies into curl, Python, Node.js, Scrapy or Playwright, with rotation, sticky sessions and country targeting;
- an **agent skill** ([`skills/proxy-monster/SKILL.md`](skills/proxy-monster/SKILL.md)) that teaches coding agents to use all of the above.

## Official SDKs

| Language | Install | Repository |
|---|---|---|
| Python | `pip install proxy-monster` | [proxy-monster/proxy-monster-python](https://github.com/proxy-monster/proxy-monster-python) |
| Node.js / TypeScript | `npm install proxy-monster` | [proxy-monster/proxy-monster-node](https://github.com/proxy-monster/proxy-monster-node) |

Both wrap the REST API (products, quotes, orders, services, usage) with retries and idempotent purchases, and return ready proxy URLs for `requests`, `httpx`, `aiohttp`, `fetch`, axios and node-fetch.

```python
import requests
from proxy_monster import ProxyMonster, for_requests
pm = ProxyMonster()  # reads PROXY_MONSTER_API_KEY or PM_TOKEN
url = pm.proxy("SERVICE_ID", country="US", session="sticky", session_minutes=10)
requests.get("https://api.ipify.org", proxies=for_requests(url))
```

## Get an API key

1. Create an account on [dashboard.proxy.monster](https://dashboard.proxy.monster) (e-mail and password, no ID check) and confirm your e-mail.
2. Top up your balance: API and MCP orders are paid from it.
3. Open **Developers → API tokens** and create a token with the scopes you need (`read`, `orders`, `manage`, `reseller`). Tokens start with `pm_live_`. The `orders` and `reseller` scopes let a token pay from your balance: we ask you to confirm it is you and to choose [spending limits](docs/authentication.md#spending-limits), or no limit.
4. Keep it in an environment variable:

```bash
export PM_TOKEN="pm_live_..."
curl https://dashboard.proxy.monster/api/v1/account/balance -H "Authorization: Bearer $PM_TOKEN"
```

## Contents

| Page | What it covers |
|---|---|
| [Quick start](docs/quickstart.md) | From an API key to a first order and its proxy list, in five calls |
| [Authentication](docs/authentication.md) | API tokens, scopes, spending limits, IP allowlists |
| [Conventions](docs/conventions.md) | JSON, money, dates, pagination, idempotency, rate limits |
| [Errors](docs/errors.md) | Error envelope and every error code |
| [Products](docs/products.md) | Product ids and what an order needs for each |
| [API reference](docs/api-reference/README.md) | Every endpoint, with curl, Python and Node.js examples |
| [Webhooks](docs/webhooks.md) | Events, delivery, retries and signature verification |
| [Connecting to proxies](docs/proxies/connection.md) | Gateway hosts, ports, HTTP and SOCKS5, rotation, sticky sessions, country targeting |
| [Code examples](docs/proxies/code-examples.md) | curl, Python requests, Scrapy, Playwright, Node.js |
| [MCP server](docs/mcp/README.md) | What it does, the twelve tools, spending rules |
| [MCP setup](docs/mcp/setup.md) | Claude Desktop, Claude Code, ChatGPT, Cursor, VS Code, Codex, Gemini CLI |
| [Reseller API](docs/reseller.md) | Sub-users, traffic allocation, bulk orders, exports |
| [Agent skill](skills/proxy-monster/SKILL.md) | A `SKILL.md` for Claude Code and other agents |
| [OpenAPI description](openapi.json) | The machine-readable API description |
| [Postman collection](postman/proxy-monster.postman_collection.json) | Every endpoint, ready to import in Postman (set the `token` variable). Also on the [Postman API Network](https://www.postman.com/proxy-monster/proxy-monster-api) |

## Links

- Website: https://proxy.monster
- Dashboard: https://dashboard.proxy.monster
- Live API reference: https://dashboard.proxy.monster/docs/api
- OpenAPI: https://dashboard.proxy.monster/api/v1/openapi.json
- MCP setup page: https://proxy.monster/mcp/
- Pricing: https://proxy.monster/pricing/
- Contact: contact@proxy.monster

## More from proxy.monster

- [proxy-monster/mcp](https://github.com/proxy-monster/mcp): remote MCP server for Claude, ChatGPT and Cursor
- [proxy-monster/proxy-monster-python](https://github.com/proxy-monster/proxy-monster-python): official Python SDK (`pip install proxy-monster`)
- [proxy-monster/proxy-monster-node](https://github.com/proxy-monster/proxy-monster-node): official Node.js / TypeScript SDK (`npm install proxy-monster`)
- [proxy-monster/proxy-data](https://github.com/proxy-monster/proxy-data): open data on proxy providers, KYC Index and crypto payment matrix (CC BY 4.0)
- [proxy-monster/n8n-nodes-proxy-monster](https://github.com/proxy-monster/n8n-nodes-proxy-monster): n8n community node
- [proxy.monster Proxy Generator](https://apify.com/proxy-monster/apify-proxy-generator): Apify Actor
- [proxy-monster/free-proxy-list](https://github.com/proxy-monster/free-proxy-list): free HTTP, HTTPS, SOCKS4 and SOCKS5 proxies, tested every few minutes

## License

The documentation is published under the [MIT License](LICENSE). The code samples can be copied into your own projects freely.
