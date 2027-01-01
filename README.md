# MayoCoin Shop

Buy MayoCoin merchandise and pay with MayoCoin, XLM or USDC on Stellar.

**Live shop:** https://shop.mayocoin.eu.org

> The shop is live. Treat changes to payments, orders, fulfilment and databases as production-sensitive.

## Repository layout

| Path | Contents |
| --- | --- |
| `shop/` | Production backend: API, payments, recovery and fulfilment |
| `shop-web/` | Production frontend |
| `deploy/` | Deployment guide, systemd unit, Caddy and environment examples |
| Root files | Earlier development code, demos and test scripts |

## Deployment

See [deploy/README.md](deploy/README.md) for requirements, server layout and recovery steps.

The repository may differ from what is deployed, so check the live server before changing anything.

## Secrets and data

Never commit Stellar secret keys, Printful tokens, SMTP passwords, environment files, databases or customer data.

## Tests

The standalone `*-tests.js` scripts are not yet wired into `npm test`. Check that they cannot reach the live database or mainnet credentials before running them.

## Outstanding work

See [NIGGLES.md](NIGGLES.md).
