# YourMall

Discover malls. Explore stores. Shop everything.

YourMall is a mobile-first, mall-based shopping marketplace for Dhaka, Bangladesh. Customers discover physical shopping malls and complexes, explore the stores inside them, browse those stores' products, and order directly.

**Journey:** Homepage → Shopping Mall → Store → Products → Cart → Checkout → Order Confirmation → Parcel Received → Rating

## What's included

- Homepage with hero banner, Top Shopping Malls, Top Shopping Complexes and Top Brands (4 cards across on mobile, 8 on desktop, horizontal scroll)
- Mall directory and mall detail pages with location, Get Directions, and stores inside (floor / zone / shop number)
- Store pages linked to a specific mall, product catalogue in a 2-column mobile grid
- Products page with categories, brand filtering and global search (malls, stores, brands, products)
- Product detail with Add to Cart / Buy Now, quantity, stock status
- Cart with select/deselect, quantity controls, remove, live badge and subtotal
- Dhaka checkout (Division/District preset to Dhaka) with Express Delivery, Normal Delivery and Mall Pickup; Cash on Delivery (bKash/card shown as coming soon)
- Order confirmation with unique Order ID, order tracking statuses, Confirm Parcel Received and star rating/review
- Notifications page
- Admin Panel (`#/admin`, demo password `yourmall`): dashboard stats, banner management, add/delete malls, add products, activate/deactivate/delete products, order management with mall/store attribution and status updates, bulk mall import, demo-data reset
- Demo data: 4 malls (Jamuna Future Park, Bashundhara City Shopping Complex, Police Plaza Concord, Shimanto Square), 4 complexes (New Market, Chandni Chowk Market, Gausia Market, Mouchak Market), 26 brands, 88 stores, 264 demo products

Brand colours: Bright Orange `#FE8702`, Deep Orange `#FE5002`.

## Honest limitations of this GitHub Pages version

GitHub Pages is static hosting with no server or database, so this version runs entirely in the browser:

- Data (malls, stores, products, orders, reviews, admin edits) is stored in the visitor's own browser `localStorage`. Admin changes affect only that browser — there is no shared central database, so different visitors do not see each other's orders or edits.
- The admin password is a demo gate in client-side code, not secure authentication. Do not use it for real business data.
- There are no real customer accounts, payments, image uploads, AI features, or delivery-company integrations. Payment is Cash on Delivery only.
- Demo products, prices and ratings are sample data. Product images are emoji/category placeholders until real photos are added.

A production version needs a real backend (database, managed auth, server-side admin, payment integration) — the prompt document describes that architecture.
