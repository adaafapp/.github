# ADAAF · أضعاف

Commerce infrastructure for merchants in Saudi Arabia and the wider region.
One platform for the storefront, checkout, payments, shipping and growth.

## What we build

- **Platform**: multi-tenant commerce core covering catalog, orders, checkout, payments, shipping, storefront themes and a visual design studio.
- **Merchant app**: native iOS and Android app for running a store on the move.
- **Developer surface**: REST API, webhooks and an MCP server, so anything a merchant can do in the dashboard can also be done in code.

## How we work

- TypeScript end to end. PostgreSQL with row-level security on every tenant table, deny by default.
- Tenant isolation is enforced in the database, not in the interface.
- Schema changes are forward-only migrations. Nothing is edited by hand.
- Changes are reviewed and checked before they reach production.

## Contact

- Engineering: developers@adaaf.sa
- Security reports: developers@adaaf.sa. Please do not open public issues for vulnerabilities.
- Website: https://adaaf.sa

Our source code is private. This organization is home to our team, our partners and the integrations we publish.
