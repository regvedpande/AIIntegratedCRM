# AI Integrated CRM

**.NET · Blazor · EF Core · Applied AI**

A layered customer relationship management portfolio project exploring AI assistance alongside business workflows, with separate API, domain, application, infrastructure and presentation projects.

## Architecture

```mermaid
flowchart LR
  UI[Blazor UI] --> API[API]
  API --> APP[Application]
  APP --> DOM[Domain]
  INF[Infrastructure] --> APP
  INF --> DB[(Database)]
  INF --> AI[AI service]
```

| Area | Source |
| --- | --- |
| API | [API project](src/AIIntegratedCRM.API) |
| Business logic | [Application](src/AIIntegratedCRM.Application) |
| Domain | [Domain](src/AIIntegratedCRM.Domain) |
| Persistence and integrations | [Infrastructure](src/AIIntegratedCRM.Infrastructure) |
| UI | [Blazor](src/AIIntegratedCRM.Blazor) |
| Tests | [Unit tests](tests/AIIntegratedCRM.UnitTests) |

## Run locally

Use the SDK specified in the project files. Copy configuration keys from [.env.example](.env.example) into your local environment; never commit live secrets. Inspect [docker-compose.yml](docker-compose.yml) for infrastructure dependencies.

```bash
dotnet restore AIIntegratedCRM.sln
dotnet build AIIntegratedCRM.sln
dotnet test tests/AIIntegratedCRM.UnitTests/AIIntegratedCRM.UnitTests.csproj
```

AI results and role/tenant enforcement should be independently validated before production deployment. Use synthetic customer data.
