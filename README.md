# Beehexa Webhook — Magento 2 module

[![Latest Stable Version](https://img.shields.io/packagist/v/beehexa/module-webhook.svg)](https://packagist.org/packages/beehexa/module-webhook)
[![Total Downloads](https://img.shields.io/packagist/dt/beehexa/module-webhook.svg)](https://packagist.org/packages/beehexa/module-webhook)
[![PHP Version](https://img.shields.io/packagist/php-v/beehexa/module-webhook.svg)](https://packagist.org/packages/beehexa/module-webhook)
[![License](https://img.shields.io/github/license/beehexacorp/magento2-webhook.svg)](LICENSE)

Push Magento 2 product, category, customer and order events to **any** webhook endpoint:
[HexaSync](https://www.beehexa.com/), Slack or your own receiver. Requests can be signed with HMAC-SHA256, the same
entity is published only once per request, and the endpoint and token can be set per website. Works standalone; no
HexaSync account required.

- **Website:** https://www.beehexa.com/
- **Docs:** https://www.beehexa.com/resources/open-source/magento2-webhook/

## Requirements

| | Supported |
|---|---|
| Magento | 2.3 / 2.4 (`magento/framework >= 102`) |
| PHP | 7.2 or later, 7.x or 8.x (`composer.json`: `~7.0 \|\| ~8.0 \|\| ~8.1`; `beehexa/webhook-php` needs 7.2+) |
| Depends on | [`beehexa/webhook-php`](https://packagist.org/packages/beehexa/webhook-php), [`beehexa/magento-base`](https://packagist.org/packages/beehexa/magento-base) (installed automatically) |

## Installation

```bash
composer require beehexa/module-webhook
php bin/magento module:enable Beehexa_Webhook
php bin/magento setup:upgrade
php bin/magento cache:flush
```

Installing from Packagist resolves `beehexa/webhook-php` and `beehexa/magento-base` automatically.

## Configuration

`Stores > Configuration > Beehexa > Beehexa Corp > Webhook Integration` (config path `beehexa/webhook/*`)

| Field | Description |
|---|---|
| `enable` | Enable/disable webhook integration (default `0`) |
| `endpoint_provider` | `default`, `hexasync` or `slack` (default `hexasync`) |
| `hook_endpoint` | Webhook endpoint URL |
| `api_token` | Secret used to sign requests (stored encrypted) |

Notes:
- `enable` is default-scope only; provider, endpoint and token can also be set per website.
- If `endpoint_provider` or `hook_endpoint` is not set, publishing fails and the error is written to the log; the
  Magento save itself is not interrupted.
- Logs: `var/log/beehexa_webhook.log`.

## Usage

### Events published

| Entity | Events |
|---|---|
| Product | save, delete |
| Category | save, delete |
| Customer | save, delete |
| Order | create / update |
| Invoice | save (see the note below) |

Outgoing payload key fields: `entity_type`, `entity_id`, `event_name` (`new`, `update`, `delete`).
Duplicate publishing within a request is prevented via `WebhookRegistry`; each entity type has its own duplicate key
(customers by email, products, orders and others as defined in `Model/Entity/*KeyStrategy.php`).

> **Known issue (invoices):** the invoice observer listens to `invoice_save_commit_after`, while Magento's invoice model
> dispatches `sales_order_invoice_save_commit_after` (event prefix `sales_order_invoice`). Invoice saves are therefore
> not expected to publish until the event name in `etc/events.xml` is fixed.

### Signature

When `api_token` is set, each request carries the header `X-Hook-Signature-256: sha256=<hex>`, an HMAC-SHA256 of the
JSON request body keyed with the token. Recompute it on your receiver to check that the request came from your store.

### Quick test

1. Set **Enable** to **Yes**, set provider, endpoint and token, then save and clear the cache.
2. Update a product or order to trigger publishing.
3. Check your receiver endpoint and `var/log/beehexa_webhook.log`.

## More from Beehexa

| Module | Purpose |
|---|---|
| [beehexa/magento-base](https://github.com/beehexacorp/magento-base) | Shared foundation (required) |
| [beehexa/webhook-php](https://github.com/beehexacorp/webhook-php) | PHP library that sends the webhook requests (required) |
| [beehexa/module-hexasync](https://github.com/beehexacorp/magento-hexasync) | Connect Magento 2 to the HexaSync platform |
| [beehexa/module-hexasync-metrics](https://github.com/beehexacorp/module-hexasync-metrics) | HexaSync health dashboard and reports |

Part of [Beehexa's open-source work](https://www.beehexa.com/resources/open-source/magento2-webhook/).

## About Beehexa

[Beehexa](https://www.beehexa.com/) builds HexaSync, an integration platform that keeps
e-commerce stores in sync with ERP, CRM, POS and accounting systems.

**[Company profile](https://www.beehexa.com/resources/slides/company-profile/)** · [Website](https://www.beehexa.com/) · support@beehexa.com

## License

[MIT](LICENSE)
