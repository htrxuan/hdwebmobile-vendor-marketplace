=== HDWebmobile Vendor Marketplace ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: multivendor, marketplace, vendor, commission, multi vendor
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Turn your store into a multi-vendor marketplace where each vendor manages only their own products, orders and earnings, with admin-approved payouts.

== Description ==

HDWebmobile Vendor Marketplace lets independent sellers apply, get approved, and sell their own products through your WooCommerce store. Each vendor gets a dashboard to manage their products, see their own order items, track their earnings, and request a withdrawal -- all scoped strictly to their own account.

= Key Features =
* Front-end "Become a Vendor" application form; admin approval is the only way to actually grant vendor access
* Approved vendors get their own product-management screens (using WooCommerce's own Products screen, automatically scoped to their own listings)
* A per-vendor commission rate, set once by the store admin
* Automatic per-line-item earnings split the moment an order is marked Completed
* A vendor dashboard: earnings balance, recent earnings, order items, and a "Request Withdrawal" button
* A public storefront view per vendor, reusing your theme's own Shop page layout
* A "Sold by" line on product pages linking to that vendor's storefront

= Technical & Security Highlights =
* **Vendors manage only their own products,** using WordPress's built-in product permissions.
* **Vendors never change order statuses.** They can only mark their own line items as shipped.
* **Withdrawals calculated on your server** from the vendor's available earnings. Vendors never enter an amount.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* No built-in payment gateway integration for payouts -- withdrawal requests are approved and marked paid manually by the store admin; actually transferring funds is outside this plugin's scope
* One flat commission rate for the whole marketplace -- no per-vendor or per-category rates in this version
* No vendor-to-vendor messaging or vendor-branded email templates in this version

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-vendor-marketplace/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-vendor-marketplace/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-vendor-marketplace` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Set your commission rate under WooCommerce > HDWebmobile > Vendor Marketplace.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Vendors work from My Account and shoppers check out the normal way, so it works with either Checkout.

= Will it work with my theme? =
It uses WooCommerce's My Account area and order emails, which every WooCommerce-compatible theme supports, classic or block.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. A customer applies to become a vendor =
Logged-in customers see a "Sell on our marketplace" form on their My Account dashboard.

= 2. You approve the application =
Under WooCommerce > HDWebmobile > Vendor Marketplace, approve or reject pending applications. Approving grants the Vendor role.

= 3. The vendor manages their store =
Approved vendors get a "Vendor Dashboard" menu in wp-admin: add products, see their own order items, mark items shipped, and track earnings.

= 4. Earnings and withdrawals =
When an order is completed, each vendor's share of their line items is calculated automatically. Vendors can request a withdrawal for their full available balance; you approve and mark it paid from the same hub tab.

== Screenshots ==

1. The "Become a Vendor" application form on My Account.
2. A vendor's dashboard: earnings, order items, and product management links.
3. The Vendor Applications and Withdrawal Requests queues under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: vendor applications, product ownership enforced by WordPress core's own capability system, per-line-item order status, automatic earnings splitting, server-computed withdrawal requests, per-vendor storefront pages.
