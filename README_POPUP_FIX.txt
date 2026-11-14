NFC Customer Add-to-Cart Popup Fix

Fixed cart callback scope issue: Firebase module now passes count and product name explicitly to UI popup.
Add + -> confirmation modal -> Continue Shopping OR View Cart -> Checkout -> Order Confirmed.

Deploy from this folder:
firebase deploy --only hosting --project nfc-night-food-club

This updates hosted content used by Android WebView; if app caches old page, force stop and reopen it.
Admin panel remains in public/admin.
Test before accepting real orders.
