# Code examples

Replace `user` and `pass`, and the host and port if they differ, with the values of your service (dashboard, `GET /services/{id}`, or the MCP tool `get_service`). See [Connecting to the proxies](connection.md) for the formats.

## curl

```bash
# rotating residential, US exit
curl -x http://gw.proxy.monster:1080 -U "user:pass_country-US" https://api64.ipify.org

# SOCKS5
curl -x socks5h://gw.proxy.monster:1081 -U "user:pass_country-US" https://api64.ipify.org

# IPv6: three requests, three exit addresses
for i in 1 2 3; do
  curl -s -x http://gw.proxy.monster:7777 -U "user:pass" https://api64.ipify.org
  echo
done
```

## Python · requests

```python
import requests

proxy = "http://user:pass_country-US@gw.proxy.monster:1080"
proxies = {"http": proxy, "https": proxy}

for _ in range(3):
    r = requests.get("https://api64.ipify.org", proxies=proxies, timeout=30)
    print(r.text)  # a different IP each time
```

### Sticky session

```python
import uuid

import requests

session_id = uuid.uuid4().hex[:8]
proxy = f"http://user:pass_country-US_lifetime-10_session-{session_id}@gw.proxy.monster:1080"

s = requests.Session()
s.proxies = {"http": proxy, "https": proxy}
s.get("https://example.com/login", timeout=30)    # same exit IP...
s.get("https://example.com/account", timeout=30)  # ...for both requests
```

### SOCKS5

```bash
pip install "requests[socks]"
```

```python
import requests

proxy = "socks5h://user:pass_country-US@gw.proxy.monster:1081"
print(requests.get("https://api64.ipify.org", proxies={"http": proxy, "https": proxy}, timeout=30).text)
```

### Retries with back-off

```python
import random
import time

import requests

proxy = "http://user:pass_country-US@gw.proxy.monster:1080"
proxies = {"http": proxy, "https": proxy}
RETRY = {429, 500, 502, 503, 504}

def fetch(url, tries=5):
    for attempt in range(tries):
        try:
            r = requests.get(url, proxies=proxies, timeout=(10, 30))
        except requests.exceptions.ProxyError:
            raise  # wrong credentials (407) or gateway unreachable: fix the setup
        except (requests.ConnectionError, requests.Timeout):
            r = None  # network trouble: the next attempt gets a new IP
        if r is not None and r.status_code not in RETRY:
            return r
        retry_after = r.headers.get("Retry-After", "") if r is not None else ""
        wait = int(retry_after) if retry_after.isdigit() else 2 ** attempt + random.random()
        time.sleep(min(wait, 60))
    raise RuntimeError(f"Gave up on {url} after {tries} tries")
```

## Python · Scrapy

```python
import scrapy

PROXY = "http://user:pass_country-US@gw.proxy.monster:1080"

class PricesSpider(scrapy.Spider):
    name = "prices"
    start_urls = ["https://example.com/catalog"]
    custom_settings = {
        "ROBOTSTXT_OBEY": True,
        "AUTOTHROTTLE_ENABLED": True,
        "RETRY_TIMES": 3,
        "RETRY_HTTP_CODES": [429, 500, 502, 503, 504],
    }

    def start_requests(self):
        for url in self.start_urls:
            yield scrapy.Request(url, meta={"proxy": PROXY})

    def parse(self, response):
        for href in response.css("a.product::attr(href)").getall():
            yield response.follow(href, self.parse_product, meta={"proxy": PROXY})

    def parse_product(self, response):
        yield {"url": response.url, "price": response.css(".price::text").get()}
```

## Python · Playwright

Use a sticky session so the page and all its resources load from the same IP.

```python
import uuid

from playwright.sync_api import sync_playwright

session_id = uuid.uuid4().hex[:8]

with sync_playwright() as p:
    browser = p.chromium.launch(proxy={
        "server": "http://gw.proxy.monster:1080",
        "username": "user",
        "password": f"pass_country-US_lifetime-10_session-{session_id}",
    })
    page = browser.new_page()
    page.goto("https://example.com", timeout=60_000)
    print(page.title())
    browser.close()
```

## Python · a proxy list from the API

```python
import itertools
import os

import requests

API = "https://dashboard.proxy.monster/api/v1"
H = {"Authorization": f"Bearer {os.environ['PM_TOKEN']}"}

lines = requests.get(
    f"{API}/services/SERVICE_ID/proxy-list",
    headers=H,
    params={"format": "url", "country": "US", "session": "sticky", "session_minutes": 10, "quantity": 20},
    timeout=30,
).json()["lines"]

pool = itertools.cycle(lines)
for url in ["https://example.com/a", "https://example.com/b"]:
    proxy = next(pool)
    print(requests.get(url, proxies={"http": proxy, "https": proxy}, timeout=30).status_code)
```

## Node.js · undici

```javascript
import { ProxyAgent, fetch } from "undici";

const dispatcher = new ProxyAgent("http://user:pass_country-US@gw.proxy.monster:1080");
const res = await fetch("https://api64.ipify.org", { dispatcher });
console.log(await res.text());
```

## Node.js · SOCKS5

```javascript
import https from "node:https";
import { SocksProxyAgent } from "socks-proxy-agent";

const agent = new SocksProxyAgent("socks5h://user:pass_country-US@gw.proxy.monster:1081");
https.get("https://api64.ipify.org", { agent }, (res) => res.pipe(process.stdout));
```

## Node.js · Puppeteer

```javascript
import puppeteer from "puppeteer";

const browser = await puppeteer.launch({ args: ["--proxy-server=http://gw.proxy.monster:1080"] });
const page = await browser.newPage();
await page.authenticate({ username: "user", password: "pass_country-US_lifetime-10_session-a1b2c3d4" });
await page.goto("https://example.com");
console.log(await page.title());
await browser.close();
```

## Respect the sites you visit

Check `robots.txt`, keep a reasonable request rate, and follow the [Acceptable Use Policy](https://proxy.monster/acceptable-use/).
