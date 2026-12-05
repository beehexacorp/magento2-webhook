# Beehexa Webhook — Magento 2 module

[![Latest Stable Version](https://img.shields.io/packagist/v/beehexacorp/module-webhook.svg)](https://packagist.org/packages/beehexacorp/module-webhook)
[![Total Downloads](https://img.shields.io/packagist/dt/beehexacorp/module-webhook.svg)](https://packagist.org/packages/beehexacorp/module-webhook)
[![PHP Version](https://img.shields.io/packagist/php-v/beehexacorp/module-webhook.svg)](https://packagist.org/packages/beehexacorp/module-webhook)
[![License](https://img.shields.io/packagist/l/beehexacorp/module-webhook.svg)](https://github.com/beehexacorp/magento2-webhook/blob/master/LICENSE)

Push Magento 2 events to **any** external webhook endpoint — [HexaSync](https://www.beehexa.com/), Slack, or your own
receiver. Signed payloads, duplicate-safe publishing, and per-website configuration. Works standalone; no HexaSync
account required.

- **Website:** https://www.beehexa.com/
- **Docs:** https://www.beehexa.com/resources/open-source/magento2-webhook/

## Requirements

| | Supported |
|---|---|
| Magento | 2.3 / 2.4 (`magento/framework >= 102`) |
| PHP | 7.0, 8.0, 8.1 |
| Depends on | [`beehexa/webhook-php`](https://packagist.org/packages/beehexa/webhook-php), [`beehexacorp/magento-base`](https://packagist.org/packages/beehexacorp/magento-base) (installed automatically) |

## Events published

| Entity | Events |
|---|---|
| Product | save, delete |
| Category | save, delete |
| Customer | save, delete |
| Order | create / update |
| Invoice | save |

Outgoing payload key fields: `entity_type`, `entity_id`, `event_name` (`new`, `update`, `delete`).
Duplicate publishing within a request is prevented via `WebhookRegistry` (customer keyed by email; others by entity ID).

## Installation

```bash
composer require beehexacorp/module-webhook
php bin/magento module:enable Beehexa_Webhook
php bin/magento setup:upgrade
php bin/magento cache:flush
```

Installing from Packagist resolves `beehexa/webhook-php` and `beehexacorp/magento-base` automatically.

## Configuration

`Stores > Configuration > Beehexa > Webhook Integration` (root config path `beehexa/webhook/*`)

| Field | Description |
|---|---|
| `enable` | Enable/disable webhook integration (default `0`) |
| `endpoint_provider` | `default`, `hexasync` or `slack` (default `hexasync`) |
| `hook_endpoint` | Webhook endpoint URL |
| `api_token` | Token/secret used to sign requests (encrypted) |

Notes:
- If `endpoint_provider` or `hook_endpoint` is not set, publishing throws an exception.
- Logs: `var/log/beehexa_webhook.log`.
- `enable` is default-scope only; endpoint/token support website scope.

## Quick test

1. Enable the module and set provider + endpoint + token, then save and clear cache.
2. Update a product or order to trigger publishing.
3. Check your receiver endpoint and `var/log/beehexa_webhook.log`.

## More from Beehexa

| Module | Purpose |
|---|---|
| [beehexacorp/magento-base](https://github.com/beehexacorp/magento-base) | Shared foundation (required) |
| [beehexacorp/module-hexasync](https://github.com/beehexacorp/magento-hexasync) | Connect Magento 2 to the HexaSync platform |
| [beehexacorp/module-hexasync-metrics](https://github.com/beehexacorp/module-hexasync-metrics) | HexaSync health dashboard and reports |

Part of [Beehexa's open-source work](https://www.beehexa.com/resources/open-source/magento2-webhook/).

## License

OSL-3.0 / AFL-3.0
