# PropAssessApi

![License](https://img.shields.io/badge/license-MIT-blue)
![.NET](https://img.shields.io/badge/.NET-11-informational)

> **A C# API that estimates property assessments and taxes, with a legacy XML endpoint (v1) and a modern REST/JSON endpoint (v2) sharing one calculation engine.**

🚧 **Work in progress.** A first full version (v0.5) is planned for March 2027.

## Planned features

- **Calculation engine.** A standalone library: market value → assessed value → exemptions → tax per taxing body → credits → net tax.
- **Two API versions.** v1 takes XML and validates it against an XSD; v2 is REST/JSON. Parity tests check that both return the same results.
- **Jurisdiction config.** Rates and rules are stored as data, not hard-coded.
- **Production basics.** Validation with Problem Details errors, API-key auth, structured logging, a health check, Docker, CI/CD, and an Azure deployment.

## Tech stack

C# · ASP.NET Core · EF Core (SQLite) · xUnit · Docker · GitHub Actions · Azure App Service

## Data and disclaimer

Rates and rules come from public sources. Sample values are for demonstration only. This is not tax or financial advice.

## License

[MIT](LICENSE) © 2026 Nicholas Searcy
