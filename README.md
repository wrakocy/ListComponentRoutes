[![NuGet](https://img.shields.io/nuget/v/Wrak.ListComponentRoutes.svg)](https://www.nuget.org/packages/Wrak.ListComponentRoutes) [![NuGet downloads](https://img.shields.io/nuget/dt/Wrak.ListComponentRoutes.svg)](https://www.nuget.org/packages/Wrak.ListComponentRoutes)
[![Build](https://github.com/wrakocy/ListComponentRoutes/actions/workflows/build.yml/badge.svg)](https://github.com/wrakocy/ListComponentRoutes/actions/workflows/build.yml)
[![Publish to NuGet](https://github.com/wrakocy/ListComponentRoutes/actions/workflows/publish.yml/badge.svg)](https://github.com/wrakocy/ListComponentRoutes/actions/workflows/publish.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/wrakocy/ListComponentRoutes/blob/main/LICENSE.txt)

# ListComponentRoutes

**See every routable Blazor component in your app on a single page.**

Blazor has no built-in way to answer "which pages exist, and what are their routes?". `Wrak.ListComponentRoutes` is a small ASP.NET Core middleware that scans your assemblies for components with an `@page` directive and serves a listing at `/routes` (configurable). Use it in development to find pages, spot duplicate or conflicting route templates, and confirm that components from referenced class libraries are actually routable.

![screenshot](https://raw.githubusercontent.com/wrakocy/ListComponentRoutes/main/screenshot.png)

## Getting started

### 1. Install

```powershell
dotnet add package Wrak.ListComponentRoutes
```

### 2. Register and use the middleware

Minimal hosting (`Program.cs`):

```csharp
using Wrak.ListComponentRoutes;

var builder = WebApplication.CreateBuilder(args);

// ...your other services...

builder.Services.AddListComponentRoutes(options =>
{
    options.Path = "/my-custom-path"; // Optional - default is "/routes"
    options.Assemblies = new[] { typeof(Program).Assembly };
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseListComponentRoutes();
}

// ...the rest of your pipeline...
app.Run();
```

Browse to `/routes` (or your custom path) and you'll see every routable component in the configured assemblies.

<details>
<summary>Using a <code>Startup</code> class instead?</summary>

```csharp
using Wrak.ListComponentRoutes;

public void ConfigureServices(IServiceCollection services)
{
    // ...your other services...

    services.AddListComponentRoutes(options =>
    {
        options.Path = "/my-custom-path"; // Optional - default is "/routes"
        options.Assemblies = new[] { typeof(Startup).Assembly };
    });
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseListComponentRoutes();
    }

    // ...
}
```

</details>

> **Development only.** The route listing exposes your app's structure, so only enable it in Development as shown above.

## Options

| Option       | Type         | Default   | Description                                                      |
|--------------|--------------|-----------|------------------------------------------------------------------|
| `Path`       | `string`     | `/routes` | URL at which the route listing is served.                        |
| `Assemblies` | `Assembly[]` | _none_    | Assemblies to scan. Include any Razor class libraries you use.   |

## Compatibility

| Package version | Target framework |
|-----------------|------------------|
| 11.x            | .NET 11          |

Works with Blazor Server and Blazor Web Apps, and with any ASP.NET Core host that can run middleware.

## Contributing

Issues and pull requests are welcome. To build and run the tests:

```powershell
dotnet test
```

## Credits

Many thanks to Steve Smith (aka [Ardalis](https://ardalis.com/blog)) for his work on [AspNetCoreStartupServices](https://github.com/ardalis/AspNetCoreStartupServices) (from which I borrowed heavily to piece this together), and to [Andrew Lock](https://andrewlock.net/) for his original [post](https://andrewlock.net/finding-all-routable-components-in-a-webassembly-app/) on the subject.

## License

[MIT](LICENSE.txt)
