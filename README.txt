STALWART WEARLY STOR — WEBSITE UPLOAD GUIDE

PAGES
- index.html       Home
- about.html       About
- products.html    Product catalogue
- contact.html     Contact
- assets/          Stylesheets and JavaScript catalogue

CATALOGUE
- 100 products across 100 distinct categories.
- Product prices are not displayed.
- Each product has a WhatsApp enquiry link with its product name included.
- Product images load from a remote category/tag-based photo service using distinct image request IDs. They are not bundled as downloaded image files, and individual matches are not manually verified. Review and replace any mismatched photos with properly licensed product photos before launch.

CONTACT
Phone / WhatsApp: 03474230678
Email: faisalin696@gmail.com
Address: Okara, Punjab, Pakistan

PUBLISH
1. Extract this ZIP.
2. Open your hosting File Manager and enter public_html (or the domain document root).
3. Upload all four HTML files and the complete assets folder.
4. Keep assets beside the HTML files.
5. Visit your domain and test product enquiries and contact links.

Product prices are not displayed. Customers can enquire directly through WhatsApp.

IMPORTANT PHOTO NOTE: This package still uses remote category-matched photo sources. I could not download and individually verify a unique stock photograph for every product because internet access was unavailable in the build environment.

Catalogue update: 100 products across 100 distinct categories. Each product has its own locally stored generated product photo in assets/products/. Photos are AI-generated illustrative product images, not verified photographs of actual inventory. WhatsApp: 03474230678.

Latest update: product cards use locally stored, individually cropped product visuals prepared for sharper display. Product enquiry buttons say WHAT'S YOU WANT? and prefill the selected product name in WhatsApp. WhatsApp: 03474230678.


PRODUCT EDITOR
Open admin.html in your browser to edit product names and categories and choose replacement images from your device gallery or computer. Click Save changes. Product edits are stored in that browser on that device. Use Download product edits to export your changes.

IMPORTANT HOSTING NOTE
This is a static HTML website. Browser-only edits and gallery images are saved locally and are not automatically uploaded to your web hosting or visible to other visitors/devices. To publish edits for all visitors, the exported product edits must be incorporated into the site files and the updated site uploaded to hosting, or the site must be connected to a server/database-backed admin system.


MULTIPLE PRODUCT PHOTOS
Open admin.html, select a product, then choose multiple image files at once from your phone gallery or computer. Save changes. Visitors can tap the small thumbnails below each product photo to view the other pictures. Images are saved in this browser's local storage, so use the same browser/device to view edits or export product edits for backup.


CONTACT ENQUIRY FORM UPDATE
The Contact page now lets customers select one of the 100 catalogue products (or choose Other / General enquiry), view its category and any locally saved price, enter quantity and requirements, and send all details through WhatsApp. The product list reads from assets/products.js and browser-local product edits.


THEME OPTIONS
The header now includes a theme selector on every page and in admin.html. Choose Gold Luxe, Midnight, Emerald or Rose. The selection is saved in the current browser and is shared across the website pages opened in that browser.


PAYMENT METHODS
Checkout includes JazzCash, Easypaisa and Cash on Delivery. JazzCash and Easypaisa are manual transfers: the customer is asked to request the store account details on WhatsApp and send a transfer receipt for manual confirmation. No payment gateway or automatic transaction verification is connected. Cash on Delivery is paid to the delivery person at delivery.

DELIVERY CHARGES
- Checkout asks the customer for the one-way road distance from Okara in kilometres.
- Delivery is calculated at Rs. 179 for each started 10 km (for example, 1-10 km = Rs. 179; 11-20 km = Rs. 358).
- The estimated delivery charge and total are displayed in the cart and included in the WhatsApp order message. The customer-entered distance should be verified by the store before confirming the order.


AUTOMATIC DELIVERY DISTANCE
The cart now geocodes the entered Pakistan delivery address and calculates driving-road distance from Okara city centre using OpenStreetMap Nominatim and OSRM public services. Delivery is Rs. 179 per started 10 km. Internet access is required. If address lookup or routing is unavailable, the customer is asked to retry or contact the store; the site does not guess a delivery fee. The route is an estimate from Okara city centre and should be confirmed by the store.


DELIVERY CHARGE SETTINGS
Open admin.html, enter the fixed delivery charge in PKR under Delivery charge settings, and click Save delivery charge. This amount is automatically added to cart totals and WhatsApp orders. It does not calculate by distance. The default is Rs. 179. Settings are stored in the browser localStorage on that device/browser. For a live hosted store, use the same browser/device for Admin and customer testing, or implement a shared server/database setting for all visitors.

ADMIN LOGIN PROTECTION
The admin.html page now shows a login screen before the admin controls. Initial login details are:
- Username: admin
- Email: admin@stalwart.local
- Password: Stalwart@123
After logging in, use the Admin login details section inside the admin panel to change the username, email and password. Password must be at least 8 characters; leave the password fields blank to keep the existing password. Log out and use the new credentials on the next login. Credentials are saved in this browser on this device. IMPORTANT: because this is a static browser-only website, this login is a basic interface lock and is not server-side security; a technically skilled visitor can bypass it. For real protection on a public website, add server-side authentication and database storage.


CUSTOMER ACCOUNTS AND PROFILE UPDATE
- The public site now includes a Profile page for customer sign-up, login, profile details and order history.
- Customers must be logged in to submit an order. Orders are linked to their customer account.
- Admin navigation includes Customer Login Details, where accounts can be blocked or unblocked.
- The old Your Orders link has been removed from the public navigation; customers use Profile instead.
- IMPORTANT: this is a static browser-local implementation. Accounts, passwords, block status and orders are stored in localStorage on the current browser/device only. It is not secure server authentication and cannot synchronize between customer devices. Deploy a backend/shared database with server-side password hashing and authorization before using real customer credentials or production order management.

ADMIN PAGE PASSWORD UPDATE
- Admin Management now includes separate password controls for Product Management, Order Management, Customer Login Details, and Delivery Prices.
- Each page lock can be enabled or disabled independently.
- Each page password can be set or changed independently (minimum 8 characters).
- Admin Management itself remains protected by the main admin login so the owner can always manage page-password settings.
- These page locks are browser-side only and are stored in localStorage. They are not server-side authorization and must not be treated as protection for sensitive customer/order data. For production security, enforce permissions with server-side authentication and database access policies.
