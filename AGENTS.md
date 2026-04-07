# AGENTS.md — PennyEcommerce ASP.NET Core MVC

This file provides guidance for agentic coding assistants working in this repository.

---

## Project Overview

**PennyEcommerce** is an ASP.NET Core MVC web application targeting **.NET 10** (`net10.0`).
The project lives under `PennyEcommerce/` within the repository root.

- SDK: `Microsoft.NET.Sdk.Web`
- Framework: ASP.NET Core MVC (Controllers / Views / Models pattern)
- C# features enabled: nullable reference types, implicit usings, file-scoped namespaces
- No third-party NuGet packages; client-side libraries (Bootstrap, jQuery) are vendored in `wwwroot/lib/`

---

## Build & Run Commands

All commands should be run from the **`PennyEcommerce/`** project directory unless otherwise noted.

```bash
# Restore NuGet packages
dotnet restore

# Build the project
dotnet build

# Run (HTTP only, port 5062)
dotnet run --launch-profile http

# Run (HTTPS + HTTP, ports 7198 / 5062)
dotnet run --launch-profile https

# Publish a Release build
dotnet publish -c Release
```

---

## Testing

There is currently **no test project** in this repository. The standard approach when adding tests:

```bash
# Create a new xUnit test project (run from repo root)
dotnet new xunit -n PennyEcommerce.Tests
dotnet sln add PennyEcommerce.Tests/PennyEcommerce.Tests.csproj  # if a .sln exists

# Run all tests
dotnet test

# Run a single test by fully qualified name (partial match supported)
dotnet test --filter "FullyQualifiedName~MyTestMethodName"

# Run tests in a specific class
dotnet test --filter "ClassName=PennyEcommerce.Tests.HomeControllerTests"

# Run with verbose output
dotnet test --logger "console;verbosity=detailed"
```

When a test project is added, place it at `PennyEcommerce.Tests/` at the repo root and reference the main project with a `<ProjectReference>`.

---

## Linting & Formatting

No linter or formatter is explicitly configured. The project enforces quality through compiler settings in `PennyEcommerce.csproj`:

- `<Nullable>enable</Nullable>` — null safety checked at compile time; nullable warnings are errors in spirit.
- `<ImplicitUsings>enable</ImplicitUsings>` — BCL namespaces are auto-included; do not add redundant `using` statements for them.

**Recommended:** add `.editorconfig` to enforce consistent formatting. Until then, follow the conventions below.

To format code manually with the .NET SDK tool:
```bash
dotnet format
```

---

## Code Style Guidelines

### Namespaces

- Use **file-scoped namespaces** (C# 10+ syntax):
  ```csharp
  namespace PennyEcommerce.Controllers;   // correct — no braces
  ```
- Namespace mirrors the folder path under the project root: `PennyEcommerce.Controllers`, `PennyEcommerce.Models`, `PennyEcommerce.Services`, etc.

### Using Directives

- Place `using` statements at the top of the file, before the namespace declaration.
- Only add `using` directives for namespaces not covered by implicit usings (BCL is implicit).
- Order: .NET framework namespaces → Microsoft namespaces → project namespaces.
  ```csharp
  using System.Diagnostics;
  using Microsoft.AspNetCore.Mvc;
  using PennyEcommerce.Models;
  ```
- In Razor views, add shared `@using` directives to `Views/_ViewImports.cshtml`, not to individual views.

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Classes | PascalCase | `HomeController`, `ProductService` |
| Interfaces | PascalCase with `I` prefix | `IProductRepository` |
| Methods | PascalCase | `GetProductById`, `Index` |
| Properties | PascalCase | `RequestId`, `ProductName` |
| Local variables | camelCase | `productList`, `userId` |
| Private fields | camelCase with `_` prefix | `_context`, `_logger` |
| Parameters | camelCase | `productId`, `model` |
| Constants | PascalCase or ALL_CAPS | `MaxRetryCount` |
| Files | Match the class name exactly | `HomeController.cs`, `ErrorViewModel.cs` |
| Razor views | PascalCase, match the action name | `Index.cshtml`, `Details.cshtml` |
| Partial views / layouts | Prefixed with `_` | `_Layout.cshtml`, `_ProductCard.cshtml` |

### Controllers

- Inherit from `Controller`.
- Return `IActionResult` (or `Task<IActionResult>` for async actions).
- Use `ViewData["Title"]` to set page titles.
- Decorate the error action with:
  ```csharp
  [ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
  ```
- Prefer constructor injection for services and loggers:
  ```csharp
  public class HomeController : Controller
  {
      private readonly ILogger<HomeController> _logger;

      public HomeController(ILogger<HomeController> logger)
      {
          _logger = logger;
      }
  }
  ```

### Models / ViewModels

- Keep models in the `Models/` directory.
- Use nullable reference types on optional properties: `public string? RequestId { get; set; }`
- Use expression-bodied members for simple computed properties:
  ```csharp
  public bool ShowRequestId => !string.IsNullOrEmpty(RequestId);
  ```

### Error Handling

- Register global exception handling middleware in `Program.cs`:
  ```csharp
  if (!app.Environment.IsDevelopment())
  {
      app.UseExceptionHandler("/Home/Error");
      app.UseHsts();
  }
  ```
- Capture trace IDs for error pages using null-conditional fallback:
  ```csharp
  RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier;
  ```
- Do not swallow exceptions silently; log them via `ILogger` before returning error responses.
- Do not cache error responses (use `NoStore = true`).

### Async / Await

- Prefer async controller actions when performing I/O (database, HTTP calls, file access):
  ```csharp
  public async Task<IActionResult> Details(int id)
  {
      var product = await _repository.GetByIdAsync(id);
      if (product == null) return NotFound();
      return View(product);
  }
  ```
- Do not use `.Result` or `.Wait()` — always `await`.
- Suffix async methods with `Async`: `GetProductAsync`, `SaveChangesAsync`.

### Dependency Injection

- Register services in `Program.cs` using the builder pattern:
  ```csharp
  builder.Services.AddScoped<IProductRepository, ProductRepository>();
  builder.Services.AddControllersWithViews();
  ```
- Prefer `AddScoped` for services tied to a request lifetime (e.g., DbContext, repositories).
- Use `AddSingleton` only for truly stateless, thread-safe services.

### Razor Views

- Global tag helper registration lives in `Views/_ViewImports.cshtml` — do not repeat it in individual views.
- Default layout is set in `Views/_ViewStart.cshtml` — override per-view only when necessary.
- Use ASP.NET Core Tag Helpers (`asp-controller`, `asp-action`, `asp-for`, etc.) rather than raw HTML helpers (`@Html.ActionLink`).
- Scope view-specific CSS by placing it in a `.cshtml.css` file alongside the view.

### Configuration

- Application settings live in `appsettings.json` (all environments) and `appsettings.Development.json` (dev only).
- Do not commit secrets. Use `dotnet user-secrets` for local development secrets.
- Read configuration via strongly typed options classes bound with `builder.Configuration.GetSection(...)`.

---

## Project Structure

```
Asp.netMVC/                          <- Repo root
├── AGENTS.md                        <- This file
├── .gitignore
└── PennyEcommerce/                  <- Main project
    ├── PennyEcommerce.csproj
    ├── Program.cs                   <- App startup and middleware pipeline
    ├── appsettings.json
    ├── appsettings.Development.json
    ├── Controllers/                 <- MVC controllers
    ├── Models/                      <- ViewModels and domain models
    ├── Views/                       <- Razor views
    │   ├── _ViewImports.cshtml      <- Global tag helpers and usings
    │   ├── _ViewStart.cshtml        <- Default layout
    │   ├── Home/
    │   └── Shared/                  <- _Layout.cshtml, Error.cshtml, partials
    ├── wwwroot/                     <- Static assets (CSS, JS, client libs)
    └── Properties/
        └── launchSettings.json      <- Dev launch profiles
```

---

## Key Files

| File | Purpose |
|---|---|
| `PennyEcommerce/Program.cs` | Entry point; configures services and middleware pipeline |
| `PennyEcommerce/PennyEcommerce.csproj` | Project definition; target framework, compiler settings |
| `PennyEcommerce/Views/_ViewImports.cshtml` | Global Razor directives and tag helper registration |
| `PennyEcommerce/Views/Shared/_Layout.cshtml` | Root layout template for all pages |
| `PennyEcommerce/appsettings.json` | Runtime configuration (logging, allowed hosts) |
