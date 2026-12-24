=== Pronamic Pay with Rabo Smart Pay for WooCommerce ===
Contributors: pronamic
Tags: pronamic, pay, rabobank, woo, woocommerce
Requires at least: 5.9
Tested up to: 7.2
Requires PHP: 8.3
Stable tag: 1.9.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Connect Rabo Smart Pay to WooCommerce with Pronamic Pay. This free plugin is all that you need to start selling with WooCommerce.

== Description ==

[Pronamic Pay](https://www.pronamicpay.com/) · [Pronamic](https://www.pronamic.eu/) · [GitHub](https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce)

Connect Rabo Smart Pay to WooCommerce with Pronamic Pay. This free plugin is all that you need to start selling with WooCommerce. After onboarding with Rabo Smart Pay you can integrate all major payment methods in WooCommerce. Simply activate the desired payment methods and you can add them to your checkout.

https://youtu.be/KCsrFRRJT9U

### Features

This plugin is developed from the idea that online payments should be easy. Some of the features:

- Easy install
- Support for most major payment methods
- Payment status pages
- Automatic payment status updates via Rabo Smart Pay webhooks and the WordPress REST API
- High quality support
- Built by Pronamic

### External services

This plugin uses a number of external services to initiate payments. These are documented below with a link to the service's Terms of Use.

#### Rabo Smart Pay API

This plugin provides the link between the shop plugin WooCommerce and Rabo Smart Pay. To communicate with Rabo Smart Pay, this plugin connects to the Rabo Smart Pay API via [https://betalen.rabobank.nl/omnikassa-api/](https://betalen.rabobank.nl/omnikassa-api/) (production) or [https://betalen.rabobank.nl/omnikassa-api-sandbox/](https://betalen.rabobank.nl/omnikassa-api-sandbox/) (sandbox). The documentation for the Rabo Smart Pay API can be found at [https://developer.rabobank.nl/rabo-smart-pay-online-payment-api](https://developer.rabobank.nl/rabo-smart-pay-online-payment-api), Rabobank's privacy statement can be found at [https://www.rabobank.com/privacy](https://www.rabobank.com/privacy). From your WordPress website, customer and payment data can be passed on to Rabo Smart Pay for setting up and processing payments.

### Pronamic Pay Premium

With a Pronamic Pay Premium license, you get access to exceptional support and a range of exclusive benefits that take your payment experience to the next level.

#### Premium support

- **Fast and expert help** from our team of specialists.
- **Priority treatment** for your support tickets.

#### Premium add-ons

- **Pronamic Pay Fundraising Add-On**
  Easily create online fundraising and crowdfunding campaigns.
- **Pronamic Pay Notification Add-On**
  Set up extensive notifications for payers and administrators.
- **Pronamic Pay WP All Export Add-On**
  Export all your payment data with a few clicks.

And much more!

Discover all the benefits of Pronamic Pay Premium at [https://www.pronamicpay.com/](https://www.pronamicpay.com/).

**Upgrade to Pronamic Pay Premium now and take advantage of all the benefits!**

== Installation ==

1. To install this plugin you can follow the WordPress documentation section "[Installing Plugins](https://wordpress.org/documentation/article/manage-plugins/#installing-plugins-1)".

== Screenshots ==

1. Payment Gateway Configurations
2. Edit Payment Gateway Configuration

== Changelog ==

<!-- Start changelog -->

### [Unreleased]

### [1.9.2] - 2026-12-23

#### Changed

- Updated the PayPal and Triodos Bank logos to their new branding.
- The plugin package is considerably smaller, because the Triodos Bank card background no longer contains a 2.2 MB image.

#### Composer

- Changed `wp-pay/core` from `v4.35.0` to `v4.37.1`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.37.1
- Changed `pronamic/wp-pay-logos` from `v2.3.2` to `v2.3.4`.
	Release notes: https://github.com/pronamic/wp-pay-logos/releases/tag/v2.3.4

Full set of changes: [`1.9.1...1.9.2`][1.9.2]

[1.9.2]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.9.1...v1.9.2

### [1.9.1] - 2026-11-24

#### Fixed

- Rabo Smart Pay: error messages now include the `errorMessage` when the response also has a `consumerMessage`, for example for error code 9999 ("Please contact Rabo Smart Pay support team and provide the errorMessage").
- Rabo Smart Pay: the return URL handler now only updates the payment status and adds a payment note when the signature is valid and the `order_id` parameter matches the merchant order ID of the payment. ([pronamic/wp-pronamic-pay-rabo-smart-pay#57](https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/issues/57))

#### Composer

- Changed `wp-pay-gateways/omnikassa-2` from `v5.0.1` to `v5.0.2`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/releases/tag/v5.0.2

Full set of changes: [`1.9.0...1.9.1`][1.9.1]

[1.9.1]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.9.0...v1.9.1

### [1.9.0] - 2026-11-17

#### Changed

- WooCommerce: renewal orders that are collected via direct debit now show "Direct Debit" as payment method title instead of the title of the subscription payment method, for example "iDEAL". ([pronamic/pronamic-pay#126](https://github.com/pronamic/pronamic-pay/issues/126))
- WooCommerce: subscriptions with automatic renewals via iDEAL or Bancontact now show "Direct Debit" as payment method to customers. ([pronamic/pronamic-pay#126](https://github.com/pronamic/pronamic-pay/issues/126))

#### Composer

- Changed `wp-pay-extensions/woocommerce` from `v4.16.0` to `v4.17.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.17.0

Full set of changes: [`1.8.1...1.9.0`][1.9.0]

[1.9.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.8.1...v1.9.0

### [1.8.1] - 2026-11-11

#### Fixed

- Rabo Smart Pay: fixed refunds failing with "Object does not have `refundTransactionId` property." after Rabo Smart Pay created the refund. The refund status is now stored as `rabo_smart_pay_refund_status` refund meta.
- Rabo Smart Pay: fixed processing order results with a transaction without the optional `confirmedAmount` property.

#### Composer

- Changed `wp-pay-gateways/omnikassa-2` from `v5.0.0` to `v5.0.1`. Fixed refunds and order results with missing optional response properties.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/releases/tag/v5.0.1

Full set of changes: [`1.8.0...1.8.1`][1.8.1]

[1.8.1]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.8.0...v1.8.1

### [1.8.0] - 2026-11-04

#### Added

- WooCommerce: subscription (renewal) payments use the period stored by the "Pronamic period information for WooCommerce Subscriptions" plugin.
- WooCommerce: added "Change Payment Method Description" and "Change Payment Method Amount" settings to gateways with recurring support.
- Rabo Smart Pay: the customer's full name is sent in the order announcement, so the Rabo Smart Pay dashboard shows the customer name.
- Rabo Smart Pay: added an optional "Bank statement reference" gateway setting (supports `{order_id}` and `{payment_id}`, max. 24 alphanumeric characters).

#### Changed

- Rabo Smart Pay: switched to the new API domains `https://api.pay.rabobank.nl/` (production) and `https://api.pay-sandbox.rabobank.nl/` (sandbox). Firewalls that only allow outgoing requests to `betalen.rabobank.nl` must be updated.

#### Fixed

- WooCommerce: a subscription renewal payment that cannot be started no longer causes an admin error notice and a failed scheduled action.
- WooCommerce: fixed the missing default gateway title when the gateway settings have not been saved yet.
- WooCommerce: fixed a PHP warning for unknown country codes in billing and shipping addresses.
- Rabo Smart Pay: fixed refunds failing with `404 Not Found` when the access token was missing or expired. The access token is now refreshed before every request.
- Rabo Smart Pay: the refund `Request-ID` header is now a unique UUID per refund, so refunds are no longer at risk of being treated as duplicates.

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.23` to `v6.0.3`. Jetpack Autoloader 6 only raises its minimum PHP version to 7.4. Version 6.0.3 hardens path handling.
	Release notes: https://github.com/Automattic/jetpack-autoloader/blob/v6.0.3/CHANGELOG.md
- Changed `justinrainbow/json-schema` from `5.3.4` to `6.14.0`. New major version of the JSON Schema validator, now required by the Mollie, PayPal and Rabo Smart Pay gateways. An unresolvable `$ref` now throws instead of passing silently.
	Release notes: https://github.com/jsonrainbow/json-schema/releases/tag/6.0.0
	Release notes: https://github.com/jsonrainbow/json-schema/releases/tag/6.14.0
- Added `marc-mabe/php-enum` `v4.7.2`. New dependency of `justinrainbow/json-schema` 6.
	Release notes: https://github.com/marc-mabe/php-enum/releases/tag/v4.7.2
- Changed `wp-pay-extensions/woocommerce` from `v4.15.0` to `v4.16.0`. Allowed Jetpack Autoloader 6.x, added Pronamic period information support and change payment method settings, fixed failing renewal actions and the default gateway title, raised the minimum PHP version to 8.3.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.15.1
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.16.0
- Changed `wp-pay-gateways/omnikassa-2` from `v4.10.0` to `v5.0.0`. Allowed Jetpack Autoloader 6.x and now requires `justinrainbow/json-schema` `^6.14`. New major version 5: new Rabo Smart Pay API domains, refund fixes, customer full name and bank statement reference, minimum PHP version 8.3 and text domain `pronamic-pay-rabo-smart-pay` (replaced with `pronamic-pay-with-rabo-smart-pay-for-woocommerce` during the build).
	Release notes: https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/releases/tag/v4.11.0
	Release notes: https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/releases/tag/v5.0.0

Full set of changes: [`1.7.1...1.8.0`][1.8.0]

[1.8.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.7.1...v1.8.0

### [1.7.1] - 2026-11-02

#### Changed

- Simplified the build process of the plugin release package; there are no functional changes in the plugin itself.
- Updated development tools (`@wordpress/env` 12, `@wordpress/scripts` 37 and Composer development dependencies).

Full set of changes: [`1.7.0...1.7.1`][1.7.1]

[1.7.1]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.7.0...v1.7.1

### [1.7.0] - 2026-09-28

#### Changed

- The plugin now requires PHP 8.3 or higher.
- Subscription renewal reminders are now sent 14 days before the renewal date instead of 1 week.
- Improved reliability of scheduled background tasks (Action Scheduler).

#### Fixed

- Fixed a currency mismatch error when calculating payment totals in a currency other than EUR.

#### Composer

- Changed `php` from `>=8.2` to `>=8.3`.
- Changed `automattic/jetpack-autoloader` from `v5.0.21` to `v5.0.23`.
	5.0.22 started honoring the root package's `exclude-from-classmap` setting; 5.0.23 reverted this again.
	Changelog: https://github.com/Automattic/jetpack-autoloader/blob/v5.0.23/CHANGELOG.md
- Changed `pronamic/wp-money` from `2.4.5` to `2.5.0`.
	Adds an optional currency argument to `Parser::parse()`, allowing amounts to be parsed in currencies other than EUR.
	Release notes: https://github.com/pronamic/wp-money/releases/tag/v2.5.0
- Changed `woocommerce/action-scheduler` from `4.0.0` to `4.2.0`.
	Fixes a lock that could get permanently stuck, enforces unique action inserts atomically, reduces SQL queries on the admin page and adds protection against object-injection attacks in stored schedule data.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/4.1.0, https://github.com/woocommerce/action-scheduler/releases/tag/4.2.0
- Changed `wp-pay/core` from `v4.34.0` to `v4.35.0`.
	Changes the default subscription renewal pre-notification period to 14 days, fixes a currency mismatch exception for non-EUR payment lines and fixes errors for payments or subscriptions whose post no longer exists.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.35.0

Full set of changes: [`1.6.0...1.7.0`][1.7.0]

[1.7.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.6.0...v1.7.0

### [1.6.0] - 2026-08-03

#### Added

- Added Pronamic Pay default payment methods, including online banking payment methods for the Czech Republic and Slovakia.

#### Composer

- Added `pronamic/pronamic-pay-default-payment-methods` version `v1.1.0`.
	Provides default payment method definitions, adding online banking payment methods for CZ and SK.
	Release notes: https://github.com/pronamic/pronamic-pay-default-payment-methods/releases/tag/v1.1.0
- Changed `automattic/jetpack-autoloader` from `v5.0.16` to `v5.0.21`.
	Maintenance release with changelog and readme updates.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.21
- Changed `justinrainbow/json-schema` from `5.3.3` to `5.3.4`.
	Restores history lost in 5.3.3.
	Release notes: https://github.com/jsonrainbow/json-schema/releases/tag/5.3.4
- Changed `pronamic/wp-money` from `v2.4.4` to `2.4.5`.
	Throws a `CurrencyMismatchException` when adding or subtracting money with different currencies.
	Release notes: https://github.com/pronamic/wp-money/releases/tag/v2.4.5
- Changed `woocommerce/action-scheduler` from `3.9.3` to `4.0.0`.
	Major release with breaking changes to unique action scheduling and automatic purging of failed actions.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/4.0.0
- Changed `wp-pay-extensions/woocommerce` from `v4.14.1` to `v4.15.0`.
	Allows `woocommerce/action-scheduler` `^4.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.15.0
- Changed `wp-pay/core` from `v4.32.0` to `v4.34.0`.
	Allows `woocommerce/action-scheduler` `^4.0` and syncs the refunded amount currency with the total amount when the refunded amount is zero.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.34.0

Full set of changes: [`1.5.0...1.6.0`][1.6.0]

[1.6.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.5.0...v1.6.0

### [1.5.0] - 2026-04-02

#### Changed

- Maintenance release with updated payment stack dependencies.

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.15` to `v5.0.16`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.16
- Changed `wp-pay-extensions/woocommerce` from `v4.14.0` to `v4.14.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.14.1
- Changed `wp-pay/core` from `v4.29.0` to `v4.32.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.32.0

Full set of changes: [`1.4.0...1.5.0`][1.5.0]

[1.5.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.4.0...v1.5.0

### [1.4.0] - 2026-01-05

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.13` to `v5.0.15`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.15
- Changed `wp-pay-extensions/woocommerce` from `v4.13.0` to `v4.14.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.14.0
- Changed `wp-pay-gateways/omnikassa-2` from `v4.9.2` to `v4.10.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/releases/tag/v4.10.0
- Changed `wp-pay/core` from `v4.28.0` to `v4.29.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.29.0

Full set of changes: [`1.3.3...1.4.0`][1.4.0]

[1.4.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.3.3...v1.4.0

### [1.3.3] - 2025-11-17

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.12` to `v5.0.13`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.13
- Changed `wp-pay/core` from `v4.27.1` to `v4.28.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.28.0

Full set of changes: [`1.3.2...1.3.3`][1.3.3]

[1.3.3]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.3.2...v1.3.3

### [1.3.2] - 2025-11-11

#### Composer

- Changed `automattic/jetpack-autoloader` from `v5.0.10` to `v5.0.12`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.12
- Changed `wp-pay-gateways/omnikassa-2` from `v4.9.1` to `v4.9.2`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/releases/tag/v4.9.2

Full set of changes: [`1.3.1...1.3.2`][1.3.2]

[1.3.2]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.3.1...v1.3.2

### [1.3.1] - 2025-09-17

#### Removed

- Removed "VIES VAT number validation", no longer used ([061414d](https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/commit/061414ddee01e46d21136141598032216f8cbae7))

#### Changed

- Changed `automattic/jetpack-autoloader` from `v5.0.9` to `v5.0.10`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.10
- Changed `wp-pay/core` from `v4.27.0` to `v4.27.1`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.27.1

Full set of changes: [`1.3.0...1.3.1`][1.3.1]

[1.3.1]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.3.0...v1.3.1

### [1.3.0] - 2025-08-22

#### Composer

- Changed `php` from `>=8.1` to `>=8.2`.
- Changed `automattic/jetpack-autoloader` from `v5.0.7` to `v5.0.9`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.9
- Changed `woocommerce/action-scheduler` from `3.9.2` to `3.9.3`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.9.3
- Changed `wp-pay-extensions/woocommerce` from `v4.12.1` to `v4.13.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.13.0
- Changed `wp-pay/core` from `v4.26.0` to `v4.27.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.27.0

Full set of changes: [`1.2.0...1.3.0`][1.3.0]

[1.3.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.2.0...v1.3.0

### [1.2.0] - 2025-06-19

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.1.3` to `v5.0.7`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v5.0.7
- Changed `composer/installers` from `v2.3.0` to `v2.3.0`.
	Release notes: https://github.com/composer/installers/releases/tag/v2.3.0
- Changed `woocommerce/action-scheduler` from `3.9.2` to `3.9.2`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.9.2
- Changed `wp-pay-extensions/woocommerce` from `v4.11.0` to `v4.12.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.12.1
- Changed `wp-pay-gateways/omnikassa-2` from `v4.9.0` to `v4.9.1`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/releases/tag/v4.9.1
- Changed `wp-pay/core` from `v4.25.0` to `v4.26.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.26.0

Full set of changes: [`1.1.0...1.2.0`][1.2.0]

[1.2.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.1.0...v1.2.0

### [1.1.0] - 2025-02-25

#### Commits

- Removed iDEAL issuer selection for Rabo Smart Pay. ([9916e49](https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/commit/9916e49529d25cb61e3a669c5774acb8a9d62b1c))
- Tested up to WordPress version 6.7. ([fe42ba1](https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/commit/fe42ba15ea5126d06923080ea9033328f5d9d97d))

#### Composer

- Changed `automattic/jetpack-autoloader` from `v3.0.8` to `v3.1.3`.
	Release notes: https://github.com/Automattic/jetpack-autoloader/releases/tag/v3.1.3
- Changed `composer/installers` from `v2.2.0` to `v2.3.0`.
	Release notes: https://github.com/composer/installers/releases/tag/v2.3.0
- Changed `woocommerce/action-scheduler` from `3.8.0` to `3.9.2`.
	Release notes: https://github.com/woocommerce/action-scheduler/releases/tag/3.9.2
- Changed `wp-pay-extensions/woocommerce` from `dev-main` to `v4.11.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-woocommerce/releases/tag/v4.11.0
- Changed `wp-pay-gateways/omnikassa-2` from `dev-main` to `v4.9.0`.
	Release notes: https://github.com/pronamic/wp-pronamic-pay-rabo-smart-pay/releases/tag/v4.9.0
- Changed `wp-pay/core` from `dev-main` to `v4.25.0`.
	Release notes: https://github.com/pronamic/wp-pay-core/releases/tag/v4.25.0

Full set of changes: [`1.0.0...1.1.0`][1.1.0]

[1.1.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/compare/v1.0.0...v1.1.0

### [1.0.0] - 2023-06-06

- First release.

[1.0.0]: https://github.com/pronamic/pronamic-pay-with-rabo-smart-pay-for-woocommerce/releases/tag/v1.0.0

<!-- End changelog -->

== Links ==

- [Pronamic Pay with Rabo Smart Pay for WooCommerce](https://www.pronamicpay.com/connections/rabo-smart-pay-for-woocommerce/)
- [Pronamic Pay manuals for Rabo Smart Pay](https://www.pronamicpay.com/manual-category/rabo-smart-pay/)
- [Pronamic](https://www.pronamic.eu/)
