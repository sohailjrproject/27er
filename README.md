# 27ER by sohail jr*

Premium heavyweight clothing storefront, hosted on GitHub Pages.

- Live: https://sohailjrproject.github.io/27er/
- `index.html` is a faithful single-file export of the 27ER Muse site: the
  same built interface, Liquid Glass styling, product photos, logo, catalog,
  prices, search, quick view, and bag.
- Checkout redirects to the Printify Pop-Up Store at
  https://27er.printify.me/ where payment, printing, and shipping happen.
- GitHub Pages has no server, so drop-list signup cannot collect emails on
  this public copy yet; the form says so instead of pretending to save them.

## Accounts + admin (Firebase)

- **Customers:** "Continue with Google" (Firebase Auth). Wishlist hearts and
  the bag save to Firestore `users/{uid}` and follow the customer across
  devices. Signed-out visitors keep a wishlist/bag on their own device.
- **Admin:** signing in as buss27er@gmail.com unlocks the Admin panel
  (account drawer or menu): add / edit / delete products — name, price,
  colors, sizes, section, built-in photo or image URL. Products live in
  Firestore `products`; the site loads them live and falls back to the
  built-in Drop 001 catalog until the admin seeds Firestore (one tap in the
  Admin panel; the first save seeds automatically too).
- Firebase project: `er-da641` (Spark/free). The web config in the page is
  public by design; access is controlled by the security rules below.

### One-time setup: publish the Firestore rules

Firebase console -> project `er-da641` -> Firestore Database -> Rules ->
paste -> Publish. (Also in `firestore.rules` in this repo, and copyable
from the Admin panel.) Until these are published, Firestore's default
production rules deny reads/writes: Google sign-in still works and the
site sells from its built-in catalog, but wishlist/bag sync and product
edits are refused.

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Anyone can browse the catalog; only the owner can change it.
    match /products/{productId} {
      allow read: if true;
      allow write: if request.auth != null
        && request.auth.token.email == 'buss27er@gmail.com'
        && request.auth.token.email_verified == true;
    }
    // Each customer can only read/write their own wishlist + saved bag.
    match /users/{uid} {
      allow read, write: if request.auth != null
        && request.auth.uid == uid;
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
