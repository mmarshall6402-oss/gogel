# DashLedger: alliant stack alignment

The original plan covered about half of what alliant uses. This is the gap analysis and the upgraded plan.

## Their stack vs. DashLedger

| Their tool | Status | Fix |
|---|---|---|
| C# / ASP.NET Core / EF Core | ✅ | — |
| Angular | ✅ | — |
| Entra ID | ✅ | — |
| App Service, Key Vault | ✅ | — |
| Azure DevOps | ⚠️ pipelines only | Also use Repos, Boards, PRs |
| Postgres | ✅ | Docker locally, Supabase in prod (budget call; same Postgres major version in both) |
| Microsoft Foundry (formerly Azure AI Foundry) / Azure OpenAI | ✅ | — |
| Azure AI Search (RAG) | ❌ | **Biggest gap.** Their agents retrieve answers from documents |
| Copilot Studio + Power Automate | ⚠️ | Licensing-dependent |
| Infrastructure as code | ❌ | Bicep |
| Monitoring | ❌ | Application Insights |
| Testing | ❌ | xUnit |
| GitHub Copilot | ❌ | Free via GitHub Education |

## Upgraded build

1. **Core app** — shifts, expenses, tax math. C# API, EF Core on Azure Postgres, Angular UI, xUnit on the tax calculations.
2. **RAG agent** — index Schedule C instructions, Pub 334, Pub 463 in Azure AI Search. Foundry agent answers "can I deduct my hot bag?" with a citation, and calls your API for "what do I owe this quarter?" (docs + tools + guardrails).
3. **Receipts** — Document Intelligence receipt model.
4. **Infra** — every resource in Bicep, deployed by an Azure DevOps pipeline (build → test → deploy). Work tracked on Boards in 2-week sprints, every change merged via PR.
5. **Ops** — Application Insights + one alert (API 5xx rate spike).
6. **Copilot Studio** — Teams agent in front of the API if TSU/trial access exists; otherwise skip.

## What actually matters

- Reading C# you didn't write — first tickets will be in their codebase.
- Clean PRs: small, clear description, tests included.
- Explaining your system without notes: request flow, auth, where secrets live, failure modes.

Type the core yourself. Copilot only for boilerplate you already understand.

## Cert order

Azure shop → take **AZ-900** (or **AI-900**) before AWS SAA.

Phase 1 plan: [`phase-1.md`](phase-1.md) · importable CSV: [`phase-1-board.csv`](phase-1-board.csv)
