<!--
  README TEMPLATE — how to use it
  1. Copy this file into the repo root as README.md.
  2. Replace every [BRACKETED] placeholder.
  3. Delete any section that doesn't apply (e.g., "Live demo" for a library).
  4. Delete this comment block.
  Rule of thumb: a reviewer should know what this is, why it matters, and how to
  run it within 60 seconds of landing on the page.
-->

# [Project Name]

[![CI](https://github.com/[USERNAME]/[REPO]/actions/workflows/ci.yml/badge.svg)](https://github.com/[USERNAME]/[REPO]/actions/workflows/ci.yml)
![Coverage]([COVERAGE_BADGE_URL])
![License](https://img.shields.io/badge/license-MIT-blue)
![[Primary language]](https://img.shields.io/badge/[LANGUAGE]-[VERSION]-informational)

> **[One sentence: what it does and who it's for.]**
> Example: *A C# API that estimates property assessments and taxes, with a legacy XML endpoint and a modern REST/JSON endpoint sharing one calculation engine.*

**Live demo:** [URL] · **API docs:** [URL to Swagger/Scalar] · **Demo video:** [URL]

![Screenshot or demo GIF](docs/images/[demo].gif)

---

## Why I built this

[2–4 sentences. The real-world problem this models, and what skill you set out to
show. Tie it to your experience without naming employers or using their data.]

Example: *Integration teams often have to support legacy XML clients and modern REST clients at the same time. I built this to show how one engine can serve both safely, with tests proving the two versions agree.*

## Features

- **[Feature]** — [what it does / why it matters]
- **[Feature]** — [what it does / why it matters]
- **[Feature]** — [what it does / why it matters]
- **[Feature]** — [what it does / why it matters]

## Tech stack

| Layer | Technology |
| --- | --- |
| Language / framework | [e.g., C#, ASP.NET Core] |
| Data | [e.g., EF Core, PostgreSQL] |
| Testing | [e.g., xUnit, FluentAssertions] |
| Infrastructure | [e.g., Docker, Azure App Service, Bicep] |
| CI/CD | [e.g., GitHub Actions] |

## Architecture

![Architecture diagram](docs/images/architecture.png)

[2–3 sentences walking through the diagram: the main components and how a
request flows through them.]

```text
[Optional: short repo tree showing the main folders]
src/
  [Project].Core/      # [purpose]
  [Project].Api/       # [purpose]
tests/
  [Project].Tests/     # [purpose]
```

## Getting started

### Prerequisites

- [e.g., .NET SDK 10.x]
- [e.g., Docker Desktop]
- [Any API keys or accounts — and how to get free ones]

### Run with Docker (fastest)

```bash
git clone https://github.com/[USERNAME]/[REPO].git
cd [REPO]
docker compose up
```

Then open [http://localhost:[PORT]/[docs-path]](http://localhost:[PORT]/[docs-path]).

### Run locally

```bash
[restore/install command]
[migration or setup command, if any]
[run command]
```

### Configuration

| Variable | Description | Default |
| --- | --- | --- |
| `[VAR_NAME]` | [what it controls] | `[default]` |
| `[VAR_NAME]` | [what it controls] | `[default]` |

Copy `.env.example` to `.env` and fill in values. **Never commit real secrets.**

## Usage

[Show the single most important thing the project does, with a real example.]

**Request**

```http
POST /api/v2/[resource]
Content-Type: application/json
X-Api-Key: [your-key]

{
  "[field]": "[value]"
}
```

**Response**

```json
{
  "[field]": "[value]"
}
```

More examples: [`samples/`](samples/)

## Testing

```bash
[test command]
```

[One line on what's covered, e.g., "Unit tests cover the calculation engine;
integration tests cover every endpoint; parity tests confirm v1 and v2 agree."]

## Key decisions

The trade-offs I made and why. Full write-ups are in [`docs/adr/`](docs/adr/).

| Decision | Why | Trade-off |
| --- | --- | --- |
| [e.g., Engine as a separate library] | [reason] | [what you gave up] |
| [e.g., `decimal` for all money math] | [reason] | [what you gave up] |
| [e.g., OIDC for Azure deploys] | [reason] | [what you gave up] |

## Roadmap

- [x] [Shipped feature]
- [x] [Shipped feature]
- [ ] [Planned feature]
- [ ] [Planned feature]

## What I learned

- [A concrete technical lesson — something that surprised you or changed how you'd build it.]
- [A second lesson.]
- [What you'd do differently next time.]

## Data and disclaimer

[Where any data comes from (public source + link), and any limits.]
Example: *Rates are sample values based on public sources and are for demonstration only. This is not tax or financial advice.*

## License

[MIT](LICENSE) © [Year] [Your Name]

## Contact

**[Your Name]** — [Back-end / full-stack developer] · [Milwaukee, WI]
[Portfolio URL] · [GitHub profile URL] · [Email or contact link]
