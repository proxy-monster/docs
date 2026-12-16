# Connecting to the proxies

Every proxy.monster service gives you a **host**, **ports**, a **username** and a **password**. They appear in your dashboard as soon as the payment is confirmed, and through the API:

- `GET /services/{id}` returns `access`: `host`, `ports.http`, `ports.socks5`, `username`, `password`, `ip_allowlist`;
- `GET /services/{id}/proxy-list` returns ready-to-paste lines (see below);
- over MCP, `get_service`, `generate_proxies` and `get_code_sample` do the same.

The hosts and ports below are the ones used in the public examples. **Always take the host, port and credentials of your own service from the dashboard or the API**: they win if they differ.

Credentials are secrets: never commit them, never print them in shared logs.

## Protocols

HTTP, HTTPS and SOCKS5 are included on residential, static ISP, dedicated datacenter and rotating datacenter, at the same price and with the same credentials. Authenticate with `user:pass`, or add your server's IP to the service's allowlist and connect without a password (`host:port` format).

| Pool | Example gateway | HTTP | SOCKS5 |
|---|---|---|---|
| Residential | `gw.proxy.monster` | `1080` | `1081` |
| Rotating IPv6 | `gw.proxy.monster` | `7777` | see your dashboard |
| Rotating datacenter | from your dashboard | from your dashboard | from your dashboard |
| Static ISP, dedicated datacenter | one line per IP | from the proxy list | from the proxy list |

For SOCKS5, use `socks5h://` in clients that support it: the `h` lets the proxy resolve domain names.

## Rotation and sticky sessions

- **Rotating** (default on gateway pools): every request leaves from a new IP.
- **Sticky**: requests that carry the same session id keep the same exit IP.

### Residential: targeting and session go after the password

On residential, the country and the session are appended to the **password**, separated by underscores:

| Suffix | Meaning | Example |
|---|---|---|
| `_country-XX` | Exit country, ISO 3166-1 alpha-2 | `pass_country-US` |
| `_lifetime-N` | Keep the IP for N minutes | `pass_country-US_lifetime-10` |
| `_session-ID` | Session id of your choice | `pass_country-US_lifetime-10_session-a1b2c3d4` |

```text
http://user:pass_country-US@gw.proxy.monster:1080                              # rotating, US
http://user:pass_country-US_lifetime-10_session-a1b2c3d4@gw.proxy.monster:1080  # sticky 10 min, US
socks5h://user:pass_country-DE@gw.proxy.monster:1081                           # SOCKS5, Germany
```

State and city targeting are available too: `list_locations` (MCP) tells which levels each product accepts, and `GET /services/{id}/proxy-list?country=US&state=...&city=...` writes the suffixes for you.

### Rotating datacenter and IPv6: the session goes in the username

```text
http://user-session-a1b2c3d4:pass@gw.proxy.monster:7777   # IPv6, sticky
```

Rotating datacenter uses the same `user-session-<id>` pattern on the host and port of its own service.

Rotating IPv6 changes address per request (default), on a timer, or stays sticky with `-session-<id>`.

## Proxy list formats

`GET /services/{id}/proxy-list` (and the MCP tool `generate_proxies`) build the lines for you, with targeting and sessions applied:

| `format` | Line |
|---|---|
| `host_port_user_pass` (default) | `host:port:user:pass` |
| `user_pass_at_host_port` | `user:pass@host:port` |
| `url` | `scheme://user:pass@host:port` |
| `host_port` | `host:port` (IP allowlist authentication) |

Other query parameters: `protocol` (`http`, `https`, `socks5`), `output` (`json`, `txt`, `csv`), `quantity` (lines, for gateway products; sticky sessions get one id per line), `country`, `state`, `city`, `session` (`rotating`, `sticky`), `session_minutes` (1–1440).

```bash
curl "https://dashboard.proxy.monster/api/v1/services/SERVICE_ID/proxy-list?format=url&protocol=socks5&country=US&session=sticky&session_minutes=10&quantity=50&output=txt" \
  -H "Authorization: Bearer $PM_TOKEN"
```

## Common errors

| Status | From | Usual cause |
|---|---|---|
| `407` Proxy Authentication Required | the gateway | Wrong username or password (check the suffixes), or your IP is not on the allowlist. Do not retry blindly. |
| `403` | the target site | The target blocks the IP: switch pool (residential) or slow down. |
| `429` | the target site | Too many requests: back off, honour `Retry-After`, spread across more IPs. |

See [code examples](code-examples.md) for curl, Python, Scrapy, Playwright and Node.js.
