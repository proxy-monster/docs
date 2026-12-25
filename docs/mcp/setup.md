# MCP setup

Same endpoint everywhere: `https://mcp.proxy.monster/mcp`. Clients with connector support open a sign-in window for your proxy.monster account. Command-line and scripted clients send an API key instead: create one in the [dashboard](https://dashboard.proxy.monster), under **Developers**, and replace `YOUR_API_KEY` below.

## Claude (web and desktop)

1. Open **Settings → Connectors** and choose **Add custom connector**.
2. Name it `proxy.monster` and paste `https://mcp.proxy.monster/mcp` as the server URL.
3. Connect, then sign in with your proxy.monster account in the window that opens. Leave payments off unless you want Claude to buy. If you allow them, we ask you to confirm it is you and to choose your limits.

Custom connectors depend on your Claude plan; on Team and Enterprise, an owner adds them for the organisation.

### Claude Desktop with a config file

If you prefer `claude_desktop_config.json`, bridge the remote server with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "proxy-monster": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.proxy.monster/mcp", "--header", "Authorization: Bearer YOUR_API_KEY"]
    }
  }
}
```

## Claude Code

```bash
claude mcp add --transport http proxy-monster https://mcp.proxy.monster/mcp
```

Then type `/mcp` in Claude Code, pick `proxy-monster` and sign in. Rather use an API key? Add it as a header:

```bash
claude mcp add --transport http proxy-monster https://mcp.proxy.monster/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Add the [agent skill](../../skills/proxy-monster/SKILL.md) too, so Claude Code knows the API, the proxy formats and the spending rules.

## ChatGPT

1. Add a custom MCP server (connector) and paste `https://mcp.proxy.monster/mcp` as its URL.
2. Choose OAuth as the authentication, then sign in with your proxy.monster account when ChatGPT asks.

Custom MCP connectors depend on your ChatGPT plan and, in a workspace, on what your admin allows.

## Cursor

Add this to `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "proxy-monster": {
      "url": "https://mcp.proxy.monster/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Without the `headers` line, Cursor opens the proxy.monster sign-in window instead.

## VS Code (Copilot agent)

Create `.vscode/mcp.json` in your project. VS Code asks for the key the first time the server starts and keeps it in its secure storage.

```json
{
  "inputs": [
    { "type": "promptString", "id": "proxy-monster-key", "description": "proxy.monster API key", "password": true }
  ],
  "servers": {
    "proxy-monster": {
      "type": "http",
      "url": "https://mcp.proxy.monster/mcp",
      "headers": { "Authorization": "Bearer ${input:proxy-monster-key}" }
    }
  }
}
```

## Codex

Add this to `~/.codex/config.toml`, then put your key in the `PROXY_MONSTER_API_KEY` environment variable before you start Codex:

```toml
[mcp_servers.proxy-monster]
url = "https://mcp.proxy.monster/mcp"
bearer_token_env_var = "PROXY_MONSTER_API_KEY"
```

## Gemini CLI

Add this to `~/.gemini/settings.json`. Note the key: `httpUrl`, not `url`.

```json
{
  "mcpServers": {
    "proxy-monster": {
      "httpUrl": "https://mcp.proxy.monster/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Other clients

Any client that speaks MCP over HTTP (streamable HTTP transport) works. Give it the endpoint. If it supports sign-in, it opens the proxy.monster window; otherwise send the header `Authorization: Bearer YOUR_API_KEY`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `401` / the client keeps asking to sign in | The key is wrong, revoked, or not sent: check the header, or remove the key and use the sign-in window. |
| `create_order` or `renew_service` refuses to buy, or `get_quote` returns no `quote_id` | Payments are off for this connection. Allow them in the dashboard (we ask you to confirm it is you and to choose your limits), or order from the dashboard yourself. |
| `spending_paused` | We have paused purchases through AI assistants for the moment. There is nothing to change on your side: try again later, or order from the dashboard. |
| A tool fails right after an update of the server | Your client may have kept the older tool list. Disconnect and reconnect it. |
| `spend_limit_exceeded` | The purchase is above the maximum per order or per 24 hours set for this connection or API key. Nothing was bought. Raise the limit in the dashboard, or buy less. |
| `quote_expired` | The quote is older than 10 minutes, was already used, or is unknown. Nothing new was bought. If an earlier call may have gone through, look at your services first; otherwise ask for a new quote. |
| `purchase_unconfirmed` | This purchase was already started and its result is not known yet. Look at your services and balance before buying again. |
| `price_changed` | The price moved after the quote. Nothing was bought. Ask for a new quote. |
| `insufficient_balance` | Top up the balance (`create_topup_link`), then ask again. |
| The connection disappeared | It expires after 30 days without use: connect again. |
