# Reseller API

The [reseller program](https://proxy.monster/proxy-reseller-program/) lets you sell proxy.monster proxies to your own customers from one account and one balance:

- **sub-users**: residential proxy accounts inside yours, each with its own username, password and a traffic allowance cut from your residential pool;
- **bulk orders**: several static products (ISP, datacenter, ...) in one call, one line per customer;
- **exports**: usage and billing over a date range, in JSON or CSV, carrying your own `external_ref`;
- **a price tier** that follows what you paid over the last 30 days.

Endpoints live under `/reseller` and need a token with the `reseller` scope. Reseller access is enabled per account: open **API → Reseller** in your dashboard to see where you stand. Without it, calls answer `403 reseller_required`.

Sub-users need an active residential plan (`409 reseller_pool_missing` otherwise). Traffic moves in MB (1 GB = 1,000 MB); the total allocated never exceeds your pool (`409 pool_exceeded`), and you can only reclaim traffic a sub-user has not used (`409 reclaim_exceeds_unused`).

## Operations

| Method | Path | What it does |
|---|---|---|
| `GET` | `/reseller` | Your tier, residential pool and sub-user counts |
| `GET` | `/reseller/prices` | Your discount tier, the next one, the spend left to reach it, unit prices after discount |
| `GET` | `/reseller/sub-users` | Sub-users with allocated and used traffic |
| `POST` | `/reseller/sub-users` | Create a sub-user, optionally with traffic from your pool |
| `GET` | `/reseller/sub-users/{id}` | One sub-user with its credentials, traffic and status |
| `PATCH` | `/reseller/sub-users/{id}` | Change the label, external reference or low-traffic threshold |
| `DELETE` | `/reseller/sub-users/{id}` | Delete; unused traffic returns to your pool |
| `POST` | `/reseller/sub-users/{id}/suspend` | Block access until resumed (credentials change) |
| `POST` | `/reseller/sub-users/{id}/resume` | Give access back |
| `POST` | `/reseller/sub-users/{id}/credentials/reset` | Issue a new password |
| `POST` | `/reseller/sub-users/{id}/allocate` | Move MB from your pool to the sub-user |
| `POST` | `/reseller/sub-users/{id}/reclaim` | Move unused MB back to your pool |
| `POST` | `/reseller/orders` | Bulk order of static products, paid together |
| `GET` | `/reseller/exports/usage` | Sub-user usage, JSON or CSV |
| `GET` | `/reseller/exports/billing` | Invoices and balance movements, JSON or CSV |

Full request and response fields: [API reference → Reseller](api-reference/reseller.md).

## Create a sub-user with 5 GB

```bash
curl -X POST https://dashboard.proxy.monster/api/v1/reseller/sub-users \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"label":"customer-42","external_ref":"CUS-42","mb":5000,"low_traffic_mb":500}'
```

```python
import os, uuid
import requests

API = "https://dashboard.proxy.monster/api/v1"
H = {"Authorization": f"Bearer {os.environ['PM_TOKEN']}"}

sub = requests.post(
    f"{API}/reseller/sub-users",
    headers={**H, "Idempotency-Key": str(uuid.uuid4())},
    json={"label": "customer-42", "external_ref": "CUS-42", "mb": 5000},
    timeout=30,
).json()

# top it up later with 2 GB more
requests.post(
    f"{API}/reseller/sub-users/{sub['id']}/allocate",
    headers={**H, "Idempotency-Key": str(uuid.uuid4())},
    json={"mb": 2000},
    timeout=30,
)
```

## Bulk order

```bash
curl -X POST https://dashboard.proxy.monster/api/v1/reseller/orders \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"items":[
        {"product":"isp","quantity":5,"country":"US","label":"customer-42","external_ref":"CUS-42"},
        {"product":"datacenter","quantity":10,"country":"DE","label":"customer-43","external_ref":"CUS-43"}
      ]}'
```

The lines are paid together from the balance: all or nothing on the payment.

## White label

The program is API-first: there is no storefront to rebrand. Your customers never need a proxy.monster account; they get the credentials you give them. Proxies answer on the proxy.monster gateway host by default; a gateway host name of your own can be enabled by support.
