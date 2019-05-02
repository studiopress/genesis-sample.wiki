Miscellaneous notes on developing AMP for child themes.

1. The WP AMP plugin stores data about images and more as transients. If you've made a change to your content and don't see it reflected in the AMP version of the site immediately, try clearing your transients. (`wp transient delete --all` or https://wordpress.org/plugins/transients-manager/)

2. When developing locally: if you see no validation warnings at all, and image sizes appear incorrect, it may be that PHP can't make requests to your local site due to a certificate error or DNS issue. You can try: adding 127.0.0.1 as the first resolver in your network settings (Mac), and disabling https for your local site. 

3. Testing AMP locally does not require HTTPS.

4. If the layout appears broken, try disabling the admin bar via the AMP plugin settings. Also disable plugins that output additional UI on the front end, such as Query Monitor.