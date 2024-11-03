[[_TOC_]]

## Program.cs and Application bootstrapping

Using Blazor Admin Template, you may not need to change the `Program.cs` file. Insteads, the application is configured via bootstrappers - which are classes that are annotated with the `[Bootstrapper]` attribute. Bootstrappers can be placed anywhere in the assembly, and are automatically discovered by the application. However, for organization purposes, it is suggested to place bootstrappers in the `Bootstrap` namespace.

An example of a bootstrapper is shown below:

```csharp
using MyApp.Shared.Bootstrap;

namespace MyApp.Api.Bootstrap;

[Bootstrapper(Priority = 1000)]
public class ControllersBootstrapper
{
	public static void ConfiguresBuilder(WebApplicationBuilder appBuilder)
	{
		appBuilder.Services.AddControllers();
	}

	public static void DecoratesApp(WebApplication app)
	{
		app.MapControllers();
	}
}
```

**Bootstrapper's priority:** Bootstrappers can be prioritized by setting the `Priority` property of the `[Bootstrapper]` attribute. Bootstrappers with _lower priority values_ are executed first. If the `Priority` property is not set, the default value is `1000`. If two bootstrappers have the same priority, the order of execution is not guaranteed.

**Bootstrapper's methods:** Application will look for specific methods in bootstrappers to execute. These methods are divided into two categories: Configuration of the application builder/Setting up services, and Configuration of the application. For more information, see [Bootstrapper's methods](#bootstrappers-methods) section.

**Bootstrapper's location:** Bootstrappers are placed in 4 projects, depending on their use cases: `Api`, `Blazor.Client`, `Blazor.App` and `Blazor` (Blazor Server). First, let revisit the dependency diagram of the projects:

```mermaid
flowchart LR
    API("`**API**
        {directory **MyApp.API/**}
        RESTful API server`")
    Blazor.App("`**Blazor.App**
        {directory **MyApp.Blazor/MyApp.Blazor.App/**}
        Blazor components shared by Blazor Server and Blazor Wasm projects`")
    Blazor("`**Blazor**
        {directory **MyApp.Blazor/MyApp.Blazor/**}
        Blazor Server project. Set as solution's startup project`")
    Blazor.Client("`**Blazor.Client**
        {directory **MyApp.Blazor/MyApp.Blazor.Client/**}
        Blazor WebAssembly (WASM) project`")

    API --refby--> Blazor
    Blazor.App --refby--> Blazor.Client
    Blazor.App --refby--> Blazor
    Blazor.Client --refby--> Blazor
```

- Bootstrappers in the `API` and `Blazor` projects are always executed at _server-side_.
- Bootstrappers in the `Blazor.Client` projects are executed at _client-side_ (WASM mode).
- Bootstrappers in the `Blazor.App` project are executed at both _server-side_ and _client-side_.

Place bootstrappers in the `API` project to set up services for the API server. Place bootstrappers in the `Blazor` project to configure services and set up the Blazor application for server-side rendering mode. Place bootstrappers in the `Blazor.Client` project to set up the application specifically for client-side rendering mode. Bootstrappers in the `Blazor.App` project are shared between the Blazor server and Blazor WebAssembly projects.

## Bootstrapper's methods

Methods in bootstrapers are divided into two categories: Configuration of the application builder/Setting up services, and Configuration of the application.

Rules and conventions for method that configures the application builder (or sets up services):

- Method can be static or instance method; and must be public.
- Method name and signature: `void ConfiguresBuilder(WebApplicationBuilder)` or `void ConfigureServices(IServiceCollection)`. Bootstrappers should have at most one of these methods.
- Async version of the method is also supported (method name must end with _Async_): `async Task ConfiguresBuilderAsync(WebApplicationBuilder)` or `async Task ConfigureServicesAsync(IServiceCollection)`.
- Variants of method names that are also supported:
  - `ConfigureServices`, `ConfiguresServices`, `ConfigureService`, `ConfiguresService`, and their async versions.
  - `ConfigureBuilder`, `ConfiguresBuilder`, and their async versions.

Rules and conventions for method that configures the application:

- Method can be static or instance method; and must be public.
- Method name and signature: `void DecoratesApp(WebApplication)` or `void InitializesServices(IServiceProvider)`. Bootstrappers should have at most one of these methods.
- Async version of the method is also supported (method name must end with _Async_): `async Task DecoratesAppAsync(WebApplication)` or `async Task InitializesServicesAsync(IServiceProvider)`.
- Variants of method names that are also supported:
  - `InitializeServices`, `InitializesServices`, `InitializeService`, `InitializesService`, and their async versions.
  - `DecorateApp`, `DecoratesApp`, `DecorateApplication`, `DecoratesApplication`, and their async versions.

Other rules and conventions:

- All methods that configures the application builder/sets up services from all bootstrappers are executed first, followed by all methods that configures the application.
- Bootstrappers can have both method that configures the application builder/sets up services and method that configures the application.
