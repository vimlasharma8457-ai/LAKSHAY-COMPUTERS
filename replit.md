# Lakshay Computers

A payment tracking and invoice app for Lakshay Computers shop — tracks customer dues, received amounts, and pending balances, with WhatsApp messaging and printable invoices.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm --filter @workspace/lakshay-computers run dev` — run the frontend
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite (wouter routing, shadcn/ui, Tailwind)
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI contract (source of truth)
- `lib/db/src/schema/customers.ts` — DB schema: customers, description_items, payments tables
- `artifacts/api-server/src/routes/customers.ts` — Customer/item/payment CRUD routes
- `artifacts/api-server/src/routes/summary.ts` — Business summary stats route
- `artifacts/lakshay-computers/src/` — React frontend

## Architecture decisions

- Amounts (totalAmount, receivedAmount, pendingAmount) are computed server-side at query time by summing DB rows — not stored as columns, so always accurate
- WhatsApp integration uses wa.me deep links (no API key needed) — opens WhatsApp with pre-filled message
- Permanent WhatsApp number (9950404082) always gets a message; recipient number is optional per payment
- Invoice page uses `@media print` CSS to show only the 5 required fields when printing
- Payment methods enum: PhonePe, Paytm, Cash, Cheque, Other

## Product

- Dashboard with business-wide financial summary and recent payments feed
- Customer list with live amount summaries (searchable)
- Customer detail: add description items (increase total), record payments (increase received), delete either
- WhatsApp message triggered after recording payment — dual send to permanent + recipient number
- Clean printable invoice: Name, Code, Total Amount, Received Amount, Pending Amount only

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Always run `pnpm --filter @workspace/api-spec run codegen` after changing `openapi.yaml`
- The `numeric` columns in Postgres come back as strings — use `parseFloat()` before arithmetic
- Do NOT restart the frontend workflow while the design subagent is running

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
