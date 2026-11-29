# 🍽️ DineWise — Frontend Web Application & Management Portal

> State-of-the-art Restaurant & Multi-Chef Food Ordering Web Application built with **Next.js 16 (App Router)**, **React 19**, **Tailwind CSS v4**, **TypeScript**, and **Radix UI**. Features parallel-routed dashboards for **Admins**, **Chefs**, and **Customers**, seamless **Stripe Payment Elements**, real-time cart and coupon discounts, interactive food maps, and real-time order tracking.

---

## 📑 Table of Contents

- [Overview & Architecture](#overview--architecture)
- [Parallel Route Architecture (`dashboard/`)](#parallel-route-architecture-dashboard)
- [Complete Feature Catalog](#complete-feature-catalog)
  - [1. Public Dining & Ordering Experience](#1-public-dining--ordering-experience)
  - [2. Customer Portal (`@customer`)](#2-customer-portal-customer)
  - [3. Chef Kitchen & Menu Command (`@chef`)](#3-chef-kitchen--menu-command-chef)
  - [4. Admin Control Center (`@admin`)](#4-admin-control-center-admin)
- [Tech Stack](#tech-stack)
- [State Management & Data Layer](#state-management--data-layer)
- [Core Business Logic Implementation](#core-business-logic-implementation)
- [Project Directory Structure](#project-directory-structure)
- [Environment Variables (.env)](#environment-variables-env)
- [Installation & Getting Started](#installation--getting-started)
- [Specialties & Engineering Highlights](#specialties--engineering-highlights)

---

## 🏗️ Overview & Architecture

**DineWise Client** is designed to provide an ultra-responsive, zero-latency culinary ordering and restaurant management experience. Built using the latest Next.js 16 App Router architecture, the platform combines Server Components (RSC) for instantaneous page rendering and SEO with high-performance Client Components for interactive UI workflows.

The application leverages **Next.js Parallel Routes (`@slot`)** to provide completely dedicated, zero-conflict dashboards for three distinct user roles inside a single `/dashboard` route path.

---

## 🔀 Parallel Route Architecture (`dashboard/`)

Instead of messy conditional rendering or fragmented route branches, DineWise uses Next.js 16 Parallel Routes:

```
src/app/dashboard/
├── layout.tsx         # Role detection & slot switching layout
├── page.tsx           # Dashboard fallback / router redirection
├── @admin/            # Admin Command Center
│   ├── allOrders/     # Global order supervision
│   ├── allUsers/      # Account & role governance (ban/suspend)
│   ├── audit/         # System mutation audit trail
│   ├── categories/    # Menu taxonomy management
│   ├── coupons/       # Promo campaigns & discount codes
│   ├── menu/          # Dish inspection & moderation
│   ├── refunds/       # Final refund arbitration
│   └── stats/         # Financial metrics & charts (Recharts)
├── @chef/             # Chef Culinary Kitchen Portal
│   ├── menu/          # Dish creation, pricing & inventory toggle
│   ├── myOrders/      # Incoming orders, kitchen preparation workflow
│   ├── refunds/       # First-pass refund inspection
│   └── reviews/       # Guest reviews & ratings
└── @customer/          # Customer Dining Space
    ├── address/       # Delivery address manager & geocoding
    ├── cart/          # Persistent cart & coupon validator
    ├── checkout/      # Stripe payment & delivery selection
    ├── payment/       # Payment records & invoices
    └── reviews/       # Review submission & rating
```

---

## ✨ Complete Feature Catalog

### 1. Public Dining & Ordering Experience
- **Interactive Menu Explorer (`/menu`)**: Filter dishes by category, spicy level, dietary preference, and price range. Real-time search by food name or chef.
- **Dish Details View (`/menu/[id]`)**: Full ingredient lists, nutritional highlights, preparation time estimates, and verified guest ratings.
- **Dynamic Cart Drawer & Page (`/cart`)**: Real-time price calculation, subtotal, delivery charges, and instant promo code validation.
- **Seamless Authentication (`/login`, `/register`)**: Role-aware registration, form validation with React Hook Form + Zod, and JWT session handling.

### 2. Customer Portal (`@customer`)
- **Stripe Checkout Integration (`/checkout`)**: Embedded Stripe Elements supporting card payments, Google Pay / Apple Pay, or Cash on Delivery.
- **Live Order Status Tracking**: Visual stepped progress tracking:
  $$\text{Placed} \longrightarrow \text{Confirmed} \longrightarrow \text{Cooking} \longrightarrow \text{Out for Delivery} \longrightarrow \text{Delivered}$$
- **Dispute & Refund Request**: Submit refund claims with detailed reasons and photo proof before administrative review.
- **Address Book Manager**: Save multiple home, office, and other addresses with default delivery indicators.
- **Reviews & Ratings**: Post ratings (1–5 stars) and feedback for dishes ordered.

### 3. Chef Kitchen & Menu Command (`@chef`)
- **Dish Studio (`@chef/menu/create`, `update`)**: Add new menu items with multiple photos (Cloudinary), cooking time, ingredients, and availability toggles.
- **Live Kitchen Dispatch (`@chef/myOrders`)**: View orders containing the chef's dishes; mark items as *Confirmed*, *Processing/Cooking*, or *Ready for Dispatch*.
- **Dispute Evaluation (`@chef/refunds`)**: Review refund claims from customers, accept culinary responsibility, or escalate to admin.

### 4. Admin Control Center (`@admin`)
- **Executive Analytics Dashboard**: Visual revenue charts, active order trends, and top culinary items built with **Recharts**.
- **Category & Taxonomy Engine**: Create and reorder meal categories with custom icons and banners.
- **Coupon Campaign Creator**: Define discount types (percentage / fixed), minimum spend, expiration dates, and usage limits.
- **Platform Governance**: Ban, unsuspend, or promote user accounts.
- **System Audit Log Viewer**: Complete log of all critical platform transactions and administrative interventions.

---

## 🛠️ Tech Stack

- **Framework**: Next.js 16.1.4 (App Router)
- **UI Library**: React 19.2.3
- **Styling**: Tailwind CSS v4 & Tailwind Animate
- **UI Primitives**: Radix UI (Dialog, Dropdown, Accordion, Tooltip, Select, Tabs, Avatar)
- **Icons**: Lucide React
- **State Management**: Zustand & TanStack React Query v5
- **Form Handling**: React Hook Form & Zod
- **Payment Processing**: Stripe React SDK (`@stripe/react-stripe-js`, `@stripe/stripe-js`)
- **Charts & Data Viz**: Recharts v3
- **Mapping**: Leaflet & React-Leaflet
- **Notifications**: Sonner Toaster
- **Theming**: Next-Themes (Dark Mode & Light Mode support)

---

## 🧠 Core Business Logic Implementation

1. **Role-Based Routing Guard (`src/proxy.ts` / Middleware)**:
   - Evaluates JWT payload on server-side requests.
   - Restricts `@admin` routes strictly to users with `ADMIN` role.
   - Prevents chefs from accessing customer-only checkout actions.
2. **Cart & Pricing Engine (Zustand)**:
   - Calculates item totals, applies tiered discount rules from verified coupons, and dynamically computes delivery surcharges based on selected address.
3. **Stripe Payment Confirmation Flow**:
   - Initializes client secret from the backend `/api/v1/payment/create-intent`.
   - Confirms card details via Stripe Elements client-side before notifying the backend of payment success to generate an order invoice.

---

## ⚙️ Environment Variables (.env)

Create a `.env` file in the `Dinewise-Client-Side` directory:

```env
# Application URLs
NEXT_PUBLIC_FRONTEND_URL=http://localhost:3000
NEXT_PUBLIC_BACKEND_URL=http://localhost:5000

# Authentication & Security
JWT_SECRET=your_super_secret_jwt_key_here

# Stripe Payment Gateway (Publishable Key)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
```

---

## 🚀 Installation & Getting Started

1. **Navigate to the Client Directory:**
   ```bash
   cd dinewise/Dinewise-Client-Side
   ```

2. **Install Dependencies:**
   ```bash
   pnpm install
   # or
   npm install
   ```

3. **Start Development Server:**
   ```bash
   pnpm dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

4. **Production Build & Test:**
   ```bash
   pnpm build
   pnpm start
   ```

---

## 🌟 Specialties & Engineering Highlights

- **Next.js 16 Parallel Dashboard Slots**: Three full application dashboards coexist in `@admin`, `@chef`, and `@customer` without complex nested routers.
- **Tailwind CSS v4 & React 19 Integration**: Leverages modern React 19 actions, transitions, and the latest Tailwind CSS v4 compiler.
- **Complete End-to-End Type Safety**: Shared Zod schemas validate both client-side form submissions and API contracts.
- **Integrated Leaflet Maps**: Visualizes delivery coordinates and restaurant locations directly inside the address and checkout views.
