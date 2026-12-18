=== Helper for Cloudflare Web Analytics ===
Contributors:      lastsplash
Author:            Bob Matyas
Author URI:		   https://www.bobmatyas.com
Tags:              analytics, cloudflare, privacy, statistics, stats
Requires at Least: 7.0
Tested up to:      7.2
Stable tag:        1.0.6
Requires PHP:      8.2
License:           GPL-2.0-or-later
License URI:       https://www.gnu.org/licenses/gpl-2.0.html

Allows use of Cloudflare Web Analytics.

== Description ==

This plugin adds the Cloudflare Web Analytics tracking code to your WordPress site. It provides a field for you to enter your token and then takes care of loading the Cloudflare JavaScript.

Cloudflare Web Analytics offers privacy-focused analytics. From their site:

> Cloudflare Web Analytics does not use any client-side state, such as cookies or localStorage, to collect usage metrics. We also don’t “fingerprint” individuals via their IP address, User Agent string, or any other data for the purpose of displaying analytics.

Learn more on [their marketing page](https://www.cloudflare.com/web-analytics/) and in [the documentation](https://developers.cloudflare.com/analytics/web-analytics/).

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/` directory, or install the plugin through the WordPress plugins screen directly.
1. Activate the plugin through the 'Plugins' screen in WordPress
1. Navigate to "Settings > Helper for Cloudflare Web Analytics" and add your site's token.

== Changelog ==

= 1.0.6 =
* Tested up to WordPress 7.2.
* Remove "Tested up to" from the plugin header; it is now declared only in readme.txt.

= 1.0.4 =
* Tested up to WordPress 7.1.

= 1.0.3 =
- Confirm WordPress v7.0 compatibility
- Require WordPress v6.9 or later
- Fix code quality issues identified by Plugin Check
- Fix: Make strings translatable


= 1.0.2 =
- Confirm WordPress v6.9 compatibility

= 1.0.1 =
* Deploy from GitHub
* Test in v6.5.2

= 1.0 =
* Initial release
