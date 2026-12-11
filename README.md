# TKQR-in · QR Ordering System

TKQR-in is a multi-tenant restaurant ordering platform. Guests scan the QR code at their table to browse the menu, customize items, and place an order from their phone. Restaurant owners manage menus, tables, and staff. Waiters and kitchen staff use separate workspaces to track requests and update order status.

[Hosted customer app](https://tkob-qr-order-system-web-customer.vercel.app/) · [Hosted restaurant app](https://tkob-qrorder-system.vercel.app/) · [Documentation](docs/README.md) · [User guide](docs/common/USER_GUIDE.md)

TKQR-in is a completed course project. An active table QR code is required to start a live ordering session. The local mock preview below uses a sample table.

## Preview

<p align="center">
  <img src="docs/images/customer-menu.jpg" alt="Mobile customer menu with sample dishes and prices" width="250">
  <img src="docs/images/tenant-dashboard.jpg" alt="Restaurant dashboard with sample orders and revenue" width="570">
</p>

Screenshots are from locally running frontends with mock data.

## Features

| Role | What you can do |
| --- | --- |
| Guest | Start a table session by QR, browse the menu, choose modifiers, order, and track progress. Request the bill or pay by SePay VietQR when the restaurant has enabled it. |
| Owner / admin | Configure menus, prices, modifiers, and table QR codes. Manage staff roles, review orders and payments, and view sales analytics. |
| Waiter | Monitor tables, orders, and service requests from the staff workspace. |
| Kitchen | View and update incoming orders in the Kitchen Display System (KDS). |

## Tech Stack

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-171717?style=for-the-badge&amp;logo=nextdotjs&amp;logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0B4F6C?style=for-the-badge&amp;logo=tailwindcss&amp;logoColor=38BDF8">
  <br>
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&amp;logo=nestjs&amp;logoColor=white">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&amp;logo=prisma&amp;logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&amp;logo=redis&amp;logoColor=white">
  <br>
  <img alt="Socket.IO" src="https://img.shields.io/badge/Socket.IO-252525?style=for-the-badge&amp;logo=socketdotio&amp;logoColor=white">
  <img alt="SePay and VietQR" src="https://img.shields.io/badge/SePay%20%2F%20VietQR-047857?style=for-the-badge">
  <img alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white">
  <img alt="pnpm" src="https://img.shields.io/badge/pnpm-333333?style=for-the-badge&amp;logo=pnpm&amp;logoColor=F69220">
</p>

## How an order moves through the system

```mermaid
flowchart LR
    QR["Table QR"] --> C["Customer web app"]
    C -->|"Open table session and place order"| A["NestJS API"]
    T["Owner, waiter, and kitchen workspaces"] -->|"Manage tables and update orders"| A
    A -->|"Persist restaurant, order, and payment data"| P[("PostgreSQL")]
    A -->|"Session and cache data"| R[("Redis")]
    A -->|"When online payment is enabled"| S["SePay VietQR"]
    S -->|"Payment webhook"| A
    A -->|"Socket.IO order updates"| C
    A -->|"Socket.IO staff updates"| T
```

The API scopes restaurant records by tenant and uses role checks for staff actions. See the [architecture overview](docs/common/ARCHITECTURE.md), [database model](docs/backend/database/er_diagram.md), and [WebSocket reference](docs/backend/websocket-client.md).

## Run locally

Use Node.js 20 or later, **pnpm 10.23.0** (pinned in [package.json](package.json)), and Docker with Compose for PostgreSQL and Redis.

```sh
git clone https://github.com/tkob-team/tkob-qr-order-system.git
cd tkob-qr-order-system
pnpm install --frozen-lockfile
```

### Preview the interfaces with mock data

Run these in separate terminals from the repository root:

```sh
NEXT_PUBLIC_USE_MOCK_API=true pnpm dev:web-customer
NEXT_PUBLIC_USE_MOCK_DATA=true pnpm dev:web-tenant
```

1. Open the [sample table QR route](http://localhost:3001/t/mock-token-123), then browse the menu.
2. Open the [restaurant sign-in page](http://localhost:3002/auth/login) and choose a role under **Quick Login (Development)**.

The mock preview uses bundled data and runs without PostgreSQL, Redis, or payment credentials.

### Run the backend and frontends together

1. Copy the environment templates and review each file:

   ```sh
   cp source/docker/.env.example source/docker/.env
   cp source/apps/api/.env.example source/apps/api/.env
   cp source/apps/web-customer/.env.example source/apps/web-customer/.env.local
   cp source/apps/web-tenant/.env.example source/apps/web-tenant/.env.local
   ```

2. In the [API environment template](source/apps/api/.env.example), set `DATABASE_URL` to match the PostgreSQL settings in `source/docker/.env`, configure the Redis connection, and generate a local `JWT_SECRET` of at least 32 characters with `openssl rand -hex 32`. The API validates email settings at startup. Configure SMTP or SendGrid so registration and OTP can work. Google OAuth, SePay, and S3 storage require separate configuration when enabled.
3. Set `NEXT_PUBLIC_API_URL=http://localhost:3000/api/v1` and `NEXT_PUBLIC_WS_URL=http://localhost:3000` in both frontend files. Set both mock flags to `false`. Set `NEXT_PUBLIC_CUSTOMER_APP_URL=http://localhost:3001` in the restaurant app and check that the API's customer URL, tenant URL, and CORS origins match your local ports.
4. Start the data services and apply the checked-in migrations:

   ```sh
   docker compose --env-file source/docker/.env -f source/docker/docker-compose.yaml up -d postgres redis
   pnpm --filter @app/api prisma:generate
   pnpm --filter @app/api prisma:migrate:deploy
   ```

5. Open three terminals at the repository root:

   ```sh
   pnpm --filter @app/api start:dev
   pnpm dev:web-customer
   pnpm dev:web-tenant
   ```

| Service | Local URL |
| --- | --- |
| Customer app | [localhost:3001](http://localhost:3001) |
| Restaurant app | [localhost:3002](http://localhost:3002) |
| API health | [Liveness](http://localhost:3000/health) · [Database and Redis readiness](http://localhost:3000/api/v1/health/ready) |
| Swagger UI | [localhost:3000/api-docs](http://localhost:3000/api-docs) |

For an end-to-end check, register an owner, create a menu and table, then open the generated QR link as a guest. Place an order using a configured payment method and follow it from the restaurant or kitchen workspace.

## Repository layout

| Path | Contents |
| --- | --- |
| [`source/apps/api`](source/apps/api/) | NestJS REST API, Socket.IO gateways, Prisma schema and migrations |
| [`source/apps/web-customer`](source/apps/web-customer/) | Guest-facing mobile web app |
| [`source/apps/web-tenant`](source/apps/web-tenant/) | Owner, waiter, and kitchen workspaces |
| [`source/packages/ui`](source/packages/ui/) | Shared UI components |
| [`source/docker`](source/docker/) | Local PostgreSQL and Redis configuration |
| [`docs`](docs/) | Setup, architecture, API, and contribution guides |

## Development

```sh
pnpm --filter @app/api test
pnpm type-check:web-customer
pnpm type-check:web-tenant
```

[Detailed setup](docs/common/SETUP.md) · [API reference](docs/common/OPENAPI.md) · [Contributing](docs/common/CONTRIBUTING.md) · [Deployment](docs/backend/deployment.md) · [MIT License](LICENSE)
