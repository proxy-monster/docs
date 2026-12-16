# API reference

Every endpoint of the proxy.monster REST API, generated from the public OpenAPI description ([`openapi.json`](../../openapi.json), also served at `https://dashboard.proxy.monster/api/v1/openapi.json`).

Base URL: `https://dashboard.proxy.monster/api/v1`

| Method | Path | Summary | Scope |
|---|---|---|---|
| `GET` | `/health` | [Health and server time](system.md#health-and-server-time) | — |
| `GET` | `/openapi.json` | [OpenAPI document](system.md#openapi-document) | — |
| `GET` | `/account` | [Get your account](account.md#get-your-account) | `read` |
| `GET` | `/account/balance` | [Get your balance](account.md#get-your-balance) | `read` |
| `GET` | `/account/transactions` | [List balance movements](account.md#list-balance-movements) | `read` |
| `GET` | `/products` | [List products](catalog-prices.md#list-products) | `read` |
| `GET` | `/products/{product}` | [Get a product](catalog-prices.md#get-a-product) | `read` |
| `POST` | `/quotes` | [Quote an order](catalog-prices.md#quote-an-order) | `read` |
| `POST` | `/orders` | [Place an order](orders.md#place-an-order) | `orders` |
| `GET` | `/orders` | [List orders](orders.md#list-orders) | `read` |
| `GET` | `/orders/{id}` | [Get an order](orders.md#get-an-order) | `read` |
| `GET` | `/services` | [List services](services.md#list-services) | `read` |
| `GET` | `/services/{id}` | [Get a service](services.md#get-a-service) | `read` |
| `PATCH` | `/services/{id}` | [Update a service](services.md#update-a-service) | `manage` |
| `GET` | `/services/{id}/proxy-list` | [Export a proxy list](services.md#export-a-proxy-list) | `read` |
| `POST` | `/services/{id}/renew` | [Renew a service](services.md#renew-a-service) | `orders` |
| `POST` | `/services/{id}/top-up` | [Add traffic](services.md#add-traffic) | `orders` |
| `POST` | `/services/{id}/ip-allowlist` | [Allow an IP](services.md#allow-an-ip) | `manage` |
| `DELETE` | `/services/{id}/ip-allowlist/{ip}` | [Remove an allowed IP](services.md#remove-an-allowed-ip) | `manage` |
| `POST` | `/services/{id}/credentials/reset` | [Reset credentials](services.md#reset-credentials) | `manage` |
| `POST` | `/services/{id}/swap` | [Replace the IP addresses](services.md#replace-the-ip-addresses) | `manage` |
| `GET` | `/services/{id}/usage` | [Get service usage](usage.md#get-service-usage) | `read` |
| `GET` | `/usage` | [Get usage](usage.md#get-usage) | `read` |
| `GET` | `/invoices` | [List invoices](invoices.md#list-invoices) | `read` |
| `GET` | `/invoices/{id}` | [Get an invoice](invoices.md#get-an-invoice) | `read` |
| `GET` | `/webhooks/events` | [List event types](webhooks.md#list-event-types) | `read` |
| `GET` | `/webhooks` | [List webhook endpoints](webhooks.md#list-webhook-endpoints) | `read` |
| `POST` | `/webhooks` | [Create a webhook endpoint](webhooks.md#create-a-webhook-endpoint) | `manage` |
| `GET` | `/webhooks/{id}` | [Get a webhook endpoint](webhooks.md#get-a-webhook-endpoint) | `read` |
| `PATCH` | `/webhooks/{id}` | [Update a webhook endpoint](webhooks.md#update-a-webhook-endpoint) | `manage` |
| `DELETE` | `/webhooks/{id}` | [Delete a webhook endpoint](webhooks.md#delete-a-webhook-endpoint) | `manage` |
| `POST` | `/webhooks/{id}/rotate-secret` | [Rotate the signing secret](webhooks.md#rotate-the-signing-secret) | `manage` |
| `POST` | `/webhooks/{id}/test` | [Send a test event](webhooks.md#send-a-test-event) | `manage` |
| `GET` | `/webhooks/{id}/deliveries` | [List deliveries](webhooks.md#list-deliveries) | `read` |
| `POST` | `/webhooks/{id}/deliveries/{delivery_id}/retry` | [Retry a delivery](webhooks.md#retry-a-delivery) | `manage` |
| `GET` | `/reseller` | [Reseller overview](reseller.md#reseller-overview) | `reseller` |
| `GET` | `/reseller/prices` | [Reseller price list](reseller.md#reseller-price-list) | `reseller` |
| `GET` | `/reseller/sub-users` | [List sub-users](reseller.md#list-sub-users) | `reseller` |
| `POST` | `/reseller/sub-users` | [Create a sub-user](reseller.md#create-a-sub-user) | `reseller` |
| `GET` | `/reseller/sub-users/{id}` | [Get a sub-user](reseller.md#get-a-sub-user) | `reseller` |
| `PATCH` | `/reseller/sub-users/{id}` | [Update a sub-user](reseller.md#update-a-sub-user) | `reseller` |
| `DELETE` | `/reseller/sub-users/{id}` | [Delete a sub-user](reseller.md#delete-a-sub-user) | `reseller` |
| `POST` | `/reseller/sub-users/{id}/suspend` | [Suspend a sub-user](reseller.md#suspend-a-sub-user) | `reseller` |
| `POST` | `/reseller/sub-users/{id}/resume` | [Resume a sub-user](reseller.md#resume-a-sub-user) | `reseller` |
| `POST` | `/reseller/sub-users/{id}/credentials/reset` | [Reset a sub-user password](reseller.md#reset-a-sub-user-password) | `reseller` |
| `POST` | `/reseller/sub-users/{id}/allocate` | [Allocate traffic](reseller.md#allocate-traffic) | `reseller` |
| `POST` | `/reseller/sub-users/{id}/reclaim` | [Reclaim traffic](reseller.md#reclaim-traffic) | `reseller` |
| `POST` | `/reseller/orders` | [Bulk order](reseller.md#bulk-order) | `reseller` |
| `GET` | `/reseller/exports/usage` | [Export usage](reseller.md#export-usage) | `reseller` |
| `GET` | `/reseller/exports/billing` | [Export billing](reseller.md#export-billing) | `reseller` |
