# ShopLedger

ShopLedger is a small Node.js and Express app for exploring a legacy shop ledger. It has a browser interface and a JSON API for products, orders, customer balances, and reports. This fork is a workshop project, not a production billing system.

## Run it locally

From the repository root, with Node.js and npm installed:

```sh
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000). Set the `PORT` environment variable to use a different port. No separate database server is needed: the app reads and writes [`data/db.json`](data/db.json). Use a disposable checkout or back up that file before experimenting with orders and balances.

## Find your way around

| Path | What it contains |
| --- | --- |
| [`server.js`](server.js) | Express entry point, static files, API routes, and printable HTML invoices |
| [`public/`](public/) | Browser interface |
| [`routes/`](routes/) | Product, order, customer, and report handlers |
| [`lib/`](lib/) | Pricing, inventory, customer balances, invoicing, and storage logic |

For a quick smoke check, open the dashboard and verify that the product list loads. You can also request `GET /api/products` directly. The `npm test` script is a placeholder and exits with an error; there is no automated test suite configured here.
