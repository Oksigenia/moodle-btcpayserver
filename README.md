# BTCPay Server Payment Gateway for Moodle

This plugin integrates [BTCPay Server](https://btcpayserver.org/) with Moodle's Payment API so you can accept Bitcoin and Lightning payments for enrolments and other payable components.

## Requirements

Moodle 4.5 LTS to 5.3.

## Installation

1. Copy the plugin into your Moodle installation:
   - Clone this repository into `payment/gateway/btcpay/` (so that `version.php` is at `payment/gateway/btcpay/version.php`).
2. Go to **Site administration → Notifications**.
3. Click **Upgrade Moodle database now**.
4. The plugin will be installed.

## BTCPay Server setup

### Create an API key

1. Log in to your BTCPay Server instance.
2. Go to **Account → Manage Account → API Keys** (or **Store → Settings → Access token**).
3. Create a new API key with at least these permissions:
   - `btcpay.store.canviewinvoices`
   - `btcpay.store.cancreateinvoice`
4. Copy the API key (it is shown only once).

### Create a webhook

1. In BTCPay Server go to **Store Settings → Webhooks**.
2. Click **Create a new webhook**.
3. Set the URL to: `https://YOURMOODLE/payment/gateway/btcpay/webhook.php`
   - Replace `YOURMOODLE` with your Moodle site URL.
   - The URL must be publicly reachable over HTTPS.
4. If your Moodle is behind a firewall or NAT, ensure the webhook URL is reachable from the internet (e.g. use a reverse proxy or a tunnel such as ngrok or Cloudflare Tunnel).
5. Enable automatic redelivery and select **Send me everything**, or subscribe to these events:
   - Invoice created
   - Invoice received payment
   - Invoice payment settled
   - Invoice processing
   - Invoice settled
   - Invoice invalid
   - Invoice expired
   - Invoice paid after expiration
   - Invoice expired paid partial
6. Copy the **webhook secret** (shown only once).

## Moodle configuration

1. Go to **Site administration → Plugins → Enrolments → Payment gateways** (or **Site administration → Payment accounts**).
2. Create or edit a payment account.
3. Enable the **BTCPay Server** gateway and open its configuration.
4. Set:
   - **BTCPay Server Base URL**: Your BTCPay Server URL (e.g. `https://btcpay.example.com`). Must be HTTPS.
   - **Store ID**: From your BTCPay Server store settings.
   - **API Key**: The API key you created.
   - **Webhook Secret**: The webhook secret from the webhook you created.
   - **Fulfill Order Status**: **Settled** only. The plugin verifies the invoice through the API before granting access.
   - **Invoice Expiration (minutes)**: How long the invoice is valid (default 60).
5. Save changes.

## Testing

1. **Create a payable course**
   - Use "Enrolment on payment" (fee-based enrolment) and set a fee and currency that BTCPay supports (e.g. USD).
2. **Run through a payment**
   - Enrol as a student and choose the BTCPay Server payment method.
   - You should be redirected to BTCPay to pay (use a testnet if available).
3. **Complete payment**
   - After paying, the webhook will be called by BTCPay. Moodle will then deliver the order (e.g. enrol the user).
4. **Check logs**
   - Go to **Site administration → Reports → Logs** and filter by payment or BTCPay if your plugin logs there.

## Troubleshooting

- **Webhook not reachable**
  Ensure the webhook URL is publicly accessible (HTTPS). Test with a browser or `curl`. If Moodle is internal-only, use a tunnel or reverse proxy so BTCPay can reach the URL. Check BTCPay’s webhook delivery logs.

- **Invalid webhook signature**
  Ensure the webhook secret in Moodle exactly matches the one in BTCPay (no extra spaces, same case). The header used is `BTCPAY-SIG` (case-insensitive).

- **Invoice never settles**
  In BTCPay, check the invoice status. Confirm the payment was completed (e.g. on-chain or Lightning). Ensure the store’s payment methods and currency match what you use in Moodle.

- **Order not delivered**
  Check that the webhook is being called and that Moodle’s payment/log reports show no errors. Ensure the payable component (e.g. enrol_fee) implements the payment callback correctly. The transaction record should have `delivered = 1` after a successful delivery.

- **Currency or amount mismatch**
  Use the same currency in Moodle as in your BTCPay store (e.g. USD). Check amount format (decimal separator, precision).

## Security

- The webhook endpoint is public (no login) but **must** verify the `BTCPAY-SIG` HMAC-SHA256 signature using the configured webhook secret. Invalid requests receive 403.
- Fulfilment is driven only by verified webhooks; the user return page does not trigger delivery.
- API key and webhook secret are stored per gateway instance and should be kept confidential.

## License

Copyright (C) 2026 Librería de Satoshi and contributors.

This plugin is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).

Contributions are accepted under the same license. `db/install.php` is based on Moodle's PayPal gateway installer, copyright 2020 Marina Glancy.

The BTCPay Server name and logo belong to the BTCPay Server project and are used only to identify the payment service.

## Repository layout

The repository root is the Moodle plugin directory. It can be checked out directly at `payment/gateway/btcpay` (or `public/payment/gateway/btcpay` in Moodle 5.1), including as a Git submodule.

For the local Docker environment, see [development setup](docs/development-setup.md) and [development configuration](docs/development.md). `PLUGIN_PATH` in `env` is the destination within Moodle; the source is this repository root. Existing development checkouts should rerun `make bootstrap` after updating to this layout.

## Security update 1.0.1

Automatic delivery now requires an authenticated `InvoiceSettled` event and an invoice API response with `status=Settled` and `additionalStatus=None` or `PaidOver`. Payment-level events never grant access. Existing `Processing` delivery settings are no longer honored.

Ensure the API key has `btcpay.store.canviewinvoices`, and enable automatic webhook redelivery. Subscribe to `InvoiceReceivedPayment`, `InvoicePaymentSettled`, `InvoicePaidAfterExpiration` and `InvoiceExpiredPaidPartial` as well as the invoice lifecycle events, or use "Send me everything". Temporary API or delivery failures return HTTP 503 for retry.

Payment and payment-exception events fetch the invoice to identify `PaidPartial` and `PaidLate`. These payments are marked `Review`, without delivery, with a server-log entry and a support message on the return page. An ineligible invoice received through `InvoiceSettled` is also marked `Review`. Administrators reconcile these payments in BTCPay; this update does not add an administrator review screen or send notifications. A partial payment that is subsequently completed can still deliver automatically when a fresh `InvoiceSettled` event passes verification. Delayed lifecycle events cannot clear a review decision.

Review historical delivered transactions against BTCPay invoices: the old local `Settled` value does not prove full payment. This update does not revoke existing enrolments.

## Security update 1.0.2

Every request to BTCPay Server verifies the TLS certificate and redirects are not followed, so the base URL must be the final address of the server. If your server uses a private certificate authority or a self-signed certificate, add it to the operating system's certificate store (for example with `update-ca-certificates` on Debian or Ubuntu) and restart PHP. Alternatively, save a PEM bundle as `moodleorgca.crt` in the Moodle data directory. That file replaces the CA list for the whole site, so it must include the public authorities too. Without a trusted certificate, invoices cannot be created or verified.

A settled invoice whose amount or currency differs from the Moodle payment is marked `Review` and does not grant access.

The response to a webhook without a valid signature does not reveal whether the invoice exists. A webhook for a Moodle invoice must be signed with the secret of the payment account currently assigned to the item. The return page shows the actual payment status. Payments whose amount is zero are rejected.

Moodle 4.0 to 4.4 are no longer supported and do not receive this fix. If the network between Moodle and BTCPay Server was not trusted, replace the API key after updating.

## Automated regression tests

After initializing Moodle's PHPUnit environment, run from the Moodle root:

```sh
php vendor/bin/phpunit --test-suffix _test.php public/payment/gateway/btcpay/tests
php vendor/bin/phpunit --testsuite core_payment_testsuite,enrol_fee_testsuite
```

For Moodle installations without a `public/` directory, omit that path prefix. The plugin tests check actual course enrolment and delivery records, mocking only BTCPay's HTTP responses. They cover partial, late, expired, unconfirmed, overpaid, malformed and mismatched invoices, stale events, verification failures and retries, duplicate delivery, and legacy Processing configuration.
