# StockPulse

StockPulse is a personal finance dashboard for people who track money across multiple accounts. Record income and expenses, review spending by category and compare activity across date ranges.

## Features

- Filter the dashboard by account and date. Review income, expenses and net activity in charts and summary cards.
- Create, edit and bulk-delete accounts, categories and transactions. Assign categories and record payees and notes.
- Map CSV columns to date, amount and payee, then choose a destination account. The importer expects dates in `yyyy-MM-dd HH:mm:ss` format and numeric amounts.
- Connect a US Plaid Sandbox institution to import data. Disconnecting removes linked accounts and their associated transactions.
- Start Lemon Squeezy checkout or open an existing subscription's customer portal. The interface uses subscription status to gate CSV uploads, bank linking and chart choices.

## Architecture

Next.js 14 App Router serves React 18 pages and a Node.js Hono API under `/api`. Clerk handles sign-in and session identity. The typed Hono client calls route handlers that use Zod validation and Drizzle ORM with Neon PostgreSQL. Transactions belong to accounts and optionally reference categories. Amounts use integer thousandths of a currency unit.

TanStack Query manages server data and cache invalidation. Zustand controls sheets and modals. The TypeScript UI uses Tailwind CSS, Radix primitives, React Hook Form, TanStack Table and Recharts.

```text
app/
  (auth)/           Clerk sign-in and sign-up
  (dashboard)/      Overview, accounts, categories, transactions and settings
  api/[[...route]]/ Hono router and endpoint modules
components/         Shared filters, tables, charts and UI primitives
features/           Domain components, mutations, queries and state
hooks/              Shared interaction hooks
providers/          Query client and sheet mounting
db/                 Neon connection and Drizzle schema
drizzle/            SQL migrations and snapshots
lib/                API client, billing setup and formatting helpers
public/             Static assets
scripts/            Database utilities
middleware.ts       Clerk request middleware
```

## Getting started

Use Node.js 20 and Bun 1.1.x with the checked-in binary lockfile. From the repository root in PowerShell, run

```powershell
bun install --frozen-lockfile
Copy-Item .env.example .env.local
```

Skip the copy if you already have local settings. Configure a Clerk development application and a dedicated Neon development database. Set the Clerk paths to match the routes below. Configure Lemon Squeezy with test credentials because the shared API router initializes its SDK on import.

Review the SQL in `drizzle/` and confirm the database target before running the following commands against a new development database.

```powershell
bun run db:migrate
bun run dev
```

Open [localhost:3000](http://localhost:3000), sign in and create an account. To try billing, configure a signed webhook for `subscription_created` and `subscription_updated` at `/api/subscriptions/webhook` on a reachable test origin.

## Environment variables

Only variables beginning with `NEXT_PUBLIC_` belong in browser bundles. Keep other values on the server. Both Next.js and Drizzle use `.env.local`.

| Variable | Required for | Purpose |
| --- | --- | --- |
| NEXT_PUBLIC_APP_URL | Core | Application origin without a trailing slash |
| NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY | Core | Clerk browser key |
| NEXT_PUBLIC_CLERK_SIGN_IN_URL | Local auth routes | `/sign-in` |
| NEXT_PUBLIC_CLERK_SIGN_UP_URL | Local auth routes | `/sign-up` |
| CLERK_PUBLISHABLE_KEY | API authentication | Same publishable key for Hono |
| CLERK_SECRET_KEY | Core | Clerk server authentication |
| DATABASE_URL | Core | Neon PostgreSQL connection string |
| PLAID_CLIENT_TOKEN | Optional bank import | Plaid client ID |
| PLAID_SECRET_TOKEN | Optional bank import | Sandbox secret |
| LEMONSQUEEZY_API_KEY | API initialization | Lemon Squeezy API key |
| LEMONSQUEEZY_STORE_ID | Checkout | Test store ID |
| LEMONSQUEEZY_PRODUCT_ID | Checkout | Variant ID passed to createCheckout |
| LEMONSQUEEZY_WEBHOOK_SECRET | Billing events | Webhook signing secret |
| SEED_USER_ID | Optional destructive seed only | Development Clerk user ID |

## Scripts and verification

| Command | Effect |
| --- | --- |
| `bun run dev` | Start development server |
| `bun run lint` | Run Next.js ESLint checks |
| `bun run build` | Create a production build. Inter requires access to Google Fonts at build time. |
| `bun run start` | Serve the production build |
| `bun run db:generate` | Generate migrations from schema changes |
| `bun run db:migrate` | Apply pending migrations |
| `bun run db:studio` | Open Drizzle Studio |
| `bun run db:seed` | **Deletes transactions, accounts and categories across all users** before inserting sample rows. Use only on a disposable database. |

Run `bunx tsc --noEmit` for a separate type check. There is no automated test suite or deployment workflow. For a manual smoke test, create a category and a dated expense, filter the dashboard to its account and date, then edit the amount and verify the totals.

## Current limitations

Use synthetic data for demos. Plaid runs in Sandbox and imports at connection time. There is no scheduled bank refresh. Before using real financial data, restrict the connected-bank response to public fields, protect stored bank tokens, validate ownership of linked account and category IDs on transaction writes and enforce paid entitlements on the server. Review locked dependencies before deployment.

## License and attribution

Based on [code-with-antonio/nextjs-finance-saas](https://github.com/code-with-antonio/nextjs-finance-saas), originally scaffolded with Create Next App. This checkout contains no project license. Confirm redistribution rights before publishing a copy. Third-party dependencies retain their respective licenses.
