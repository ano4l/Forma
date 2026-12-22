# Forma

**Open source for custom business applications.**

Forma is VirtuKey Technologies' contribution to business software: a practical
foundation for the document and receivables workflows that many businesses need.
Use the source, adapt it to your operations, and contribute improvements that
help the next business start further ahead.

The project is available under the [MIT licence](LICENSE), including commercial
use and modification under its terms. You can browse and clone it directly.
For access and setup guidance, [request free access through VirtuKey](https://www.virtukey.co.za/products/forma#forma-access).

## What the project delivers

- Application source for quotes, invoices, payment records and receipts, connected through a shared document ledger.
- Branded PDF output, configurable templates and document history.
- Customer and product records, recurring invoice schedules and document lifecycle controls.
- Receivables reports and CSV exports for reviewing and moving business data.
- A responsive, installable web interface with a local SQLite mode.
- Configuration examples, hosted adapters and deployment, operations and data-migration documentation.

These building blocks can support custom workflows, templates, reporting and
integrations. They are a starting point for a business application; each
deployment still needs configuration and verification for its intended use.

## Run locally

Use Node.js 22 or 24, as specified by the supported range in `package.json`.

```sh
git clone https://github.com/ano4l/Forma.git
cd Forma
npm ci
npm start
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

The default local mode uses SQLite and creates a local database file. Local
database files, uploads and secrets are excluded by `.gitignore`. Optional
settings can be placed in `.env.local`; configuration examples are provided in
`.env.example` and `.env.production.example`.

## Deployment and integration

Hosted authentication, storage, payments and email require their own configured
services and deployment checks. Source availability does not include managed
hosting or a configured production service.

- [Deployment and configuration](docs/deployment.md)
- [Operations and release checks](docs/operations.md)
- [Data migration and recovery](docs/data-migration.md)
- [Current implementation and verification status](PROGRESS.md)

## Contribute

Useful contributions include workflow fixes, document templates, reporting,
accessibility, clearer setup instructions and tests. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the contribution process.

```sh
npm run build
npm test
```

## Licence

[MIT](LICENSE). Copyright (c) 2026 VirtuKey Technologies.
