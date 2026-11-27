# Pinnacle

An invoice and revenue dashboard built on the [Next.js Learn dashboard course](https://nextjs.org/learn/dashboard-app), extended with charts, extra pages, sign-in and dark mode.

Try it: [scriblesean.github.io/Financial-Dashboard-with-Next.js](https://scriblesean.github.io/Financial-Dashboard-with-Next.js/) (demo sign-in: `user@nextmail.com` / `123456`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.jpg">
  <img alt="The overview page with revenue totals and a twelve-month revenue chart" src="docs/images/overview-light.jpg">
</picture>

## What it does

- Overview: collected and pending totals, invoice and customer counts, revenue charts and the latest invoices.
- Invoices: search, pagination, and create, edit and delete forms.
- Customers: a searchable list with each customer's invoice count and paid and pending totals.
- Analytics, budgets and reports pages. Reports downloads the invoice list as CSV.
- Light and dark themes, with a toggle in the header.

All data is the course's sample data. Without a database, every page reads it from `app/lib/placeholder-data.js` and creating, editing or deleting an invoice shows a read-only message.

![The invoices page showing sample invoices and a note that it is demo data](docs/images/invoices-light.jpg)

## Run locally

You need Node.js 18.17 or later.

```sh
npm ci
npm run dev
```

Open http://localhost:3000 and sign in with `user@nextmail.com` / `123456`.

To use Postgres instead of the sample data, copy `.env.example` to `.env.local`, set `POSTGRES_URL`, and run `npm run seed`. Invoice changes then save to the database.

## GitHub Pages build

`npm run build:static` builds a static copy into `out/`. It swaps server sign-in and invoice actions for client-only versions, so sign-in is demo only and invoice changes are disabled. The workflow in `.github/workflows/deploy-github-pages.yml` publishes it on each push to `main`.

## License

[MIT](LICENSE). The starter code comes from Vercel's [Next.js Learn course](https://github.com/vercel/next-learn), also under the MIT License.
