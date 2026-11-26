# OutRenz 👗

### Peer-to-Peer Clothing Rental Marketplace for College Students

[![Live Website](https://img.shields.io/badge/Live%20Website-outrenz.in-black?style=for-the-badge)](https://outrenz.in)
[![Status](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)](https://outrenz.in)

> **OutRenz** is a clothing rental marketplace designed around college students — helping renters access outfits for events without buying them, while allowing students to monetize clothes sitting unused in their wardrobes.

🌐 **Live:** https://outrenz.in

---

## 🚀 What is OutRenz?

College students often need outfits for occasions such as parties, farewells, weddings, dates, photoshoots and interviews, but buying an outfit for a single use can be expensive.

OutRenz turns that problem into a peer-to-peer marketplace:

**Rent what you need → Wear it → Return it**

At the same time, students can list clothes they rarely use and earn from them.

The platform is currently live in **Pune** and is designed to expand city-wise.

---

## ✨ Key Features

### 🛍️ Rental Marketplace
- Browse clothing listings
- Filter by category, size, brand, occasion and availability
- View detailed item information and photos
- Select flexible rental durations
- Review rental charges and refundable security deposits

### 👤 Peer-to-Peer Listing
- Guided **10-step listing wizard**
- Select marketplace category and garment type
- Capture item details, sizing, fabric, condition, pricing, location and availability
- Preview the listing before publishing

### 🔐 Trust & Safety
- Verified user accounts
- Lister identity protection
- Platform-mediated interactions
- Condition verification
- Refundable security deposits
- Damage/dispute handling
- Anti-counterfeit policy

### 📦 Rental Lifecycle
The platform handles the complete rental journey:

`Listing → Approval → Booking → Pickup/Delivery → Rental → Return → Inspection → Deposit Settlement → Payout`

### 🧼 Hygiene & Quality
OutRenz highlights a **4-step cleaning process** as part of its rental commitment, helping establish a consistent quality and hygiene workflow.

### 📊 Dedicated User Dashboards
Renters and listers can track relevant rental/order information, including status, earnings, payouts and security deposits.

---

## 🧠 Product Workflow

```text
                    ┌──────────────────┐
                    │      Lister      │
                    │  Uploads Item    │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Review & Approval│
                    └────────┬─────────┘
                             │
                             ▼
┌──────────────┐      ┌──────────────────┐
│    Renter    │─────▶│    Marketplace   │
│ Browse/Search│      │ Verified Listings│
└──────────────┘      └────────┬─────────┘
                               │
                               ▼
                       ┌────────────────┐
                       │     Booking    │
                       └───────┬────────┘
                               │
                               ▼
                       ┌────────────────┐
                       │ Pickup/Delivery│
                       └───────┬────────┘
                               │
                               ▼
                       ┌────────────────┐
                       │ Rental Period  │
                       └───────┬────────┘
                               │
                               ▼
                       ┌────────────────┐
                       │ Return + Check │
                       └───────┬────────┘
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
          Deposit Settlement             Lister Payout
```

See [`architecture.png`](./architecture.png) for a visual version.

---

## 🏗️ Engineering Highlights

OutRenz is more than a storefront — it is a marketplace with multiple stateful workflows.

Some of the important engineering areas include:

- Marketplace listing and discovery
- Availability-aware rental booking
- Rental lifecycle/state management
- Security-deposit handling
- Lister earnings and payout workflows
- Listing moderation
- User dashboards
- Pricing and fee calculation
- Order/payment state management
- Logistics and pickup/return coordination
- Product sizing and fit information
- Trust, verification and dispute workflows

The production source code is kept private because OutRenz is an active product.

---

## 🖥️ Product Screenshots

### Homepage

![OutRenz Homepage](./screenshots/homepage.png)

### Listing Your Clothes — 10-Step Wizard

![OutRenz Listing Flow](./screenshots/list-your-clothes.png)

### Marketplace / Browse

![OutRenz Browse](./screenshots/browse.png)

### Item Details & Rental

![OutRenz Item Details](./screenshots/item-details.png)

### Cart & Rental Dates

![OutRenz Cart](./screenshots/cart-and-checkout.png)

### OutRenz SmartFit™

![OutRenz SmartFit](./screenshots/smart-fit.png)

## 🧩 Technology

The production application is built as a modern full-stack web product.

**Core technologies**

- Next.js / React
- TypeScript
- MongoDB
- Node.js
- Tailwind CSS

**Engineering areas**

- Full-stack application development
- Database-backed marketplace workflows
- Authentication & verification
- API integration
- Payment/order workflows
- Responsive UI/UX
- Production deployment

> The repository intentionally does **not** expose proprietary production source code.

---

## 📈 Product Snapshot

According to the live product site:

- 📍 Currently live in **Pune**
- 👕 **20+ items** listed
- 👥 **80+ active renters**
- ⭐ **4.8★ average rating**

These figures are live-product metrics and may change over time.

---

## 🎯 Why I Built It

OutRenz was built around a simple observation:

> Students own clothes they rarely wear, while other students need outfits they may only use once.

Instead of encouraging another purchase, the platform creates a way to **share, reuse and monetize existing wardrobes**.

The broader goal is to make fashion more affordable while reducing unnecessary consumption.

---

## 🔒 About This Repository

This is a **public showcase repository** for OutRenz.

The actual production codebase is private because OutRenz is an active product.

This repository is intended to demonstrate:

- Product thinking
- Full-stack engineering
- System/workflow design
- Marketplace architecture
- Production deployment
- Real-world problem solving

For access to the production codebase or technical discussion, please get in touch.

---
!!QM6ZNP!!
## 🌐 Links

- **Live Product:** https://outrenz.in
- **About OutRenz:** https://outrenz.in/about
- **How It Works:** https://outrenz.in/how-it-works
- **Safety:** https://outrenz.in/safety

---

## 📄 License

This showcase repository contains project documentation and visual assets only.

The OutRenz production source code and proprietary business logic remain private.
