# Products

Every order names one product id. `GET /products` returns the live catalogue with prices, volume tiers, plans, durations and the countries you can choose; `POST /quotes` prices an exact configuration. Public prices are also on [proxy.monster/pricing](https://proxy.monster/pricing/).

| Product id | What it is | Billed by | Order fields |
|---|---|---|---|
| `residential` | Rotating residential proxies: real home IPs, country / state / city targeting, rotating or sticky sessions | GB of traffic, never expires | `gb` |
| `unlimited` | Unlimited residential traffic at a fixed speed | speed × days | `mbps`, `days` (1, 7, 30, 60, or 0 for a 1-hour plan at 200 Mbps) |
| `isp` | Static residential (ISP) IPs, yours for the period | IP per month | `quantity`, `country` (required), `months` (1–24) |
| `datacenter` | Dedicated datacenter IPv4, used by you alone | IP per month | `quantity`, `country`, `months` (1–12) |
| `rotating_datacenter` | Rotating datacenter pool, unlimited threads and bandwidth | plan | `days` (1, 7 or 30) |
| `ipv6` | Rotating IPv6, billed by concurrent thread | thread per month | `threads`, `months` (1–12) |
| `mobile` | Mobile proxies | — | Not orderable yet (`coming_soon: true`) |

Every order also accepts `label`, `external_ref`, `auto_renew`, `promo_code` and `whitelist_ips`. See [Place an order](api-reference/orders.md#place-an-order).

Countries are ISO 3166-1 alpha-2 codes: `GB`, not `UK`.

## Volume tiers

`tiers` lists `{ min_quantity, unit_price }`. The whole quantity pays the unit price of the highest tier it reaches, on every unit. A reseller discount and a promo code, when they apply, show up in the quote as `reseller_discount` and `promo_discount`.

## Examples

```bash
# 10 GB of residential traffic
curl -X POST https://dashboard.proxy.monster/api/v1/quotes \
  -H "Authorization: Bearer $PM_TOKEN" -H "Content-Type: application/json" \
  -d '{"product":"residential","gb":10}'

# 20 static ISP IPs in Germany for 3 months
curl -X POST https://dashboard.proxy.monster/api/v1/quotes \
  -H "Authorization: Bearer $PM_TOKEN" -H "Content-Type: application/json" \
  -d '{"product":"isp","quantity":20,"country":"DE","months":3}'

# 500 IPv6 threads for 1 month
curl -X POST https://dashboard.proxy.monster/api/v1/quotes \
  -H "Authorization: Bearer $PM_TOKEN" -H "Content-Type: application/json" \
  -d '{"product":"ipv6","threads":500}'
```
