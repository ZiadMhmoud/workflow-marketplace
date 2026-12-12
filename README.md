<div align="center">
  <h1>Workflow Marketplace</h1>
  <p><strong>Digital Storefront for Ready-to-Import n8n, Zapier & Make Automation Workflows</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Prisma-7-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
    <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Stripe-Checkout-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  </p>
</div>

---

## Overview

**Workflow Marketplace** is a full-stack digital commerce platform for browsing, purchasing, and instantly downloading ready-to-use automation workflow templates (JSON exports) for **n8n**, **Zapier**, and **Make**. Built with Next.js App Router, TypeScript, Prisma, PostgreSQL, and Stripe Checkout + Webhooks.

---

## Key Features

- **Automation Catalog (`/`, `/products`)**: Showcase workflow templates categorized by platform with pricing, descriptions, and instant-import details.
- **Stripe Checkout & Webhook Fulfillment (`/checkout`, `/api/webhooks/stripe`)**: Secure card checkout with automatic order status updates upon verified Stripe webhook events.
- **Instant JSON Delivery (`/api/orders/[id]/download`)**: Immediate digital download of purchased `workflowJson` templates once an order is fulfilled.
- **Admin Dashboard (`/admin`)**: JWT-authenticated admin panel (`jose` / `jsonwebtoken` + `bcryptjs`) to create, update, and manage workflow products and orders.

---

## Tech Stack

- **Framework**: Next.js 16 (App Router), React 19, TypeScript
- **Styling & UI**: Tailwind CSS v4, Lucide Icons
- **Database**: PostgreSQL with Prisma 7 (`Admin`, `Product`, `Order` models)
- **Payments**: Stripe SDK & Webhook verification
- **Auth**: `bcryptjs`, `jose`, `jsonwebtoken`, route middleware

---

## Project Structure

```text
workflow-marketplace/
├── app/
│   ├── admin/                # Admin authentication & product management UI
│   ├── checkout/             # Checkout & payment confirmation views
│   ├── products/             # Workflow product detail pages
│   ├── api/
│   │   ├── admin/            # Login, register & admin product CRUD endpoints
│   │   ├── orders/           # Order creation & workflow JSON download endpoints
│   │   ├── products/         # Public catalog endpoints
│   │   └── webhooks/stripe/  # Stripe webhook fulfillment handler
│   └── page.tsx              # Storefront landing & template showcase
├── components/               # Reusable storefront & card components
├── lib/                      # API helpers, auth & Prisma utilities
├── prisma/                   # Prisma schema & migrations
└── middleware.ts             # Route protection middleware
```

---

## Getting Started

1. **Clone & install dependencies:**
   ```bash
   git clone https://github.com/ZIADMMX/workflow-marketplace.git
   cd workflow-marketplace
   npm install
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env.local
   ```

3. **Set up the database:**
   ```bash
   npx prisma generate
   npx prisma migrate dev
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.
