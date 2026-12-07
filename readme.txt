=== ZoneSift Shipping Audit ===
Contributors: soham2993
Tags: woocommerce, shipping zones, flat rate, shipping, troubleshooting
Requires at least: 6.5
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 0.1.0
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Audit WooCommerce shipping zones and flat-rate base prices in bulk to spot configuration mismatches.

== Description ==

Troubleshooting WooCommerce shipping zones or unexpected flat-rate shipping prices? ZoneSift Shipping Audit helps you inspect shipping configuration across multiple test destinations without creating orders or editing shipping settings.

**Experimental beta: use on a staging store first.**

= What you can check =

* Run up to 30 destination checks in one audit.
* Identify the WooCommerce shipping zone matched to each country, state or province, and postal code.
* Inspect enabled zone shipping methods and numeric core flat-rate base costs.
* Compare the matched zone ID and fixed base price with optional expected values.
* Flag configuration mismatches and destinations without an enabled non-pickup zone method.

= Who is it for? =

WooCommerce store administrators and developers checking shipping configuration before a store launch, after changing shipping zones, or while investigating an unexpected fixed flat-rate base price.

= Example =

If a destination is supposed to match zone 2 and a base cost of 12.50, enter:

CA,ON,M5V 2T6,2,12.50

Use your own test postal codes, expected zone IDs and base prices. Leave optional expectations blank but keep the commas.

= Privacy and scope =

No external service, account, payment, or telemetry is built into this plugin. It does not save entered scenarios, create orders, or change shipping settings.

This is configuration inspection, not checkout simulation. Shipping class charges, formulas, taxes, coupons, carrier APIs, custom checkout filters and actual availability are not tested. Third-party extensions can affect WooCommerce behavior. Use staging first.

== Installation ==

1. Install and activate WooCommerce on a staging WordPress installation.
2. In Plugins > Add New, search for ZoneSift Shipping Audit, or upload the plugin ZIP. Install and activate it.
3. Open WooCommerce > ZoneSift.
4. Enter up to 30 test destinations, one per line, with five comma-separated fields: country, state, postal code, expected zone ID, expected base price. Leave optional expectations blank but keep the commas.
5. Run the audit and review the results.

== Frequently Asked Questions ==

= Can this help troubleshoot WooCommerce shipping zones? =
Yes. It shows the matched shipping zone and enabled zone methods for entered test destinations. It can compare an expected zone ID with the actual match. It does not diagnose every checkout or shipping issue.

= Can I test multiple postal codes? =
Yes. Enter up to 30 destination rows per audit, using test postal codes rather than customer addresses.

= Does a match guarantee that a shopper can check out? =
No. It means the entered configuration expectations match. Verify real checkout separately.

= Are live carrier rates tested? =
No. Only numeric base costs of core flat-rate shipping methods are compared.

= Does ZoneSift change my shipping settings? =
No. It inspects configuration without changing shipping settings or creating orders.

== Screenshots ==

1. Mobile view of the ZoneSift dashboard and destination audit instructions.
2. Example audit results showing expected base price differences and a destination without an enabled zone method (cropped mobile view).
3. Invalid-input warnings for malformed rows and unknown country codes.
4. Destination audit form with example test postal codes.

== Changelog ==

= 0.1.0 =
Initial experimental configuration audit.
