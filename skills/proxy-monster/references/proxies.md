# Proxy connection formats

Always use the host, port and credentials of the user's own service. Public example values:

| Pool | Host | HTTP | SOCKS5 | Session |
|---|---|---|---|---|
| Residential | `gw.proxy.monster` | 1080 | 1081 | in the password |
| Rotating IPv6 | `gw.proxy.monster` | 7777 | — | in the username |
| Rotating datacenter | per service | per service | per service | in the username |
| ISP, dedicated datacenter | one line per IP | | | none, static |

Residential password suffixes, in this order: `_country-XX`, `_lifetime-<minutes>`, `_session-<id>`.

```text
http://user:pass_country-US@gw.proxy.monster:1080
http://user:pass_country-US_lifetime-10_session-a1b2c3d4@gw.proxy.monster:1080
socks5h://user:pass_country-US@gw.proxy.monster:1081
http://user-session-a1b2c3d4:pass@gw.proxy.monster:7777
```

## Python

```python
import os

import requests

proxy = os.environ["PROXY_URL"]  # e.g. a line from generate_proxies with format "url"
r = requests.get("https://api64.ipify.org", proxies={"http": proxy, "https": proxy}, timeout=30)
print(r.text)
```

## Node.js

```javascript
import { ProxyAgent, fetch } from "undici";

const dispatcher = new ProxyAgent(process.env.PROXY_URL);
console.log(await (await fetch("https://api64.ipify.org", { dispatcher })).text());
```

## Playwright

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(proxy={"server": "http://gw.proxy.monster:1080", "username": "user", "password": "pass_country-US_lifetime-10_session-a1b2c3d4"})
    page = browser.new_page()
    page.goto("https://example.com")
```

Status codes: `407` from the gateway = credentials or allowlist; `403` / `429` from the target = blocked or rate-limited, back off or switch to residential.
