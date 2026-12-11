# Karawan Shop Mobile — Case Study

> **Cross-platform e-commerce mobile app connected to a live inventory system, with card and cash-on-delivery checkout**
> Freelance project · 2026

🔒 **The source code is private at the client's request** (proprietary). This repository presents the project: problem, architecture and features. A live demo on an Android emulator is available on request.

---

## The problem

Karawan, an e-commerce business, manages its products in Zoho Inventory and wanted a native mobile shop that always shows the real catalog (prices, stock, photos), without maintaining a second product database.

## Solution

A **React Native (Expo) app** plus a **lightweight Node.js backend** that adapts the Zoho Inventory API into exactly what the app needs. Zoho stays the single source of truth for products, so there is **no duplicate database** to keep in sync.

## Features

- 🛍️ **Browsing**: home, categories, search and product details, with live Zoho Inventory data and real photos
- 💳 **Card and wallet payments** with **Stripe** (PaymentIntent + native PaymentSheet)
- 🚚 **Cash on delivery**: creates a real Sales Order in Zoho Inventory
- 🔐 **Server-side re-pricing at checkout**: the backend re-fetches prices from Zoho, so the client never decides what it pays
- ⚡ React Query caching for a fast, smooth catalog
- 🧪 Mock-API mode for flows whose backend is not built yet (authentication, order history)

## Architecture

| Layer | Tech |
|---|---|
| Mobile app | React Native, Expo (custom dev client), TypeScript, React Query |
| Payments | Stripe React Native SDK (native module) |
| Backend | Node.js REST adapter (health, catalog, POST /checkout) |
| Source of truth | Zoho Inventory API (products, stock, sales orders) |
| Monitoring | Sentry |

Secrets (Zoho and Stripe keys) live only in git-ignored env files, never in the app bundle.

## Engineering notes

- Stripe's native module does not run in Expo Go, so the app ships with a **custom Expo dev client** built with Android Gradle and NDK
- Checkout tested directly against the backend with Stripe test payments; cash-on-delivery works end-to-end from the app
- Next steps: real authentication (Firebase) and order history

## Tech stack

TypeScript · React Native · Expo · React Query · Node.js · Stripe · Zoho Inventory API · Sentry · Android (Gradle, NDK)

## My role

Full-stack development as a freelancer: mobile app, backend adapter, Stripe and Zoho integrations, native Android build setup.

---

📫 Contact: [github.com/yosrkouka](https://github.com/yosrkouka)
