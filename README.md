# KazaLoc

Multi-tenant rental management SaaS for small landlords, built for shared housing (colocation)
in France and its overseas regions. Started in La Réunion.

**Live:** [kazaloc.fr](https://www.kazaloc.fr) · Paid plans with a 14-day free trial · First paying customer: a landlord managing 6 properties / 13 units

> This repository is a showcase. The product source code stays private because it is a commercial product.
> The app is in French. Happy to walk through the code in an interview.

## The problem

Small landlords run their rentals in Excel: rent tracking, receipts, rent reviews, reminders.
It takes hours each month and legal documents are easy to get wrong.
KazaLoc replaces that spreadsheet with an app a non-technical owner can use alone.

## What it does

- **Properties, units, tenants, leases**: one unit = one tenant = one individual lease
- **Monthly rent schedule** generated automatically, payment tracking and reminders
- **Legal rent receipts** generated from a compliant template (French decree 2015-587)
- **Rent review** based on the official INSEE index, never a home-made formula
- **E-signature** of leases (Yousign) and secure document storage
- **AI assistants** (legal Q&A with sources, finance and task helpers): they draft, a human validates before anything is sent
- **Tenant portal** to report issues and access documents
- **Subscriptions** with Stripe, quotas enforced in the database
- **Excel import** so a new landlord can bring an existing spreadsheet

## Stack

| Layer | Tech |
|---|---|
| Front end | React 18, Vite 6, TypeScript strict, Tailwind CSS |
| Back end | Supabase: Postgres, Auth, Storage, 16 Edge Functions (Deno), Paris region |
| Payments | Stripe subscriptions and webhooks |
| Email / signature | Resend, Yousign |
| AI | Gemini (sourced legal assistant) |
| Tests | Vitest + Testing Library (120+ test files), Playwright end-to-end |
| Ops | Vercel, GitHub Actions (encrypted daily backup, restore tested) |

## Engineering choices

- **Tenant isolation in the database**: every business table has Row Level Security
  (`auth.uid() = user_id`), verified in production.
- **Paywall and quotas enforced by Postgres triggers**, not only hidden in the UI.
- **No hand-written legal logic**: receipts, rent reviews and charges follow official templates and indexes.
  The risky calculation (charge regularisation) is isolated and covered by tests on real cases.
- **Human in the loop**: any write on real customer data or any real email to a tenant needs explicit approval.
- **Built with AI agents, verified like production**: each increment must pass build, typecheck, lint
  and tests before merge, and deployed Edge Functions are checked after each merge.

## Author

Built by **Tom Bax**, AI automation developer based in Perth, WA.
[baxia.fr](https://baxia.fr) · tom@baxia.fr · Also see [1minpro](https://github.com/tom-bax/1minpro)
