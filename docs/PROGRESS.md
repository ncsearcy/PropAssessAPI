# Progress tracker

Claude reads this at the start of each session and updates it at the end (`/wrap-session`).
Tick items as they're merged. Hours are estimates from the plan vs. actuals logged.

**Status:** In progress (early start, ahead of the Jan 4 plan) · **Current week:** 1 · **Hours logged:** 1 / 69–86

## Week 1–2 · Jan 4 – Jan 17 · Setup + domain design (est. 8–10 h)

- [ ] Install .NET SDK, Docker Desktop, `dotnet-ef`; confirm VS Code extensions in project profile
- [x] Create GitHub repo, `.gitignore`, `.editorconfig`, MIT license, README from template (stub)
- [ ] Solution + projects (`Engine`, `Data`, `Api`, two test projects) building cleanly
- [ ] `.vscode/extensions.json` and `launch.json` committed
- [ ] Research one public jurisdiction's assessment/tax rules; note sources in `docs/`
- [ ] Domain models: Property, Jurisdiction, TaxingBody, AssessmentRequest, AssessmentResult
- [ ] ADR-001: why a separate engine library
- [ ] ADR-003: .NET 11 vs .NET 10 LTS

## Week 3–4 · Jan 18 – Jan 31 · Calculation engine (est. 10–12 h)

- [ ] Market value → assessed value (ratio)
- [ ] Exemptions → taxable value
- [ ] Tax per taxing body
- [ ] Credits → net tax
- [ ] Rounding rules centralized and documented
- [ ] 20+ unit tests incl. edge cases

## Week 5–6 · Feb 1 – Feb 14 · BUFFER (winter term ends Feb 12)

- No project work.

## Week 7–8 · Feb 15 – Feb 28 · v2 REST API (est. 9–11 h)

- [ ] `POST /api/v2/assessments` (computed on request)
- [ ] `GET /api/v2/jurisdictions`
- [ ] Request validation + Problem Details errors
- [ ] OpenAPI docs
- [ ] `.http` samples in `samples/`

## Week 9 · Mar 1 – Mar 7 · Docker + CI (est. 5–6 h)

- [ ] Dockerfile + docker-compose
- [ ] GitHub Actions: build, test, coverage badge

## Week 10 · Mar 8 – Mar 14 · MILESTONE v0.5 (est. 2–4 h)

- [ ] README first full pass
- [ ] Tag v0.5.0, pin repo on GitHub profile

## Week 11–12 · Mar 15 – Mar 28 · Persistence (est. 8–10 h)

- [ ] EF Core context, migrations, seed data
- [ ] `GET /api/v2/assessments/{id}` (save + retrieve)
- [ ] Integration tests with `WebApplicationFactory`

## Week 13–14 · Mar 29 – Apr 11 · v1 XML endpoint (est. 10–12 h)

- [ ] XSD schema in `schemas/`
- [ ] `POST /v1/assessments` with XML formatters
- [ ] Schema validation errors
- [ ] v1/v2 parity tests
- [ ] ADR-002: why keep a legacy XML version

## Week 15–16 · Apr 12 – Apr 25 · Production readiness (est. 8–10 h)

- [ ] API-key auth
- [ ] Serilog + correlation IDs
- [ ] `/health`
- [ ] Config via environment variables

## Week 17 · Apr 26 – May 2 · Azure deploy (est. 5–6 h)

- [ ] Budget alert (~$5) in Cost Management
- [ ] App Service F1; confirm .NET 11 runtime (else deploy container)
- [ ] OIDC deploy from GitHub Actions (managed-identity fallback)
- [ ] Smoke test live URL

## Week 18 · May 3 – May 9 · Docs + v1.0 (est. 4–5 h)

- [ ] Final README, architecture diagram, demo GIF
- [ ] Tag v1.0.0 with release notes

## Floating buffer week (spring term crunch)

- [ ] Used? Week: ___

---

## Session log

<!-- /wrap-session appends here, newest first -->
| Date | Hours | Done | Next | Blockers |
| --- | --- | --- | --- | --- |
| 2026-12-02 | 1 | Repo created and pushed (`81984e6`): `.gitignore` (BUILD_PLAN.md and `.env` ignored), `.editorconfig`, MIT license, `.env.example`, README stub. Docs cleaned up: naming, .NET 11, employer name removed from CLAUDE.md. | Commit `.vscode/extensions.json` + `launch.json` | None. `docs/architecture.md` is empty: add a placeholder line or remove it |
