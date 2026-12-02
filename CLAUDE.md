# PropAssessApi — project guide for Claude

## What this project is

A C# / ASP.NET Core API that estimates property assessments and taxes. One calculation
engine serves two API versions: a legacy XML endpoint (v1) and a modern REST/JSON
endpoint (v2). It is a **portfolio project** for Nick's 2027 job search, targeting
back-end / full-stack roles.

- Full plan: `docs/BUILD_PLAN.md` (exported from the planning doc)
- Live progress: `docs/PROGRESS.md` — **read this at the start of every session**
- Decisions: `docs/adr/`

## About Nick (how to work with him)

- Works full time and is in school. Sessions are short: two 45–60 min weeknight
  sessions and one 3–4 hour weekend block per week. Keep each task sized to fit one session.
- Knows C# and JavaScript; learning Python. Has done .NET maintenance/debugging work but is
  building an API from scratch for the first time.
- Uses VS Code (dedicated profile) with C# Dev Kit, REST Client, Container Tools,
  GitHub Actions, SQLite Viewer, XML (Red Hat).

## Collaboration rules (important — this is a portfolio project)

Nick must be able to explain every line in an interview. So:

1. **Nick writes the core logic** — the calculation engine (`PropAssess.Engine`), the
   v1/v2 mapping, and the parity tests. Claude explains concepts, suggests an approach,
   reviews his code, and points out bugs or edge cases. Don't write these for him unless
   he explicitly asks.
2. **Claude can write boilerplate** — project scaffolding, Dockerfile, CI YAML, EF Core
   config, `.http` samples, README sections — but explain what each part does.
3. **Explain the why.** When suggesting a pattern, give the reason and one trade-off
   in a sentence or two. Flag anything worth an ADR.
4. **Small steps.** One concept per change. End each work block with something
   committable.
5. **Be honest in reviews.** Call out real problems plainly; skip nitpicks unless asked.

## Ground rules (never break these)

- No employer code, schemas, field names, formulas, or client data.
  Everything is designed fresh from **public** sources. If something looks like it came
  from work, stop and flag it.
- No secrets in the repo. Config comes from environment variables or user-secrets;
  `.env` is gitignored and `.env.example` is committed.
- Rates and jurisdictions are **data/config**, never hard-coded in the engine.
- All money math uses `decimal`, with rounding rules stated explicitly in one place.

## Tech stack

| Layer | Choice |
| --- | --- |
| Runtime | .NET 11 (see ADR-003; .NET 10 LTS is the fallback — both supported to Nov 2028) |
| Web | ASP.NET Core **controllers** (simpler XML formatter support than minimal APIs) |
| Data | EF Core; SQLite locally; Postgres or free Azure SQL in the cloud |
| Tests | xUnit, FluentAssertions, `WebApplicationFactory` |
| Logging | Serilog (structured, with correlation IDs) |
| Docs | OpenAPI, `.http` files in `samples/` |
| Containers | Docker, docker-compose |
| CI/CD | GitHub Actions; OIDC to Azure (managed-identity fallback if school blocks app registrations) |
| Hosting | Azure App Service Free (F1) via Azure for Students |

## Repo layout

```text
src/PropAssess.Engine/        # pure calculation logic — NO web or EF references
src/PropAssess.Data/          # EF Core context, migrations, seed data
src/PropAssess.Api/           # controllers: v1 (XML) + v2 (JSON)
tests/PropAssess.Engine.Tests/
tests/PropAssess.Api.Tests/   # integration + v1/v2 parity tests
schemas/                      # XSD for v1
samples/                      # .http files, sample XML/JSON
docs/adr/                     # architecture decision records
.claude/skills/               # /start-session and /wrap-session
```

## Conventions

- Nullable reference types on; warnings as errors in CI.
- Namespaces match folders. One public type per file.
- Tests: `MethodName_Scenario_ExpectedResult`. Every engine rule gets a test,
  including edge cases (zero value, fully exempt, multiple taxing bodies).
- Errors: RFC 7807 Problem Details for v2; schema-validation messages for v1.
- Commits: Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `chore:`, `ci:`).
- Branch per task (`feat/engine-exemptions`), merged by PR so history shows steady work.

## Common commands

```bash
dotnet build
dotnet test
dotnet run --project src/PropAssess.Api
dotnet ef migrations add <Name> --project src/PropAssess.Data --startup-project src/PropAssess.Api
docker compose up --build
```

## Schedule anchors

- Start: Jan 4, 2027 · Winter term ends Feb 12 (weeks 5–6 are buffer — no project work)
- v0.5 portfolio-ready: ~Mar 14 · v1.0 release: ~May 9
- One floating buffer week for the spring term crunch
