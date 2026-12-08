# Finzy: AI-Assisted Personal Finance Dashboard

A personal finance web app built with Next.js: accounts and transactions, receipt scanning with Google Gemini, category budgets with alerts, charts and a monthly summary.

## Repository status

This repository holds the Next.js App Router pages and route handlers in `finzyy/code/app/`. The rest of the project is **not in the repository yet**: the shared UI components (`components/`), server actions (`actions/`), hooks (`hooks/`), category data (`data/`), the Prisma schema, the e-mail templates, the Inngest functions and `package.json`. The code here cannot be installed or run on its own until those files are added.

## Features in the code

| Feature | Where |
|---|---|
| Accounts with balances and an account chart | `app/(main)/account/[id]/`, `account/_components/account-chart.jsx` |
| Transaction table with filters, search and bulk delete | `account/_components/transaction-table.jsx` |
| Receipt scanning with Google Gemini (amount, date, category, merchant) | `transaction/_components/recipt-scanner.jsx` |
| Create and edit transactions | `transaction/_components/transaction-form.jsx` |
| Dashboard with account cards, budget progress and an overview | `dashboard/_components/` |
| Monthly summary with charts and filters | `summary/` |
| AI chat about your spending | `account/ai/_components/ai-chat.jsx` |
| Background jobs (budget alerts, monthly reports) | `app/api/inngest/route.js` (functions not included) |

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), React, Tailwind CSS, shadcn/ui, Recharts |
| Backend | Next.js server actions and route handlers |
| Database | PostgreSQL (Supabase) through Prisma |
| AI | Google Gemini API |
| Background jobs and e-mail | Inngest, React Email |
| Security | Arcjet rate limiting |

## Configuration used by the full project

The complete project reads these environment variables:

```bash
DATABASE_URL="postgresql://..."
GEMINI_API_KEY="your-gemini-api-key"
SUPABASE_URL="https://your-project.supabase.co"
SUPABASE_ANON_KEY="your-anon-key"
ARCJET_KEY="your-arcjet-key"
INNGEST_EVENT_KEY="your-inngest-key"
```

## License

MIT. See [LICENSE](LICENSE).

## Author

Sameeul Khondoker Jisan · [Portfolio](https://sameeulkhondokerjisan.github.io/my-portfolio/) · [LinkedIn](https://www.linkedin.com/in/mrkhondoker/)
