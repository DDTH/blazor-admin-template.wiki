**Table of Contents**

- [Solution Structure](#solution-structure)
- [Customize the solution](#customize-the-solution)

- [Program.cs and Application bootstrapping](#programcs-and-application-bootstrapping)
- [Bootstrapper's methods](#bootstrappers-methods)
  - [Application Builder/Service Setup Methods](#application-builderservice-setup-methods)
  - [Application Configuration Methods](#application-configuration-methods)

## Solution Structure

The solution created from the template has the following structure:

![BAT Solution Structure](./images/bat-solution-structure.png "BAT Solution Structure")

```mermaid
flowchart LR
	Libs("`**Libs**
		Common libraries, which might be migrated to their own NuGet package later.`")
    Shared("`**Shared**
        Common code shared by other projects.`")
    Shared.EF("`**Shared.EF**
        Data access implemented using Entity Framework.`")
	Shared.Api("`**Shared.Api**
		Common code for APIs.`")		
    Api("`**Api**
        RESTful API server.`")
    Blazor.App("`**Blazor.App**
        Blazor components shared by Blazor Server and Blazor Wasm projects.`")
    Blazor("`**Blazor**
        Blazor Server project. Set as solution's startup project.`")
    Blazor.Client("`**Blazor.Client**
        Blazor WebAssembly (WASM) project.`")

	Libs --refby--> Shared

    Shared --refby--> Shared.EF

	Shared --refby--> Shared.Api
    Shared.EF --refby--> Shared.Api

	Shared.Api --refby--> Api

    Shared --refby--> Blazor.App

    Blazor.App --refby--> Blazor.Client

    Api --refby--> Blazor
    Blazor.App --refby--> Blazor
    Blazor.Client --refby--> Blazor

	Demo.Shared{{"`**Demo.Shared**
        Demo project: common code shared by other demo projects.`"}}
	Demo.Api{{"`**Demo.Api**
        Demo RESTful APIs.`"}}
	Blazor.Demo.App{{"`**Blazor.Demo.App**
        Demo project: Blazor components.`"}}
	
	style Demo.Shared stroke-dasharray: 5 5
	style Demo.Api stroke-dasharray: 5 5
	style Blazor.Demo.App stroke-dasharray: 5 5

	Shared --refby--> Demo.Shared
	Shared.EF --refby--> Demo.Shared
	Demo.Shared --refby--> Demo.Api
	Shared.Api --refby--> Demo.Api
	Demo.Shared --refby --> Blazor.Demo.App
	Blazor.App --refby--> Blazor.Demo.App

	Demo.Api --refby--> Api
	Demo.Api --refby--> Blazor
	Blazor.Demo.App --refby--> Blazor
	Blazor.Demo.App --refby--> Blazor.Client
```

> Assuming the variable ${BASENAME} is set to `MyApp`, which is the name of the solution created from the template.

- Project `Libs` (directory `${BASENAME}.Libs`): Common libraries used internally by the template, that might be migrated to their own NuGet package later.
- Project `Shared` (directory `${BASENAME}.Shared`): Common code shared by other projects in the solution.
- Project `Shared.EF` (directory `${BASENAME}.Shared.EF`): Data access implemented using Entity Framework.
- Project `Shared.Api` (directory `${BASENAME}.Shared.Api`): Common code for APIs.
- Project `Api` (directory `${BASENAME}.Api`): RESTful API server.
- Project `Blazor.App` (directory `${BASENAME}.Blazor/${BASENAME}.Blazor.App`): Blazor components shared by Blazor Server and Blazor WebAssembly (WASM) projects.
- Project `Blazor` (directory `${BASENAME}.Blazor/${BASENAME}.Blazor`): Blazor Server project. This project is set as the solution's startup project.
- Project `Blazor.Client` (directory `${BASENAME}.Blazor/${BASENAME}.Blazor.Client`): Blazor WebAssembly (WASM) project.
- Demo projects:
  - Project `Demo.Shared` (directory `${BASENAME}.Demo.Shared`): Demo project: common code shared by other demo projects.
  - Project `Demo.Api` (directory `${BASENAME}.Demo.Api`): Demo RESTful APIs.
  - Project `Blazor.Demo.App` (directory `${BASENAME}.Blazor/${BASENAME}.Blazor.Demo.App`): Demo project: Blazor components.

## Customize the solution



## Program.cs and Application bootstrapping

In the Blazor Admin Template, `Program.cs` typically doesn’t require modification. Instead, application setup is handled through bootstrappers—classes marked with the `[Bootstrapper]` attribute. Bootstrappers can be placed anywhere in the assembly and are auto-discovered by the application. For organization purposes, it is suggested place them in the `Bootstrap` namespace.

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

**Bootstrapper's priority:** Set the `Priority` property on the `[Bootstrapper]` attribute to control execution order; lower values execute first. The default value is `1000`, and if two bootstrappers have the same priority, their order is undefined.

**Bootstrapper's methods:** The application looks for specific methods in bootstrappers for execution. These methods are categorized as either configuration of the application builder/service setup or application configuration. See the [Bootstrapper's methods](#bootstrappers-methods) section for details.

**Bootstrapper's location:** Bootstrappers are placed across 4 projects.

- Bootstrappers in the `Api` and `Blazor` projects are always executed at _server-side_.
- Bootstrappers in the `Blazor.Client` projects are executed at _client-side_ (WASM mode).
- Bootstrappers in the `Blazor.App` project are executed at both _server-side_ and _client-side_.

Place bootstrappers in the `Api` project for API server setup, in `Blazor` for server-side Blazor configuration, and in `Blazor.Client` for client-side setup. Bootstrappers in `Blazor.App` apply to both server and client Blazor projects.

## Bootstrapper's methods

Bootstrapper methods are organized into two types: application builder/service setup and application configuration.

### Application Builder/Service Setup Methods

Rules and conventions:

- Methods must be _public_, static or instance.
- Methods name and signatures:
  - `void ConfiguresBuilder(WebApplicationBuilder)`: for `Blazor` and `Api` projects.
  - `void ConfigureWasmBuilder(WebAssemblyHostBuilder)`: for `Blazor.Client` project.
  - `void ConfigureServices(IServiceCollection)`: can be used in any projects, commonly in `Blazor.App` for shared setups (server-size and client-side).
  - Bootstrappers should only define one of these methods.
- Async version of the methods are also supported (method name must end with _Async_): `async Task ConfiguresBuilderAsync(WebApplicationBuilder)`, etc.
- Accepted method name variants:
  - `ConfigureServices`, `ConfiguresServices`, `ConfigureService`, `ConfiguresService`, and their async versions.
  - `ConfigureBuilder`, `ConfiguresBuilder`, and their async versions.
  - `ConfigureWasmBuilder`, `ConfiguresWasmBuilder`, and their async versions.

### Application Configuration Methods

Rules and conventions:

- Methods must be _public_, static or instance.
- Methods name and signatures:
  - `void DecoratesApplication(WebApplication)`: for `Blazor` and `Api` projects.
  - `void DecoratesWasmApplication(WebAssemblyHost)`: for `Blazor.Client` project.
  - `void InitializesServices(IServiceProvider)`: can be used in any projects, commonly in `Blazor.App` for shared setups (server-size and client-side).
  - Bootstrappers should only define one of these methods.
- Async version of the methods are also supported (method name must end with _Async_): `async Task DecoratesApplicationAsync(WebApplication)`, etc.
- Accepted method name variants:
  - `InitializeServices`, `InitializesServices`, `InitializeService`, `InitializesService`, and their async versions.
  - `DecorateApp`, `DecoratesApp`, `DecorateApplication`, `DecoratesApplication`, and their async versions.
  - `DecorateWasmApp`, `DecoratesWasmApp`, `DecorateWasmApplication`, `DecoratesWasmApplication`, and their async versions.

Other rules and conventions:

- All application builder/service setup methods run first, followed by application configuration methods.
- One bootstrapper can define both types of methods.

## Examples of bootstrappers

A bootstrapper that setup controllers to handle API requests is placed in the `Api` project:

```csharp
using MyApp.Shared.Api;
using MyApp.Shared.Bootstrap;
using Microsoft.AspNetCore.Mvc;

namespace MyApp.Api.Bootstrap;

[Bootstrapper]
public class ControllersBootstrapper
{

    /*
        We need access only to the IServiceCollection, hence ConfigureServices(IServiceCollection serviceCollection) can
        also be used instead of ConfigureBuilder(WebApplicationBuilder appBuilder)
    */

	public static void ConfigureBuilder(WebApplicationBuilder appBuilder)
	{
		appBuilder.Services.AddControllers()
			.ConfigureApiBehaviorOptions(options =>
			{
				// configure custom response for invalid model state (usually input validation failed)
				options.InvalidModelStateResponseFactory = context =>
				{
					var errors = context.ModelState.Values.SelectMany(v => v.Errors.Select(e => e.ErrorMessage));
					return new BadRequestObjectResult(new ApiResp
					{
						Status = 400,
						Message = $"Bad request: {string.Join(", ", errors)}",
						Extras = errors
					});
				};
			});
	}

	public static void DecorateApp(WebApplication app)
	{
		app.MapControllers();
	}
}
```

A bootstrapper to setup Blazor components is placed in the `Blazor` project:

```csharp
using MyApp.Shared.Bootstrap;

namespace MyApp.Blazor.Bootstrap;

[Bootstrapper]
public class BlazorBootstrapper
{

    /*
        We need access only to the IServiceCollection, hence ConfigureServices(IServiceCollection serviceCollection) can
        also be used instead of ConfigureBuilder(WebApplicationBuilder appBuilder)
    */

	public static void ConfigureBuilder(WebApplicationBuilder appBuilder)
	{
		appBuilder.Services.AddRazorComponents()
			.AddInteractiveServerComponents()
			.AddInteractiveWebAssemblyComponents();
	}

	public static void DecorateApp(WebApplication app)
	{
		if (app.Environment.IsDevelopment())
		{
			app.UseWebAssemblyDebugging();
		}
		else
		{
			app.UseExceptionHandler("/Error", createScopeForErrors: true);
			// The default HSTS value is 30 days. You may want to change this for production scenarios, see https://aka.ms/aspnetcore-hsts.
			app.UseHsts();
		}

		app.UseStaticFiles();
		//app.UseRouting();
		app.UseAntiforgery();

		app.MapRazorComponents<Components.App>()
			.AddInteractiveServerRenderMode()
			.AddInteractiveWebAssemblyRenderMode()
			.AddAdditionalAssemblies(typeof(Client._Imports).Assembly, typeof(App._Imports).Assembly);
	}
}
```

A bootstraper that setup authorization policies is placed in the `Blazor.App` project as policies are used in both server-side and client-side rendering modes:

```csharp
using MyApp.Blazor.App.Services;
using MyApp.Shared.Bootstrap;
using MyApp.Shared.Identity;
using Microsoft.AspNetCore.Components.Authorization;
using Microsoft.Extensions.DependencyInjection;

namespace MyApp.Blazor.App.Bootstrap;

[Bootstrapper]
public class AuthBootstrapper
{

    /*
        Since the code base is shared between server-side and client-side rendering modes, and we need access
        only to the IServiceCollection insance, ConfigureServices(IServiceCollection services) (or its async version)
        is the suitable method to use.
    */

	public static void ConfigureServices(IServiceCollection services)
	{
		// set up authorization
		services.AddAuthorizationCore(c =>
		{
			// Configurate authorization policies
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_USER_MANAGER, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_USER_MANAGER);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_APPLICATION_MANAGER, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_APPLICATION_MANAGER);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_CREATE_USER_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_CREATE_USER_PERM);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_MODIFY_USER_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_MODIFY_USER_PERM);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_DELETE_USER_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_DELETE_USER_PERM);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_CREATE_ROLE_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_CREATE_ROLE_PERM);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_MODIFY_ROLE_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_MODIFY_ROLE_PERM);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_DELETE_ROLE_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_DELETE_ROLE_PERM);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_CREATE_APP_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_CREATE_APP_PERM);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_MODIFY_APP_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_MODIFY_APP_PERM);
			c.AddPolicy(BuiltinPolicies.POLICY_NAME_ADMIN_ROLE_OR_DELETE_APP_PERM, BuiltinPolicies.POLICY_ADMIN_ROLE_OR_DELETE_APP_PERM);
		});

		// register the custom state provider
		services.AddScoped<AuthenticationStateProvider, JwtAuthenticationStateProvider>();
	}
}
```
