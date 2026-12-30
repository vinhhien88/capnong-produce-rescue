# 🌾 CapNong — Agricultural Produce Rescue Platform

> My graduation thesis (SEP490, FPT University): a web and mobile platform that helps Vietnamese farmers sell surplus produce through pre-order rescue campaigns, everyday retail and delivery to the door.

![CapNong demo](images/demo.gif)

## Overview

At harvest, farmers can be left with tonnes of produce and too little time to find buyers. CapNong opens pre-order campaigns, pools stock from several farms, and coordinates delivery to the customer. Farms also sell fresh produce, combos and mystery boxes directly. The platform serves four roles: **Buyer, Farmer (shop), Shipper and Admin**.

This repository is a guide to the project. The source code lives in the team organization.

## Links

- Team organization: https://github.com/SEP490-APRP
- Source code (Backend): https://github.com/SEP490-APRP/APRP-BE
- Source code (Frontend): https://github.com/SEP490-APRP/APRP-FE
- Source code (Mobile App): https://github.com/SEP490-APRP/APRP-Mobile
- The first version, before the thesis: https://github.com/vinhhien88/imperfect-produce-market-

## 📸 Demo

[▶️ Watch the video demo (49 seconds)](demo/capnong.mp4)

| Home page | Rescue campaigns |
| --- | --- |
| ![Home page](images/home.webp) | ![Rescue campaigns](images/campaign.webp) |
| **Fresh produce market** | **AI tools** |
| ![Fresh produce market](images/market.webp) | ![AI tools](images/ai-tools.webp) |
| **Buyer app** | **Shipper app** |
| ![Buyer app](images/buyer-app.webp) | ![Shipper app](images/shipper-app.webp) |

Screens were recorded with sample data.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5, Spring Security, OAuth2 Resource Server (JWT), Spring Data JPA, WebSocket/STOMP, MapStruct, Springdoc OpenAPI |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query, Zustand, React Hook Form, Zod |
| Mobile | React Native, Expo, Expo Router, NativeWind, Expo Location, Expo Notifications |
| Database | MySQL 8 |
| AI and integrations | Gemini, Google Cloud Vision, Google Maps, PayOS, Cloudinary, Google Sign-In, Gmail SMTP |
| DevOps | Docker, Docker Compose, GitHub Actions |

## Highlights

- **Rescue campaigns:** pre-orders with deposits, registration by several farms, delivery hubs and hub trips.
- **Multi-farm checkout:** one cart is split into an order per farm, with stacked vouchers, a price preview, and cash-on-delivery or PayOS payment.
- **Shipper dispatch:** when an order is ready, online shippers are invited in widening rings of 3, 6 and 10 km. The first to accept gets it, and a row lock stops two shippers from taking the same order.
- **Live tracking:** the shipper's GPS position is streamed over STOMP to the buyer and the farm, with distance and arrival estimates.
- **Wallet and settlement:** cash-on-delivery amounts are reserved from the shipper's wallet, and farm revenue is held for 24 hours before it is settled.
- **AI features:** meal plans that respect allergies and stock, a chatbot whose actions depend on the user's role, and search by image.
- **Affiliate links:** buyers share products, combos and mystery boxes and earn commission.

## Architecture

```mermaid
flowchart TD
    Web[React web app] -->|REST + STOMP| API[Spring Boot API]
    App[React Native app] -->|REST + STOMP| API
    API --> DB[(MySQL)]
    API --> PayOS[PayOS]
    API --> Maps[Google Maps]
    API --> AI[Gemini / Cloud Vision]
    API --> Media[Cloudinary]
```

The backend follows a layered **Controller → Service → Repository → Entity** structure. The web and mobile apps share the same API.

### Order and delivery flow

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> CONFIRMED: farm accepts
    CONFIRMED --> READY: packed
    READY --> SHIPPING: shipper accepts
    SHIPPING --> PICKED_UP: goods collected
    SHIPPING --> FAILED: pickup failed
    PICKED_UP --> DELIVERED: photo + within 500 m
    DELIVERED --> COMPLETED: buyer confirms or 24 h
    PICKED_UP --> RETURNING_TO_SHOP: delivery failed
    RETURNING_TO_SHOP --> RETURNED_TO_SHOP: photo + within 500 m
    RETURNED_TO_SHOP --> FAILED: farm confirms, stock restored
    COMPLETED --> [*]
    FAILED --> [*]
```

Orders paid online wait in `AWAITING_PAYMENT`, then move to `PAID` before the farm accepts them. Cancellation and refund states are left out of the diagram.

## My Role

**Full-stack Developer — Orders, Shipper, AI Assistant and Affiliate**

- **Orders and payment:** the order lifecycle, multi-farm checkout, batch PayOS payment, voucher stacking, stock checks, and restoring stock when an order is cancelled or fails.
- **Shipper, end to end:** registration, going online, nearby orders, live tracking on the map, the 500 m geofence, proof photos, cash-on-delivery holds, earnings and failed-delivery returns, on the backend, web and mobile.
- **AI assistant and meal plans:** the role-aware chatbot, plus meal plans with allergy, diet and stock checks.
- **Affiliate links:** referral links, attribution, commission and the affiliate dashboard on web and mobile.
- **Mobile app:** the shipper area, push notifications, chat, and the APK build setup.

**The hardest part** was the shipper flow. I tightened it many times: confirming only within 500 m, stopping two shippers from taking one order, holding cash-on-delivery money, and returning failed deliveries to the farm.

## Project Scale

Counted on the backend `main` branch in December 2026:

- **45** controller classes
- **70** JPA entity classes
- **388** API mappings
- **218** automated tests

## Getting Started

You need Java 21, Node.js 20 or later, and Docker.

**1. Backend** (http://localhost:8080)

```bash
git clone https://github.com/SEP490-APRP/APRP-BE.git
cd APRP-BE
docker compose up -d          # starts MySQL
cp .env.example .env          # fill in your own keys
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

API docs: http://localhost:8080/swagger-ui.html

**2. Web** (http://localhost:3000)

```bash
git clone https://github.com/SEP490-APRP/APRP-FE.git
cd APRP-FE
npm install
echo "VITE_API_URL=http://localhost:8080/api" > .env
npm run dev
```

**3. Mobile**

```bash
git clone https://github.com/SEP490-APRP/APRP-Mobile.git
cd APRP-Mobile
npm install
cp .env.example .env          # set EXPO_PUBLIC_API_URL
npx expo start
```

On a real phone, use your computer's LAN address in `EXPO_PUBLIC_API_URL`, for example `http://192.168.1.10:8080/api`.
