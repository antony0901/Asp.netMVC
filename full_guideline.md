# ASP.NET Core Full Guideline

This page consolidates the ASP.NET Core knowledge content from all parts into a single reading document. It intentionally skips presentation-slide formatting.

## Part 1. Foundations and MVC

### 1. Introduction to .NET web development with ASP.NET Core

Building modern web applications means handling front-end and back-end integration, scalability, performance, security, and deployment. ASP.NET Core is a modern .NET framework designed to solve those problems for websites, services, and APIs.

ASP.NET Core is:

- Cross-platform and runs on Windows, macOS, and Linux.
- Open source and high performance.
- Suitable for web apps, APIs, real-time apps, and cloud-hosted services.
- Built with modular features such as middleware, configuration, logging, and dependency injection.

Example scenario for an online store:

- Browsing and search.
- Authentication and authorization.
- Secure payments.
- Real-time customer support chat.
- Monitoring and logging.
- Environment-based configuration.

ASP.NET Core includes built-in security features for authentication and authorization, which makes it a strong default choice for business applications.

### 2. Build your first ASP.NET Core web app

Required tools:

- Latest .NET SDK.
- Visual Studio Code.
- C# Dev Kit extension.

The .NET SDK ships with project templates. To list them:

```bash
dotnet new list
```

Common ASP.NET Core templates:

- `web`: Empty ASP.NET Core app.
- `mvc`: MVC web app.
- `webapi`: REST API app.
- `blazor`: Blazor web app.
- `grpc`: gRPC service.

To create a new MVC app:

```bash
dotnet new mvc -o MyApp
```

Important generated files:

- `.sln`: Solution container for one or more projects.
- `.csproj`: Build target framework, references, and package dependencies.
- `Properties/launchSettings.json`: Development launch URLs and local profiles.
- `Program.cs`: Service registration, middleware pipeline, host setup, and environment configuration.

To run locally:

```bash
dotnet run
```

How the app is served:

- MSBuild restores and compiles the project.
- `WebApplication.CreateBuilder` configures hosting.
- Kestrel starts listening on configured URLs.
- Requests go through the ASP.NET Core middleware pipeline.
- Matching endpoints generate the response.

### 3. Model-View-Controller (MVC)

MVC separates an app into three core concerns:

- Model: Application data and business rules.
- View: UI output.
- Controller: Handles requests, coordinates work, and returns responses.

Benefits of MVC:

- Better separation of concerns.
- Easier testing.
- Easier maintenance.
- Clearer structure than a monolithic page-based approach.

### 4. Controller

Create `Controllers/UserController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Text.Encodings.Web;

namespace MvcMovie.Controllers;

public class UserController : Controller
{
    public string Index()
    {
        return "This is my default action...";
    }

    public string Welcome()
    {
        return "This is the Welcome action method...";
    }
}
```

Every public method on a controller can become an HTTP endpoint.

Default MVC routing usually follows this pattern:

`[Controller]/[ActionName]/[Parameters]`

Example route registration in `Program.cs`:

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}")
    .WithStaticAssets();
```

Meaning:

- `/User` maps to `UserController`.
- `/User/Index` maps to `Index()`.
- Optional route values like `id` can be bound from the URL.

### 5. View

Razor views generate HTML responses from `.cshtml` files.

Change the controller action to return a view:

```csharp
public IActionResult Index()
{
    return View();
}
```

Create `Views/HelloWorld/Index.cshtml`:

```cshtml
@{
    ViewData["Title"] = "Index";
}

<h2>Index</h2>

<p>Hello from our View Template!</p>
```

If `View()` is called without a name, MVC uses the view file that matches the action name.

#### Layouts

Shared layout is usually in `Views/Shared/_Layout.cshtml`. It defines the overall shell and uses `@RenderBody()` as the placeholder for page-specific content.

Typical `_ViewStart.cshtml`:

```cshtml
@{
    Layout = "_Layout";
}
```

#### Passing data from controller to view

Controllers prepare data and views render it. Views should not contain business logic or direct database access.

Example controller:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace MvcMovie.Controllers
{
    public class HelloWorldController : Controller
    {
        public IActionResult Index()
        {
            return View();
        }

        public IActionResult Welcome(string name, int numTimes = 1)
        {
            ViewData["Message"] = "Hello " + name;
            ViewData["NumTimes"] = numTimes;
            return View();
        }
    }
}
```

Example `Views/HelloWorld/Welcome.cshtml`:

```cshtml
@{
    ViewData["Title"] = "Welcome";
}

<h2>Welcome</h2>

<ul>
    @for (int i = 0; i < (int)ViewData["NumTimes"]!; i++)
    {
        <li>@ViewData["Message"]</li>
    }
</ul>
```

Example URL:

`http://localhost:8080/HelloWorld/Welcome?name=Linh&numTimes=4`

#### Razor basics

Razor embeds C# into HTML using `@`.

Examples:

```razor
@model MvcHr.ViewModels.UserCreationViewModel
@if (SomeCondition)
{
}
```

Implicit expressions:

```razor
<p>@DateTime.Now</p>
<p>@DateTime.IsLeapYear(2016)</p>
<p>@await DoSomething("hello", "world")</p>
```

Explicit expression:

```razor
<p>Last week this time: @(DateTime.Now - TimeSpan.FromDays(7))</p>
```

Code block:

```razor
@{
    var quote = "The future depends on what you do today. - Mahatma Gandhi";
}

<p>@quote</p>
```

Control structures supported in Razor include `if`, `switch`, `for`, `foreach`, `while`, `using`, `try`, and others.

Reference:

https://learn.microsoft.com/vi-vn/aspnet/core/mvc/views/razor?view=aspnetcore-10.0#directives

### 6. Model

Create a model class such as `Models/Movie.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace MvcMovie.Models
{
    public class Movie
    {
        public int Id { get; set; }
        public string? Title { get; set; }

        [DataType(DataType.Date)]
        public DateTime ReleaseDate { get; set; }

        public string? Genre { get; set; }
        public decimal Price { get; set; }
    }
}
```

Notes:

- `Id` is typically the primary key.
- `DataType(DataType.Date)` affects rendering and display behavior.

Install tools:

```bash
dotnet tool install --global dotnet-aspnet-codegenerator
dotnet tool install --global dotnet-ef
```

Add packages:

```bash
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.SQLite
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

Scaffold a controller and views:

```bash
dotnet aspnet-codegenerator controller -name MoviesController -m Movie -dc MvcMovieContext --relativeFolderPath Controllers --useDefaultLayout --referenceScriptLibraries -sqlite
```

Run migrations:

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

## Part 2. Routing, services, configuration, validation, and middleware

### 7. Routing

Routing matches incoming URLs to executable endpoints and also generates URLs.

Routing concepts:

- Conventional routing is usually defined in `Program.cs`.
- Attribute routing is defined on controllers and actions.
- Endpoint routing is the underlying routing system in modern ASP.NET Core.

Endpoints can represent:

- MVC controller actions.
- Razor Pages.
- Minimal APIs.
- SignalR hubs.
- gRPC services.

Routing pipeline stages:

- `UseRouting` performs matching.
- `UseEndpoints` executes the selected endpoint.

In the minimal hosting model, endpoint mapping methods often handle this setup for you.

Example middleware order:

```csharp
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.MapHealthChecks("/healthz").RequireAuthorization();
```

Conventional route example:

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

This means:

- First segment is controller.
- Second segment is action.
- Third segment is optional `id`.

Example matching URL:

`/Movies/Details/5`

Attribute routing example:

```csharp
[Route("products")]
public class ProductsController : Controller
{
    [HttpGet("{id:int}")]
    public IActionResult Details(int id) => View();
}
```

Common route template forms:

- Literal: `/products/list`
- Parameter: `/products/{id}`
- Optional: `{id?}`
- Defaulted: `{controller=Home}`
- Constrained: `{id:int}`
- Catch-all: `{**slug}`

Routing priority depends on endpoint order and route precedence. More specific routes beat less specific routes.

Common constraints:

- `{id:int}`
- `{id:guid}`
- `{name:alpha}`
- `{age:range(18,120)}`

Constraints should help route selection, not replace input validation.

URL generation helpers:

- `Url.Action(...)`
- `Url.Page(...)`
- `LinkGenerator`

Example `LinkGenerator` use:

```csharp
public class ProductsMiddleware
{
    private readonly LinkGenerator _linkGenerator;

    public ProductsMiddleware(RequestDelegate next, LinkGenerator linkGenerator) =>
        _linkGenerator = linkGenerator;

    public Task InvokeAsync(HttpContext httpContext)
    {
        var productsPath = _linkGenerator.GetPathByAction("List", "Products");
        return httpContext.Response.WriteAsync($"Go to {productsPath}");
    }
}
```

Practical guidance:

- Use conventional routing for regular MVC page flows.
- Use attribute routing for APIs.
- Keep route templates clear.
- Use constraints only when they remove ambiguity.

### 8. Dependency injection in ASP.NET Core

ASP.NET Core has a built-in service container. Services are registered in `Program.cs` and resolved through dependency injection.

Benefits:

- Depend on abstractions instead of concrete classes.
- Centralize configuration.
- Improve testing.
- Let the framework manage object lifetimes.

Example service interface and implementation:

```csharp
public interface IMovieService
{
    void CreateMovie(string name, string email);
}

public class MovieService : IMovieService
{
    public void CreateMovie(string name, string email)
    {
        throw new NotImplementedException();
    }
}
```

Register service:

```csharp
builder.Services.AddScoped<IMovieService, MovieService>();
```

Inject into controller:

```csharp
private readonly IMovieService _movieService;

public MoviesController(IMovieService movieService)
{
    _movieService = movieService;
}
```

Framework services such as `ILogger<T>` are already registered:

```csharp
public class MovieService : IMovieService
{
    private readonly ILogger<MovieService> _logger;

    public MovieService(ILogger<MovieService> logger)
    {
        _logger = logger;
    }

    public void CreateMovie(string name, string email)
    {
        _logger.LogInformation("Creating movie {Name}", name);
    }
}
```

Main lifetimes:

- `Transient`: New instance every resolution.
- `Scoped`: One instance per request.
- `Singleton`: One instance for the app lifetime.

Examples:

```csharp
builder.Services.AddTransient<IEmailSender, EmailSender>();
builder.Services.AddScoped<IMovieService, MovieService>();
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();
```

Rules and patterns:

- Do not inject scoped services into singletons.
- Prefer constructor injection.
- Use `[FromServices]` when a service is only needed by one action.
- Use keyed services when multiple named implementations are required.
- Group large service registrations into extension methods.

Example grouped registration:

```csharp
namespace Microsoft.Extensions.DependencyInjection;

public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddMovieFeatures(this IServiceCollection services)
    {
        services.AddScoped<IMovieService, MovieService>();
        services.AddScoped<IRatingService, RatingService>();
        return services;
    }
}
```

Resolving a scoped service at startup:

```csharp
var app = builder.Build();

using (var scope = app.Services.CreateScope())
{
    var movieService = scope.ServiceProvider.GetRequiredService<IMovieService>();
    movieService.CreateMovie("Demo", "demo@example.com");
}
```

Design guidance:

- Keep services focused.
- Avoid service locator patterns.
- Avoid static global state.
- If a constructor has too many dependencies, the class likely has too many responsibilities.

### 9. Configuration

ASP.NET Core configuration is built from layered key-value providers.

Common sources:

- `appsettings.json`
- `appsettings.{ENVIRONMENT}.json`
- User Secrets
- Environment variables
- Command-line arguments
- Azure Key Vault
- Azure App Configuration
- In-memory collections
- Custom providers

The last provider added wins when the same key exists multiple times.

Typical usage:

- Connection strings.
- Logging settings.
- Feature flags.
- API keys and secrets.
- Environment-specific behavior.

Default app configuration order from highest to lowest priority:

- Command-line arguments.
- Environment variables.
- User secrets in development.
- `appsettings.{ENVIRONMENT}.json`.
- `appsettings.json`.
- Fallback host configuration.

Create the builder:

```csharp
var builder = WebApplication.CreateBuilder(args);
```

Read configuration via DI:

```csharp
public class CustomService(IConfiguration config)
{
    public void CustomMethod()
    {
        var value = config["{KEY}"];
    }
}
```

Read configuration in `Program.cs`:

```csharp
var defaultConnectionString =
    builder.Configuration.GetValue<string>("ConnectionStrings:DefaultConnection");
```

After build:

```csharp
var defaultLogLevel = app.Configuration.GetValue<string>("Logging:LogLevel:Default");
```

Configuration rules:

- Keys are case-insensitive.
- Use `:` in the configuration API for hierarchy.
- Use `__` in environment variables.
- Values are stored as strings and converted when bound or read.

Example JSON:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=LocalSqlServer\\MSSQLDev;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
```

Bind to a POCO:

```csharp
public class MovieSettings
{
    public string? Provider { get; set; }
    public int MaxItems { get; set; }
}

var movieSettings = new MovieSettings();
builder.Configuration.GetSection("MovieSettings").Bind(movieSettings);
```

Read a typed value:

```csharp
var maxItems = builder.Configuration.GetValue<int>("Paging:MaxItems", 50);
```

Add an in-memory provider:

```csharp
var configSettings = new Dictionary<string, string>
{
    { "Logging:LogLevel:Default", "Information" },
    { "FeatureFlags:Beta", "true" }
};

builder.Configuration.AddInMemoryCollection(configSettings);
```

Practical guidance:

- Keep defaults in `appsettings.json`.
- Put environment-specific values in `appsettings.{ENVIRONMENT}.json`.
- Use secure stores for secrets.
- Prefer grouped strongly typed options for complex settings.

### 10. Validation in ASP.NET Core MVC

Validation rules are commonly defined on the model and enforced across the app.

Example model with validation attributes:

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcMovie.Models
{
    public class Movie
    {
        public int Id { get; set; }

        [StringLength(60, MinimumLength = 3)]
        [Required]
        public string? Title { get; set; }

        [Display(Name = "Release Date")]
        [DataType(DataType.Date)]
        public DateTime ReleaseDate { get; set; }

        [Range(1, 100)]
        [DataType(DataType.Currency)]
        [Column(TypeName = "decimal(18, 2)")]
        public decimal Price { get; set; }

        [RegularExpression(@"^[A-Z]+[a-zA-Z\s]*$")]
        [Required]
        [StringLength(30)]
        public string? Genre { get; set; }

        [RegularExpression(@"^[A-Z]+[a-zA-Z0-9\"'\s-]*$")]
        [StringLength(5)]
        [Required]
        public string? Rating { get; set; }
    }
}
```

What these attributes do:

- `Required` makes a value mandatory.
- `StringLength` limits length.
- `Range` enforces numeric bounds.
- `RegularExpression` constrains valid characters or formats.
- `DataType` helps with display and UI generation.

Example controller methods:

```csharp
public IActionResult Create()
{
    return View();
}

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create([Bind("Id,Title,ReleaseDate,Genre,Price,Rating")] Movie movie)
{
    if (ModelState.IsValid)
    {
        _context.Add(movie);
        await _context.SaveChangesAsync();
        return RedirectToAction(nameof(Index));
    }

    return View(movie);
}
```

Validation flow:

- GET renders the initial form.
- POST checks `ModelState.IsValid`.
- Invalid input redisplays the form.
- Valid input is persisted.

View example using validation helpers:

```cshtml
<h4>Movie</h4>
<hr />
<div class="row">
    <div class="col-md-4">
        <form asp-action="Create">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <div class="form-group">
                <label asp-for="Title" class="control-label"></label>
                <input asp-for="Title" class="form-control" />
                <span asp-validation-for="Title" class="text-danger"></span>
            </div>
```

The input and validation tag helpers emit the markup needed for client-side jQuery validation.

### 11. Middleware

Middleware are components assembled into the request pipeline.

Each middleware can:

- Run code before the next component.
- Call the next component.
- Run code after the next component.
- Short-circuit the pipeline.

Minimal example:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async context =>
{
    await context.Response.WriteAsync("Hello world!");
});

app.Run();
```

Example with `Use` and `Run`:

```csharp
app.Use(async (context, next) =>
{
    await context.Response.WriteAsync("Hello from the middleware!");
    await next.Invoke();
    await context.Response.WriteAsync("Goodbye from the middleware!");
});

app.Run(async context =>
{
    await context.Response.WriteAsync("Hello from the terminal middleware!");
});
```

Built-in middleware example:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error", createScopeForErrors: true);
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseAntiforgery();

app.MapStaticAssets();
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.Run();
```

Custom middleware class requirements:

- Public constructor that accepts `RequestDelegate`.
- Public `Invoke` or `InvokeAsync` method.
- First method parameter must be `HttpContext`.

Example:

```csharp
public class RequestCultureMiddleware
{
    private readonly RequestDelegate _next;

    public RequestCultureMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var cultureQuery = context.Request.Query["culture"];
        if (!string.IsNullOrWhiteSpace(cultureQuery))
        {
            var culture = new CultureInfo(cultureQuery);
            CultureInfo.CurrentCulture = culture;
            CultureInfo.CurrentUICulture = culture;
        }

        await _next(context);
    }
}
```

Reference:

https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-8.0&preserve-view=true#built-in-middleware

## Part 3. Security and authentication

### 12. ASP.NET Core security topics

Important security topics in ASP.NET Core:

- Authentication.
- Authorization.
- Data Protection.
- HTTPS enforcement.
- Secret storage.
- XSRF and CSRF prevention.
- CORS.
- XSS defenses.

Authentication verifies who the user is. Authorization determines what that user is allowed to do.

### 13. Authentication

ASP.NET Core authentication is handled by `IAuthenticationService` and authentication middleware.

Authentication schemes are registered in `Program.cs` with `AddAuthentication` plus one or more handlers.

Example:

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(JwtBearerDefaults.AuthenticationScheme,
        options => builder.Configuration.Bind("JwtSettings", options))
    .AddCookie(CookieAuthenticationDefaults.AuthenticationScheme,
        options => builder.Configuration.Bind("CookieSettings", options));
```

Add the middleware before anything that relies on user identity:

```csharp
app.UseAuthentication();
```

### 14. ASP.NET Core Identity

ASP.NET Core Identity is the built-in membership system for user accounts and login flows.

Key capabilities:

- User registration and login.
- Password hashing.
- Roles and claims.
- Password reset.
- Two-factor authentication.
- External login providers.
- Token endpoints for cookie and bearer-token scenarios.

Important components:

- `UserManager<TUser>`
- `SignInManager<TUser>`
- `RoleManager<TRole>`
- `IdentityDbContext`

Create an MVC app with Identity:

```bash
dotnet new mvc -au Individual -o MvcAspnetIdentity
dotnet ef database update
```

Example configuration:

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using WebApp1.Data;

var builder = WebApplication.CreateBuilder(args);

var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));
builder.Services.AddDatabaseDeveloperPageExceptionFilter();

builder.Services.AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true)
    .AddEntityFrameworkStores<ApplicationDbContext>();
builder.Services.AddRazorPages();

builder.Services.Configure<IdentityOptions>(options =>
{
    options.Password.RequireDigit = false;
    options.Password.RequireLowercase = false;
    options.Password.RequireNonAlphanumeric = false;
    options.Password.RequireUppercase = false;
    options.Password.RequiredLength = 6;
    options.Password.RequiredUniqueChars = 1;

    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(5);
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.AllowedForNewUsers = true;

    options.User.AllowedUserNameCharacters =
        "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-._@+";
    options.User.RequireUniqueEmail = false;
});

builder.Services.ConfigureApplicationCookie(options =>
{
    options.Cookie.HttpOnly = true;
    options.ExpireTimeSpan = TimeSpan.FromMinutes(5);
    options.LoginPath = "/Identity/Account/Login";
    options.AccessDeniedPath = "/Identity/Account/AccessDenied";
    options.SlidingExpiration = true;
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseMigrationsEndPoint();
}
else
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
```

Correct middleware order:

- `UseRouting()`
- `UseAuthentication()`
- `UseAuthorization()`

Identity scaffolding can generate selected pages from the built-in UI library when customization is needed.

Useful scaffold targets:

- Register.
- Login.
- Logout.
- Register confirmation.
- Forgot password.
- Reset password.
- Manage profile pages.

Example targeted scaffolding:

```bash
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design
dotnet aspnet-codegenerator identity -dc MvcAspnetIdentity.Data.ApplicationDbContext --files "Account.Register;Account.Login;Account.Logout;Account.RegisterConfirmation"
```

After scaffolding, add migrations if needed:

```bash
dotnet ef migrations add CreateIdentitySchema
dotnet ef database update
```

Typical layout integration:

```cshtml
<partial name="_LoginPartial" />
```

### 15. Cookie authentication

Cookie authentication can be used without the full Identity system when you only need server-rendered login behavior.

Basic setup:

```csharp
using Microsoft.AspNetCore.Authentication.Cookies;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();

builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie();

var app = builder.Build();

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseAuthentication();
app.UseAuthorization();
app.MapRazorPages();
app.MapDefaultControllerRoute();
app.Run();
```

Configure options:

```csharp
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.Name = "MyAuthCookie";
        options.LoginPath = "/Account/Login";
        options.AccessDeniedPath = "/Account/AccessDenied";
        options.ExpireTimeSpan = TimeSpan.FromMinutes(60);
        options.SlidingExpiration = true;
    });
```

Cookie policy middleware example:

```csharp
builder.Services.Configure<CookiePolicyOptions>(options =>
{
    options.CheckConsentNeeded = context => true;
    options.MinimumSameSitePolicy = SameSiteMode.Lax;
    options.HttpOnly = HttpOnlyPolicy.Always;
    options.Secure = CookieSecurePolicy.Always;
});

var app = builder.Build();

app.UseCookiePolicy();
app.UseAuthentication();
app.UseAuthorization();
```

Create a sign-in cookie:

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;

var claims = new List<Claim>
{
    new Claim(ClaimTypes.Name, user.Email),
    new Claim("FullName", user.FullName),
    new Claim(ClaimTypes.Role, "Administrator")
};

var claimsIdentity = new ClaimsIdentity(
    claims,
    CookieAuthenticationDefaults.AuthenticationScheme);

var authProperties = new AuthenticationProperties
{
    IsPersistent = true
};

await HttpContext.SignInAsync(
    CookieAuthenticationDefaults.AuthenticationScheme,
    new ClaimsPrincipal(claimsIdentity),
    authProperties);
```

Sign out:

```csharp
await HttpContext.SignOutAsync(
    CookieAuthenticationDefaults.AuthenticationScheme);
```

Useful `AuthenticationProperties` values:

- `IsPersistent`
- `ExpiresUtc`
- `AllowRefresh`
- `IssuedUtc`
- `RedirectUri`

To revalidate cookies when back-end user state changes, use the `ValidatePrincipal` event and a custom cookie events class.

Practical guidance:

- Use cookie auth for MVC and Razor Pages apps.
- Use Identity if you also need account management flows.
- Keep `UseAuthentication` before `UseAuthorization` and before endpoint mapping.

### 16. JWT bearer authentication

JWT bearer authentication is typically used for APIs.

A JWT has three parts:

- Header.
- Payload.
- Signature.

Header contains token metadata such as algorithm and type. Payload contains claims such as issuer, audience, subject, expiry, role, or custom application claims. Signature proves the token was issued by a trusted source and was not modified.

Install the package:

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.5
```

Basic configuration:

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(jwtOptions =>
    {
        jwtOptions.Authority = "https://{--your-authority--}";
        jwtOptions.Audience = "https://{--your-audience--}";
    });
```

More explicit validation:

```csharp
builder.Services.AddAuthentication()
    .AddJwtBearer("AppScheme", jwtOptions =>
    {
        jwtOptions.MetadataAddress = builder.Configuration["Api:MetadataAddress"];
        jwtOptions.Authority = builder.Configuration["Api:Authority"];
        jwtOptions.Audience = builder.Configuration["Api:Audience"];
        jwtOptions.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateIssuerSigningKey = true,
            ValidAudiences = builder.Configuration.GetSection("Api:ValidAudiences").Get<string[]>(),
            ValidIssuers = builder.Configuration.GetSection("Api:ValidIssuers").Get<string[]>()
        };

        jwtOptions.MapInboundClaims = false;
    });
```

### 17. Authorization

Authorization determines what an authenticated user is allowed to do.

It is separate from authentication, but it depends on authentication because the
authorization system evaluates the current principal and its claims.

ASP.NET Core commonly supports three authorization styles:

- Role-based authorization.
- Policy-based authorization.
- Claims-based authorization.

Role-based authorization works well when access lines up with business roles.

Example configuration:

```csharp
using Microsoft.AspNetCore.Authorization;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication("CookieAuth")
    .AddCookie("CookieAuth", options =>
    {
        options.LoginPath = "/Account/Login";
    });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));
});

builder.Services.AddControllersWithViews();

var app = builder.Build();

app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();

app.MapDefaultControllerRoute();

app.Run();
```

Example controller actions:

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

public class DashboardController : Controller
{
    [Authorize(Roles = "Admin")]
    public IActionResult AdminPanel()
    {
        return Content("Welcome to the Admin Panel!");
    }

    [Authorize]
    public IActionResult UserPanel()
    {
        return Content("Welcome to the User Panel!");
    }
}
```

Policy-based authorization is more flexible than role checks and is a good fit
for business rules.

Example policy:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("Over18Only", policy =>
        policy.RequireClaim("Age", "18", "19", "20", "21"));
});
```

Example action using the policy:

```csharp
[Authorize(Policy = "Over18Only")]
public IActionResult AdultContent()
{
    return Content("You are over 18!");
}
```

Claims-based authorization uses facts stored on the signed-in user.

Example sign-in flow with claims:

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;

public async Task<IActionResult> Login()
{
    var claims = new List<Claim>
    {
        new Claim(ClaimTypes.Name, "John Doe"),
        new Claim(ClaimTypes.Role, "Admin"),
        new Claim("Age", "25")
    };

    var identity = new ClaimsIdentity(claims, "CookieAuth");
    var principal = new ClaimsPrincipal(identity);

    await HttpContext.SignInAsync("CookieAuth", principal);

    return RedirectToAction("Index", "Home");
}
```

Practical guidance:

- Use roles for broad access categories.
- Use policies for reusable business rules.
- Use claims when access depends on attributes carried by the identity.
- Keep `UseAuthentication()` before `UseAuthorization()` in the pipeline.

## Part 4. Deployment with Docker

### 18. Docker

Docker helps ASP.NET Core teams by providing:

- Consistent runtime environments.
- Isolation.
- Fast repeatable deployments.
- A good fit for cloud platforms and CI/CD.

Core concepts:

- Image: Immutable build artifact.
- Container: Running instance of an image.
- Registry: Place to publish and distribute images.

Typical .NET images:

- `mcr.microsoft.com/dotnet/sdk:10.0` for restore, build, test, and publish.
- `mcr.microsoft.com/dotnet/aspnet:10.0` for the production runtime container.

This leads to the standard multi-stage Dockerfile pattern.

Example Dockerfile:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /source

COPY *.sln .
COPY aspnetapp/*.csproj ./aspnetapp/
RUN dotnet restore

COPY aspnetapp/. ./aspnetapp/
WORKDIR /source/aspnetapp
RUN dotnet publish -c Release -o /app --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /app ./
ENTRYPOINT ["dotnet", "aspnetapp.dll"]
```

Why copy project files before copying the full source tree:

- Docker caches layers.
- `dotnet restore` can be reused if project files did not change.
- Rebuilds become faster.

Typical workflow:

1. Run locally first.
2. Build the image.
3. Run the container.

Run locally:

```bash
dotnet run
```

Build image:

```bash
docker build -t aspnetapp .
```

Run container:

```bash
docker run -it --rm -p 5000:8080 --name aspnetcore_sample aspnetapp
```

Port mapping example:

- Host port: `5000`
- Container port: `8080`
- Browser URL: `http://localhost:5000`

Windows note:

- Docker Desktop can switch between Linux and Windows containers.
- The mode must match your base image.
- Linux containers are the common default for production.

Alternative publish-first workflow:

```bash
dotnet publish -c Release -o published
```

Run published output:

Windows:

```bash
dotnet published\aspnetapp.dll
```

Linux:

```bash
dotnet published/aspnetapp.dll
```

Runtime-only Dockerfile:

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY published/ ./
ENTRYPOINT ["dotnet", "aspnetapp.dll"]
```

Useful Docker commands:

| Command | Purpose |
| --- | --- |
| `docker build -t aspnetapp .` | Build image |
| `docker run -it --rm -p 5000:8080 aspnetapp` | Run container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker images` | List images |
| `docker logs <container>` | View logs |
| `docker stop <container>` | Stop container |
| `docker rm <container>` | Remove container |
| `docker rmi <image>` | Remove image |

Practical deployment guidance:

- Use the runtime image in production.
- Publish with `Release` configuration.
- Keep the final image small.
- Check container logs first when debugging.
- Handle forwarded headers and HTTPS correctly behind reverse proxies.

Summary:

1. Build and publish with the SDK image.
2. Run with the smaller ASP.NET Core runtime image.
3. Use Docker layer caching.
4. Map ports explicitly.
5. Ship only published output into production containers.
