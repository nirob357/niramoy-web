# Niramoy Web (v2)

Web client (v2) for Niramoy, a multi-vendor online medicine marketplace. It connects to [niramoy-api](https://github.com/nirob357/niramoy-api) using cookie-based JWT authentication, Google sign-in, and Stripe Checkout redirects.

## Overview

Niramoy Web provides separate interfaces for customers, sellers, and administrators built on the Next.js App Router. Compared with the earlier [niramoy-v1-web](https://github.com/nirob357/niramoy-v1-web) release, v2 adds Stripe Checkout redirect handling, payment-status filtering across order tables, and the `/dashboard/payment/success` return route.

## Live Demo

| Environment | URL |
| --- | --- |
| Production (Vercel) | https://ph-assignment5-frontend.vercel.app |

## Features

- **Public Storefront:** Home page, medicine catalog and detail views, plus static informational pages (about, contact, delivery, FAQs, and terms).
- **Authentication:** Email/password registration and login, OTP email verification, forgot/reset password, change password, Google sign-in, and logout backed by HTTP-only cookies.
- **Customer Workflow:** Dashboard, shopping cart, checkout, order history and detail views, Stripe return page (`/dashboard/payment/success`), and seller onboarding (`/dashboard/become-seller`).
- **Seller Workflow:** Dashboard, medicine catalog management, and order status management.
- **Admin Workflow:** Dashboard, user management, category and manufacturer management, order oversight, and review moderation.
- **Shared Interface:** Role-aware navigation, sortable/filterable data tables, summary metric cards, theme switching, and profile management.

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling & UI | Tailwind CSS 4, shadcn/ui, Radix UI, Base UI, `next-themes`, Lucide React |
| Data & Forms | TanStack Query v5, TanStack Form, TanStack Table v8 |
| HTTP Client | Axios (server-side client forwarding `next/headers` cookies) |
| Auth & Tokens | `@react-oauth/google`, `jsonwebtoken` |
| Charts & UX | Recharts, Sonner, Embla Carousel, Vaul, cmdk, `date-fns`, `input-otp` |
| Deployment | Vercel |

## Project Structure

```text
niramoy-web/
├── public/                       # Static assets and branding images
├── src/
│   ├── app/
│   │   ├── (commonLayout)/       # Public storefront and auth routes
│   │   ├── (dashboardLayout)/    # Protected customer, seller, and admin routes
│   │   ├── error.tsx
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── loading.tsx
│   │   └── not-found.tsx
│   ├── components/
│   │   ├── modules/              # Feature components (Auth, Cart, Medicine, Order, etc.)
│   │   ├── shared/               # Navbar, footer, tables, form fields, stat cards
│   │   └── ui/                   # Reusable UI primitives
│   ├── lib/                      # Axios client, auth, cookie, JWT, and nav helpers
│   ├── providers/                # React Query and theme providers
│   ├── services/                 # Server-side API service wrappers per domain
│   ├── types/                    # Shared TypeScript interfaces
│   ├── zod/                      # Validation schemas
│   └── proxy.ts                  # Route-guard and token-refresh proxy logic
├── components.json
├── next.config.ts
├── package.json
└── tsconfig.json
```

## Local Setup

### Prerequisites

- Node.js 20+
- npm
- Running [niramoy-api](https://github.com/nirob357/niramoy-api) instance configured with CORS allowing this app's origin and credentials

### Environment Variables

Create `.env.local` in the project root:

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | Yes | Backend API base URL including version prefix (for example, `http://localhost:5000/api/v1`) |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Yes | Google OAuth Web client ID used by `@react-oauth/google` |
| `JWT_ACCESS_SECRET` | If using `src/proxy.ts` | Must match the backend `ACCESS_TOKEN_SECRET` for server-side token verification |

### Installation and Run

```bash
git clone https://github.com/nirob357/niramoy-web.git
cd niramoy-web
npm install
npm run dev
```

Open `http://localhost:3000`.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production bundle |
| `npm run start` | Start the production server locally |
| `npm run lint` | Run ESLint |

## Related Repositories

- [niramoy-api](https://github.com/nirob357/niramoy-api) — Companion v2 REST API with Stripe Checkout and webhooks
- [niramoy-v1-web](https://github.com/nirob357/niramoy-v1-web) — Earlier v1 web client (pre-Stripe)
- [niramoy-v1-api](https://github.com/nirob357/niramoy-v1-api) — Earlier v1 REST API (pre-Stripe)
