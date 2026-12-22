# AGENTS.md

ASP.NET Core Blazor Web App (Interactive Server) URL shortener. Redis Stack (RediSearch + RedisJSON) is the only datastore, accessed with Redis.OM. Authentication uses Auth0.

## Layout
- `ShortenUrl/` – web app (net10.0, nullable enabled, implicit usings).
  - `Program.cs` – DI setup (`RedisConnectionProvider`, `IndexCreationService`, Auth0), Blazor pipeline, minimal endpoints `/Login`, `/Logout` and `/{url}` (resolves short URL, increments counter, redirects). Ends with `public partial class Program` for integration tests.
  - `Components/` – `App.razor`, `Routes.razor`, `Layout/MainLayout.razor`, and `Pages/` (`Home` (create), `MyUrl` (user list), `EditUrl`, `Stats`, `Privacy`, `Error`, `NotFound`).
  - `Models/` – `Urls` (Redis JSON document: Id, ShortenUrl, OriginalUrl, CreatedBy, VisitedCounter) and `TopUrl`.
  - `HostedServices/IndexCreationService.cs` – creates the RediSearch index on startup.
  - `Validators/` – `ValidUrlAttribute`, `ShortenExists` (uniqueness check against Redis).
  - `Utils/ClaimUtils.cs` – reads user identity from claims.
  - `wwwroot/lib/` – vendored Bootstrap and jQuery. Do not edit.
- `ShortenUrl.Test/` – xUnit tests using `Microsoft.AspNetCore.Mvc.Testing` (`TestLogin.cs`, `CookiesHelper.cs`). `ShortenUrl` exposes internals to this project.

## Commands
- Restore and build: `dotnet build`
- Test: `dotnet test` (CI runs a `redis:8-alpine` service on port 6379)
- Run: `dotnet run --project ShortenUrl`
- Full stack with Redis: `docker compose up --build` (app on port 8080)

## Configuration
- `RedisConnectionString` (env var or `ShortenUrl/appsettings.json`).
- `Auth0:Domain` and `Auth0:ClientId`.
- Do not commit real secrets; prefer environment variables or user secrets.

## Conventions
- Follow `.editorconfig`.
- Redis keys have the form `ShortenUrl.Models.Urls:{id}`. If `Urls` properties or indexed fields change, update the index definition in `IndexCreationService` and the README.
- CI (`.github/workflows/build.yml`) builds, tests, and builds or pushes the Docker image. Deployment targets: Docker, Heroku (`heroku.yml`, `app.json`).
