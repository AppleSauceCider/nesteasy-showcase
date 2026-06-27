# NestEasy — Fleet Management SaaS

A production-grade, multi-tenant fleet management platform built for trucking organizations. Admins manage their entire operation from a mobile app — trucks, trailers, drivers, routes, invoices, and fuel logs — while drivers get a streamlined view of their own schedule and tasks.

> **Available on iOS and Android**
> [App Store](https://apps.apple.com/us/app/nesteasy/id6757091938) · [Google Play](https://play.google.com/store/apps/details?id=com.nesteasy.app&hl=en_US)

---

## Overview

NestEasy is a full-stack mobile SaaS application deployed to production, processing **$100+ in monthly transactions** across active fleet organizations. The platform enforces strict multi-tenancy, role-based access, and a Stripe-powered subscription model with per-plan truck limits enforced server-side.

> The source code is private. It is available upon request for employers or recruiters.

---

## Features

### Admin
- **Fleet Management** — add and manage trucks and trailers (plate, make, model, VIN, status)
- **Driver Management** — invite drivers via email token, assign vehicles, soft-delete with restore
- **Schedule Management** — create routes with multi-stop itineraries; track status from Scheduled → Completed
- **Invoice Management** — create invoices with line-haul, detention, lumper, and custom cost items; approve or reject driver submissions
- **Fuel & Maintenance Logs** — log fills and maintenance events per asset with state, gallons, cost, and receipt URL
- **Subscription & Billing** — Stripe-powered plan management with Billing Portal access

### Driver
- View assigned routes and schedule
- Submit fuel, maintenance, and invoice records for admin approval

---

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile | React Native 0.81 / Expo SDK 54 / TypeScript |
| Backend | Node.js, Express 5, TypeScript |
| Database | MongoDB Atlas (Mongoose 8) |
| Auth | JWT (short-lived access + refresh tokens) + bcrypt |
| Payments | Stripe SDK v20 (subscriptions, webhooks, Billing Portal) |
| Deployment | AWS Lambda + API Gateway (`serverless-http`) |
| Networking | AWS VPC, NAT Gateways |
| Distribution | App Store + Google Play via EAS Build + EAS Submit |

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Mobile App (iOS / Android)                │
│                   React Native + Expo SDK 54                 │
│                                                             │
│  AuthContext ──► utils/api.ts (Axios + refresh interceptor)  │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTPS  /api/*
                               ▼
┌─────────────────────────────────────────────────────────────┐
│               AWS API Gateway (REST)                         │
└──────────────────────────────┬──────────────────────────────┘
                               │ Lambda proxy
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                   AWS Lambda Function                        │
│                                                             │
│   trust proxy → CORS → logging → security headers           │
│   → Stripe webhook (raw body)                               │
│   → JSON body parser → sanitization → routes                │
└──────────────────────────────┬──────────────────────────────┘
                               │
              ┌────────────────┼──────────────────┐
              ▼                ▼                  ▼
     ┌─────────────┐  ┌──────────────┐  ┌──────────────┐
     │ MongoDB     │  │ Stripe API   │  │ Stripe       │
     │ Atlas       │  │ (checkout,   │  │ Webhooks     │
     │             │  │  portal)     │  │ → Lambda     │
     └─────────────┘  └──────────────┘  └──────────────┘
```

### JWT Authentication Flow

```
Mobile App                          API (Lambda)
    │                                    │
    │── POST /api/auth/login ───────────►│
    │◄── { accessToken, refreshToken } ──│  Stored in SecureStore
    │                                    │
    │── GET /api/* (+ Bearer token) ────►│  Middleware: verify JWT
    │◄── 200 OK ─────────────────────────│
    │                                    │
    │  (token expires → 401)             │
    │  Interceptor queues failed request │
    │── POST /api/auth/refresh ─────────►│
    │◄── { new accessToken } ────────────│
    │  Retry all queued requests ────────►│
    │◄── 200 OK ─────────────────────────│
```

### Multi-Tenancy Model

Every resource carries an `organizationId`. All queries filter by this field, ensuring complete tenant isolation. Drivers join an organization via invitation token — no driver ever spans multiple organizations.

```
Organization
  └── Users (Admin, Driver)
  └── Trucks / Trailers
  └── Drivers
  └── Schedules
  └── Invoices
  └── FleetLogs
  └── Companies (bill-to clients)
```

### Subscription & Truck Limit Enforcement

```
Stripe Webhook ──► Lambda ──► handleSubscriptionUpdated()
                                └─► Organization.truckLimit = TRUCK_LIMITS[plan]

Admin creates Truck ──► middleware validates org truck count vs truckLimit
                              ├─ under limit ──► allow
                              └─ at limit ─────► 403 Forbidden
```

---

## Data Model (8+ Collections)

| Collection | Key Fields |
|---|---|
| `organizations` | name, stripeCustomerId, subscriptionStatus, currentPlan, truckLimit |
| `users` | organizationId, role (Admin/Driver), status, invitationToken |
| `drivers` | organizationId, userId, assignedTruck, assignedTrailer, deletedAt |
| `trucks / trailers` | organizationId, plateNumber, VIN, status, assignedDriverId |
| `schedules` | organizationId, driverId, stops[], status |
| `invoices` | organizationId, lineItems[], status (pending/approved/rejected), approvedBy |
| `fuel_and_maintenance_logs` | organizationId, type, cost, receiptUrl |
| `companies` | organizationId, name, address (bill-to clients) |

---

## API

30+ REST endpoints across 9 resource domains, all prefixed `/api/`. Protected routes require `Authorization: Bearer <accessToken>`.

Key domains: `auth`, `drivers`, `trucks`, `trailers`, `schedules`, `invoices`, `fleet-logs`, `companies`, `stripe`

---

## Subscription Plans

All plans include a 7-day free trial. Truck limits are enforced server-side on every truck creation request via Stripe webhook-driven sync.

| Plan | Trucks | Monthly |
|---|---|---|
| Package 1 | Up to 2 | $12.99 |
| Package 2 | Up to 6 | $15.99 |
| Package 3 | Up to 10 | $19.99 |
| Package 4 | 11+ | $22.99 |

---

## Security

- JWT access tokens (short-lived) + refresh tokens stored in `Expo SecureStore`
- Queued token refresh interceptor — no dropped requests on expiry
- XSS input sanitization applied globally across all request bodies
- Rate limiting: login (5/15 min), signup (3/hr), refresh (30/min)
- CORS, security headers, and trust proxy configured for Lambda environment
- Soft delete on drivers — excluded from all queries by default, restorable by admin
