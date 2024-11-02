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

### Bootstrapper's methods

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

- Bootstrappers can have both method that configures the application builder/sets up services and method that configures the application.
