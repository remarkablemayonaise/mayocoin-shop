# MayoCoin Shop deployment

## Production layout

Backend:

    /opt/mayocoin-shop

Frontend:

    /var/www/mayocoin-shop

Database:

    /var/lib/mayocoin-shop/shop.db

Environment file:

    /etc/mayocoin-shop/shop.env

Systemd unit:

    /etc/systemd/system/mayocoin-shop.service

Caddy configuration:

    /etc/caddy/Caddyfile

## Backend requirements

The production service currently uses:

- Node.js v22.24.0
- `node --experimental-sqlite`
- systemd
- Caddy 2.x
- SQLite via Node's built-in `node:sqlite`

The service listens only on:

    127.0.0.1:3200

Caddy exposes the public HTTP/API endpoints.

## Configuration

Start from:

    shop.env.example

The real production environment file must remain outside Git:

    /etc/mayocoin-shop/shop.env

It contains credentials and other production secrets.

Never commit:

- Stellar secret keys
- Printful API tokens
- SMTP passwords
- customer data
- production environment files
- database files

## Database

The production SQLite database is:

    /var/lib/mayocoin-shop/shop.db

The database is application state, not source code, and must therefore be
backed up separately from Git.

Do NOT commit `shop.db` to this repository.

Before relying on a database backup, verify it independently with SQLite's
integrity check.

The application initializes and upgrades its database schema from `server.js`,
so a fresh database can be structurally recreated by the application. A
production restore, however, should restore the backed-up database because it
contains live orders, payments, fulfilment state, and recovery state.

## Recovery outline

1. Install the required Node.js version.
2. Clone this repository.
3. Install backend dependencies from `shop/package-lock.json`.
4. Deploy `shop/server.js` and its local dependencies.
5. Deploy the contents of `shop-web/` to `/var/www/mayocoin-shop`.
6. Create `/etc/mayocoin-shop/shop.env` from `shop.env.example`.
7. Restore the production SQLite database to `/var/lib/mayocoin-shop/shop.db`.
8. Install `mayocoin-shop.service`.
9. Add the shop Caddy configuration.
10. Validate Caddy configuration.
11. Start the backend.
12. Check `/api/health`.
13. Verify the public shop.
14. Confirm payment and fulfilment configuration before enabling live payments.

## Wallet-test

The live Caddy configuration also contains:

    /wallet-test/* -> 127.0.0.1:8765

That is a separate wallet-test deployment and is intentionally not part of
the shop backend/frontend deployment described here.
