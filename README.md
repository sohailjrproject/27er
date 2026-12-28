# 27ER by sohail jr*

Premium heavyweight clothing storefront, hosted on GitHub Pages.

- Live: https://sohailjrproject.github.io/27er/
- `index.html` is a faithful single-file export of the 27ER Muse site: the
  same built interface, Liquid Glass styling, product photos, logo, catalog,
  prices, search, quick view, and bag.
- Checkout is in-site: name/email/address form in the bag saves an order
  to Firestore `orders` as `pending_payment` with a confirmation + order
  id. Payment is not connected yet (needs Stripe) — nothing is charged
  and the copy says so. No external store redirect anywhere.
- GitHub Pages has no server, so drop-list signup cannot collect emails on
  this public copy yet; the form says so instead of pretending to save them.
- **Find My Size:** in every product quick view — height, weight, body
  shape and fit preference show how every size sits (tight → oversized,
  with length notes), one tap selects a size, and the profile is
  remembered on the device (`27er-size-profile`) and in the signed-in
  customer's Firestore profile (`users/{uid}.sizeProfile`), so the next
  product opens with their best size already picked. It is an estimate
  from height/weight and the UI says so; "Forget my measurements" clears
  it everywhere.

## Accounts + admin (Firebase)

- **Customers:** "Continue with Google" (Firebase Auth). Wishlist hearts and
  the bag save to Firestore `users/{uid}` and follow the customer across
  devices. Signed-out visitors keep a wishlist/bag on their own device.
- **Admin:** signing in as buss27er@gmail.com unlocks the Admin panel
  (account drawer or menu): Products tab (add / edit / delete — name,
  price, colors, sizes, section, real https photo URL) and Orders tab
  (every checkout order + status updates). Products live ONLY in
  Firestore `products` — there is no built-in/placeholder catalog, so
  the shop shows "Drop coming soon" until the first real product is
  added and a deleted product stays deleted.
- Firebase project: `er-da641` (Spark/free). The web config in the page is
  public by design; access is controlled by the security rules below.

### Firestore rules (published)

These rules are already published in the Firebase console (project
`er-da641`) and kept here in `firestore.rules` for reference. They add
the `orders` collection (anyone can create a pending_payment order;
only the owner can list/update).

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isAdmin() {
      return request.auth != null
        && request.auth.token.email == 'buss27er@gmail.com'
        && request.auth.token.email_verified == true;
    }
    // Anyone can browse the catalog; only the owner can change it.
    match /products/{productId} {
      allow read: if true;
      allow write: if isAdmin();
    }
    // Each customer can only read/write their own wishlist + saved bag.
    match /users/{uid} {
      allow read, write: if request.auth != null
        && request.auth.uid == uid;
    }
    // Checkout orders. Anyone (guest or signed in) can place one, but it
    // must start as pending_payment and carry the signed-in uid (or null
    // for guests). Only the owner can list/update orders; a signed-in
    // customer can read their own.
    match /orders/{orderId} {
      allow create: if request.resource.data.status == 'pending_payment'
        && request.resource.data.total is number
        && request.resource.data.total >= 0
        && request.resource.data.items is list
        && request.resource.data.items.size() > 0
        && request.resource.data.customer is map
        && (
          (request.auth == null && request.resource.data.uid == null)
          || (request.auth != null && request.resource.data.uid == request.auth.uid)
        );
      allow read: if isAdmin()
        || (request.auth != null && resource.data.uid == request.auth.uid);
      allow update, delete: if isAdmin();
    }
  }
}
```

## iOS / Android home-screen app (PWA)

- Installable PWA: `manifest.webmanifest` + `sw.js` (network-first, offline
  shell fallback) + `icons/` (192/512/maskable + 180px apple-touch-icon).
- iPhone: open the live site in Safari -> Share -> **Add to Home Screen**.
  iOS Safari visitors who haven't installed it see a dismissible hint.
- The export script regenerates the manifest/service worker and re-injects
  the install tags + hint on every export.

Heavyweight. Cut loose*
