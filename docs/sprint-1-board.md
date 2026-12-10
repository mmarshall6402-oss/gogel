# Sprint 1 (Week 1): Foundations

Goal: a deployed, tested, observable skeleton. No AI yet — RAG on a broken foundation is wasted work.
Process template: **Agile** (User Story / Task, Story Points). Points are effort, not hours.

| # | Story | Pts | Acceptance criteria |
|---|---|---|---|
| 1 | **Set up Azure DevOps project** | 1 | Repo created; `main` has branch policy: PR required, 1 build must pass; Sprint 1 iteration exists |
| 2 | **Scaffold solution** | 2 | `DashLedger.Api` (ASP.NET Core), `DashLedger.Core` (no framework deps), `DashLedger.Tests` (xUnit); `dotnet build` + `dotnet test` green; `.gitignore`, `.editorconfig` |
| 3 | **Domain model: Shift, Expense, Mileage** | 3 | Entities in `Core`; money as `decimal`, never `double`; dates as `DateOnly`; validation rejects negative amounts |
| 4 | **Tax calculator (TDD)** | 5 | Pure functions in `Core`: SE tax = net × 0.9235 × 15.3% (SS portion capped at wage base); mileage deduction = miles × rate; rates/thresholds come from config per tax year, not hardcoded; ≥10 xUnit cases incl. zero income, loss, wage-base cap |
| 5 | **EF Core + local Postgres** | 3 | `DbContext` + first migration; Postgres via `docker compose`; connection string from user-secrets, never committed |
| 6 | **Shifts CRUD endpoints** | 3 | `GET/POST /shifts`, `GET /shifts/{id}`; 400 on invalid input, 404 on missing; integration test with `WebApplicationFactory` |
| 7 | **Bicep: core infra** | 5 | `main.bicep` deploys App Service (Linux, B1), Postgres Flexible Server (Burstable B1ms), Key Vault, App Insights; app reads DB secret via managed identity + Key Vault reference; `az deployment group what-if` clean |
| 8 | **Pipeline: build → test → deploy** | 3 | `azure-pipelines.yml`: PR runs build + test only; merge to `main` deploys; test failure blocks deploy; service connection uses workload identity federation (no stored secrets) |
| 9 | **App Insights + alert** | 2 | Request telemetry visible; alert fires when 5xx rate > 5% over 5 min; verified with a deliberate failing endpoint, then removed |

**Total: 27 pts.** Realistic solo velocity is ~15–20/week while you learn the tools. If behind on day 4, push #9 to Sprint 2 — don't cut #4's tests.

## Rules for the sprint

- One branch + one PR per story. Title format: `#<id> <story title>`. Link the work item.
- PR description: what changed, how you tested it, what you're unsure about.
- Day 5: write a 1-page "how a request flows" doc from memory, then check it against the code.

## Watch-outs

- **Cost:** Postgres Flexible Server bills while running. Stop it when not working (`az postgres flexible-server stop`), or use the Azure for Students credit and set a budget alert.
- **Tax rates change yearly** (mileage rate, SS wage base). Store them per year in config; verify against irs.gov each January.
- **Don't let EF types leak into `Core`.** Keeps the tax math testable without a database.
