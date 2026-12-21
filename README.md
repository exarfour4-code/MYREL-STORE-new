# NEXORA Game Store — frontend starter

Repository: MYREL-STORE-new

## Preview
Enable GitHub Pages from Settings → Pages → Deploy from branch → main → / (root).

## Files
- index.html — storefront
- style.css — responsive visual system
- app.js — catalogue, search, filters, product selection, modal interactions
- admin.html — admin dashboard visual preview

## Important status
This repository currently contains a **frontend preview only**. Product prices and catalogue entries are sample display data and must be confirmed against a supplier before sale. Checkout, payment collection, order persistence, automated fulfillment, and secure admin authentication are **not connected**. The UI intentionally does not claim payment success or accept customer funds.

Before any LIVE launch:
1. Confirm a payment provider that legally onboards the actual merchant and provides verified payment webhooks.
2. Confirm a supplier that supports per-order settlement without a prepaid balance.
3. Build server-side order creation, idempotency, payment verification, reconciliation, refund handling, and supplier dispatch.
4. Add authenticated admin access and database row-level security.
5. Replace sample catalogue prices with live supplier prices.
