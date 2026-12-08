# C# interview template

ASP.NET Core controller-based API, using the .NET 11 SDK installed on this machine.
No third-party packages or database required.

Open `InterviewApi.sln` in Visual Studio, or build the solution from this folder:

```powershell
dotnet build .\InterviewApi.sln
```

## Start (PowerShell)

```powershell
cd csharp
dotnet run --no-launch-profile --urls http://localhost:5000
```

In another terminal:

```powershell
'{"name":"Practice"}' | curl.exe -i http://localhost:5000/api/items -H "Content-Type: application/json" --data-binary "@-"
pwsh -File .\smoke.ps1
```

The smoke script requires PowerShell 7. Alternatively, open `InterviewApi.http`
with your IDE's HTTP client (VS Code REST Client extension, if installed).

## Ready to extend

### Structure

```text
Controllers\
  HealthController.cs
  ItemsController.cs
Models\
  CreateItemRequest.cs
  Item.cs
Repositories\
  IItemRepository.cs
  InMemoryItemRepository.cs
Services\
  IItemService.cs
  ItemService.cs
Program.cs
ExternalApiClient.cs
```

Controllers handle HTTP requests, models define JSON contracts, services coordinate
operations, and repositories own storage. `Program.cs` only wires dependencies,
middleware, and controllers.
HTTP results preserve the existing response bodies and Location headers;
`[ApiController]` handles malformed JSON and model-binding failures with HTTP 400.

- `POST /api/items`: JSON `{"name":"Practice"}` returns 201 with
  `{"id":"...","name":"Practice","createdAt":"..."}` and a Location header.
- `GET /api/items/{id}`: retrieve the stored item; unknown IDs return 404.
- `DELETE /api/items/{id}`: remove an item; returns an empty 200 response even when already missing.
- `GET /health`: readiness check.
- Names are trimmed and must be 1-100 characters. Invalid requests return 400.
- Records provide request/response models; built-in `ILogger` writes to console.
- `IItemRepository` separates storage from routes. The singleton, thread-safe
  implementation is process-local and resets on restart. Replace it with a
  database repository when needed. Service and repository methods return tasks
  and accept cancellation tokens propagated from controller actions. In-memory
  operations complete immediately with `Task.FromResult`; a database
  implementation should await actual asynchronous I/O instead of using `Task.Run`.
- `ExternalApiClient` is a typed `IHttpClientFactory` client. Inject it into a
  route and call `GetAsync<YourResponse>("relative/path", cancellationToken)`.
  It checks upstream HTTP errors and supports cancellation. The response model
  can be nullable when the upstream returns JSON null.
- Set `ExternalApi:BaseUrl` and `ExternalApi:TimeoutSeconds` in `appsettings.json`,
  or environment variables `ExternalApi__BaseUrl` and
  `ExternalApi__TimeoutSeconds`. The example.com URL is only a placeholder;
  startup and item endpoints do not make outbound calls.
- Unexpected exceptions are logged by ASP.NET Core and returned as problem
  responses. No authentication is included; this template is for local practice.

Start with a new request model, a controller action, and a focused test during the interview.
Extend the service layer when business rules or orchestration are needed.
# demo_api
