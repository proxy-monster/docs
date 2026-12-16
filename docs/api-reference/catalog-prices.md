# Catalog and prices

Products, live prices and server-side quotes.

Base URL: `https://dashboard.proxy.monster/api/v1`. All requests need `Authorization: Bearer <API key>` unless noted. See [Authentication](../authentication.md).

| Method | Path | Summary |
|---|---|---|
| `GET` | `/products` | [List products](#list-products) |
| `GET` | `/products/{product}` | [Get a product](#get-a-product) |
| `POST` | `/quotes` | [Quote an order](#quote-an-order) |

## List products

`GET /products`

Every product with its options and live unit prices, including your reseller discount when it applies.

**Scope:** `read`  
**Operation id:** `listProducts`

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/products" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/products",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/products", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` List products

```json
{
  "data": [
    {
      "id": "residential",
      "name": "string",
      "unit": "gb",
      "orderable": false,
      "coming_soon": false,
      "billing": "prepaid_traffic",
      "quantity": {
        "min": 1,
        "max": 1
      },
      "tiers": [
        {
          "min_quantity": 1,
          "unit_price": {
            "amount_cents": null,
            "currency": null
          }
        }
      ],
      "plans": [
        {
          "days": 1,
          "price": {
            "amount_cents": null,
            "currency": null
          }
        }
      ],
      "speeds": [
        {
          "mbps": 1,
          "prices": []
        }
      ],
      "durations": {
        "unit": "months",
        "values": []
      },
      "countries": [
        "string"
      ],
      "stock": {}
    }
  ]
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `data` | array of object |  |
| `data[].id` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `data[].name` | string |  |
| `data[].unit` | `gb` \| `ip` \| `thread` \| `plan` \| `speed` |  |
| `data[].orderable` | boolean |  |
| `data[].coming_soon` | boolean |  |
| `data[].billing` | `prepaid_traffic` \| `monthly` \| `fixed_term` | prepaid_traffic never expires; monthly and fixed_term end and can be renewed. |
| `data[].quantity` | object \| null |  |
| `data[].tiers` | array of object | Volume tiers: the quantity pays the unit price of the highest tier it reaches, on every unit. |
| `data[].tiers[].min_quantity` | integer |  |
| `data[].tiers[].unit_price` | object |  |
| `data[].plans` | array of object |  |
| `data[].plans[].days` | integer |  |
| `data[].plans[].price` | object |  |
| `data[].speeds` | array of object |  |
| `data[].speeds[].mbps` | integer |  |
| `data[].speeds[].prices` | array of object |  |
| `data[].durations` | object \| null |  |
| `data[].countries` | array of string \| null |  |
| `data[].stock` | object \| null | Static ISP and dedicated datacenter: addresses in stock per country (ISO code). 0 = sold out, null = open (count unknown). Refreshed every few minutes; delivery checks again. |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Get a product

`GET /products/{product}`

One product with its options and live prices.

**Scope:** `read`  
**Operation id:** `getProduct`

### Parameters

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | yes | Product id. |

### Example request

```bash
curl "https://dashboard.proxy.monster/api/v1/products/residential" \
  -H "Authorization: Bearer $PM_TOKEN"
```

```python
import os

import requests

resp = requests.get(
    "https://dashboard.proxy.monster/api/v1/products/residential",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/products/residential", {
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
  },
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Get a product

```json
{
  "id": "residential",
  "name": "string",
  "unit": "gb",
  "orderable": false,
  "coming_soon": false,
  "billing": "prepaid_traffic",
  "quantity": {
    "min": 1,
    "max": 1
  },
  "tiers": [
    {
      "min_quantity": 1,
      "unit_price": {
        "amount_cents": 1250,
        "currency": "USD"
      }
    }
  ],
  "plans": [
    {
      "days": 1,
      "price": {
        "amount_cents": 1250,
        "currency": "USD"
      }
    }
  ],
  "speeds": [
    {
      "mbps": 1,
      "prices": [
        {
          "days": 1,
          "price": {
            "amount_cents": null,
            "currency": null
          }
        }
      ]
    }
  ],
  "durations": {
    "unit": "months",
    "values": [
      1
    ]
  },
  "countries": [
    "string"
  ],
  "stock": {}
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `id` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `name` | string |  |
| `unit` | `gb` \| `ip` \| `thread` \| `plan` \| `speed` |  |
| `orderable` | boolean |  |
| `coming_soon` | boolean |  |
| `billing` | `prepaid_traffic` \| `monthly` \| `fixed_term` | prepaid_traffic never expires; monthly and fixed_term end and can be renewed. |
| `quantity` | object \| null |  |
| `tiers` | array of object | Volume tiers: the quantity pays the unit price of the highest tier it reaches, on every unit. |
| `tiers[].min_quantity` | integer |  |
| `tiers[].unit_price` | object |  |
| `tiers[].unit_price.amount_cents` | integer | Integer amount in cents. |
| `tiers[].unit_price.currency` | `"USD"` |  |
| `plans` | array of object |  |
| `plans[].days` | integer |  |
| `plans[].price` | object |  |
| `plans[].price.amount_cents` | integer | Integer amount in cents. |
| `plans[].price.currency` | `"USD"` |  |
| `speeds` | array of object |  |
| `speeds[].mbps` | integer |  |
| `speeds[].prices` | array of object |  |
| `speeds[].prices[].days` | integer |  |
| `speeds[].prices[].price` | object |  |
| `durations` | object \| null |  |
| `countries` | array of string \| null |  |
| `stock` | object \| null | Static ISP and dedicated datacenter: addresses in stock per country (ISO code). 0 = sold out, null = open (count unknown). Refreshed every few minutes; delivery checks again. |

</details>

### Errors

| Status | Codes |
|---|---|
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 404 | `not_found` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.

## Quote an order

`POST /quotes`

Prices an order exactly as it would be charged, without buying anything.

**Scope:** `read`  
**Operation id:** `createQuote`

### Request body

One of the following shapes, chosen by `product`:

**`residential`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"residential"` | yes |  |
| `gb` | integer | yes | Traffic in GB (never expires). |

**`unlimited`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"unlimited"` | yes |  |
| `mbps` | integer | yes | Speed in Mbps. |
| `days` | `0` \| `1` \| `7` \| `30` \| `60` | yes | Days, or 0 for 1 hour (200 Mbps only, cannot be renewed). |

**`isp`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"isp"` | yes |  |
| `quantity` | integer | yes | Number of IPs. |
| `months` | integer | no |  |
| `country` | string | yes | ISO 3166-1 alpha-2 country code (GB, not UK). |

**`datacenter`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"datacenter"` | yes |  |
| `quantity` | integer | yes | Number of IPs. |
| `months` | integer | no |  |
| `country` | string | yes | ISO 3166-1 alpha-2 country code (GB, not UK). |

**`rotating_datacenter`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"rotating_datacenter"` | yes |  |
| `days` | `1` \| `7` \| `30` | yes |  |

**`ipv6`**

| Field | Type | Required | Description |
|---|---|---|---|
| `product` | `"ipv6"` | yes |  |
| `threads` | integer | yes |  |
| `months` | integer | no |  |

Plus, for every product:

| Field | Type | Required | Description |
|---|---|---|---|
| `promo_code` | string \| null | no |  |

### Example request

```bash
curl -X POST "https://dashboard.proxy.monster/api/v1/quotes" \
  -H "Authorization: Bearer $PM_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"product": "residential", "gb": 25}'
```

```python
import os

import requests

resp = requests.post(
    "https://dashboard.proxy.monster/api/v1/quotes",
    headers={
        "Authorization": f"Bearer {os.environ['PM_TOKEN']}",
    },
    json={"product": "residential", "gb": 25},
    timeout=30,
)
resp.raise_for_status()
print(resp.json())
```

```javascript
const resp = await fetch("https://dashboard.proxy.monster/api/v1/quotes", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.PM_TOKEN}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({"product": "residential", "gb": 25}),
});
if (!resp.ok) throw new Error(`${resp.status}: ${await resp.text()}`);
console.log(await resp.json());
```

### Response

`200` Quote an order

```json
{
  "product": "residential",
  "quantity": 1,
  "unit": "string",
  "unit_price": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "subtotal": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "discount": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "reseller_discount": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "promo_discount": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "total": {
    "amount_cents": 1250,
    "currency": "USD"
  },
  "period_days": 1,
  "description": "string",
  "promo_code": "string",
  "promo_error": "string",
  "quoted_at": "2026-12-08T12:00:00Z"
}
```

<details><summary>Response fields</summary>

| Field | Type | Description |
|---|---|---|
| `product` | `residential` \| `unlimited` \| `isp` \| `datacenter` \| `rotating_datacenter` \| `ipv6` \| `mobile` | Product id. |
| `quantity` | integer |  |
| `unit` | string |  |
| `unit_price` | object |  |
| `unit_price.amount_cents` | integer | Integer amount in cents. |
| `unit_price.currency` | `"USD"` |  |
| `subtotal` | object |  |
| `subtotal.amount_cents` | integer | Integer amount in cents. |
| `subtotal.currency` | `"USD"` |  |
| `discount` | object |  |
| `discount.amount_cents` | integer | Integer amount in cents. |
| `discount.currency` | `"USD"` |  |
| `reseller_discount` | object |  |
| `reseller_discount.amount_cents` | integer | Integer amount in cents. |
| `reseller_discount.currency` | `"USD"` |  |
| `promo_discount` | object |  |
| `promo_discount.amount_cents` | integer | Integer amount in cents. |
| `promo_discount.currency` | `"USD"` |  |
| `total` | object |  |
| `total.amount_cents` | integer | Integer amount in cents. |
| `total.currency` | `"USD"` |  |
| `period_days` | integer \| null |  |
| `description` | string |  |
| `promo_code` | string \| null |  |
| `promo_error` | string \| null | Why the promo code was not applied (the quote stays valid without it). |
| `quoted_at` | string | ISO 8601 date-time, UTC. |

</details>

### Errors

| Status | Codes |
|---|---|
| 400 | `validation_error`, `invalid_json` |
| 401 | `unauthorized` |
| 403 | `insufficient_scope` |
| 409 | `out_of_stock` |
| 422 | `quote_refused` |
| 429 | `rate_limited` |
| 500 | `internal_error` |

See [Errors](../errors.md) for every code.
