# Contributing to Forma

Forma shares reusable business workflows so that useful improvements can benefit
more than one implementation. Contributions to code, templates, reports,
accessibility, tests and documentation are welcome.

## Report an issue

Use the repository's [issues](https://github.com/ano4l/Forma/issues). Describe the
business workflow, the expected result, what happened instead and a minimal
reproduction. Include your Node.js version and whether you used local SQLite or
a hosted backend. Use synthetic examples rather than real invoices, customer
details, credentials or database exports.

## Propose a change

1. For a substantial change, open an issue describing the problem and proposed scope.
2. Fork the repository and create a branch for one focused improvement.
3. Keep existing document history, monetary calculations and data boundaries intact.
4. Add meaningful tests for changed behavior and update the relevant documentation.
5. Run the syntax build and tests, then open a pull request explaining the result and how you checked it.

```sh
npm ci
npm run build
npm test
```

Use the supported Node.js range in `package.json`. A local build does not verify
hosted providers: describe any integration checks separately and say what still
needs configuration or testing.

Do not commit local databases, uploads, generated backups or secrets. Report
sensitive security issues through the private contact route on the
[VirtuKey website](https://www.virtukey.co.za/#enquire), without posting sensitive
details in a public issue.

## Licence

Contributions are provided under the project's [MIT licence](LICENSE). Submit
only work you have the right to contribute, and preserve applicable third-party
notices.
