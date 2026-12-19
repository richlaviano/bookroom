# Book Room — The church in Raleigh

A phone app (installable web app) for the church book room: scan a book's barcode
with the live camera to lend, return or sell it.

- `index.html` — the whole app (live scanner, catalog, lending, sales, QR labels)
- `config.js` — Firebase settings; leave `apiKey` empty for demo mode (one device only)
- `firestore.rules` — role-based access: owner/administrator, inventory manager, volunteer
- `SETUP-FIREBASE.md` — one-time Firebase setup steps
- `manifest.webmanifest`, `sw.js`, `icon*` — "Add to Home Screen" support

Scanning uses the browser's built-in BarcodeDetector where available (Android Chrome)
and ZXing everywhere else (iPhone Safari). New ISBNs are looked up on Open Library,
then Google Books. The camera only works over https, which GitHub Pages provides.

Sign-in is email + password (with email verification) or Google. The first verified
account to sign in becomes the owner. Administrators add users on the Admin page.

The database has two parts: **Raleigh inventory** (`books`) and the **LSM catalog**
(`catalog`, one item per LSM Cat. No., imported by an administrator from a spreadsheet
on the Inventory page). A Raleigh book is linked to a catalog item by its LSM number,
or else by its ISBN.

**Publications to be Ordered** (`orders`): when a search or scan finds nothing in Raleigh
inventory, the app offers to order it. Anyone can raise the number to order; only an
Administrator ticks Ordered; an Inventory Manager scans the barcode when it arrives, which
records the arrival date. If the catalog spreadsheet has a Price column, it is used as the
LSM price; otherwise Inventory Managers type the price on the order page.
