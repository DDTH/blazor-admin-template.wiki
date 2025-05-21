**Table of Contents**

- [Introduction](#introduction)
- [Bootstrapper's methods](#bootstrappers-methods)
  - [Application Builder/Service Setup Methods](#application-builderservice-setup-methods)
  - [Application Configuration Methods](#application-configuration-methods)

## Introduction

The Blazor Admin Template uses a _bootstrapper pattern_ to manage application initialization and configuration. Setup logic is encapsulated in _bootstrappers_ which are classes marked with the `[Bootstrapper]` attribute. These classes can be located anywhere within the assembly and are automatically discovered at runtime.

This document explains how bootstrappers work in the Blazor Admin Template, along with implementation details and usage examples.

> For better code organization, consider placing all bootstrappers under the `Bootstrap` namespace.

**Bootstrappers** are standard classes annotated with the `[Bootstrapper]` attribute. They define specific methods used to configure and initialize the application. The template automatically discovers these classes at runtime and executes their setup logic in a defined order.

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

**Bootstrapper's methods:** The application looks for specific methods in bootstrappers for execution. These methods are categorized as either configuration of the application builder, service setup or application configuration. See the [Bootstrapper's methods](#bootstrappers-methods) section for details.

<!-- **Bootstrapper's location:** Bootstrappers are placed across 4 projects.

- Bootstrappers in the `Api` and `Blazor` projects are always executed at _server-side_.
- Bootstrappers in the `Blazor.Client` projects are executed at _client-side_ (WASM mode).
- Bootstrappers in the `Blazor.App` project are executed at both _server-side_ and _client-side_.

Place bootstrappers in the `Api` project for API server setup, in `Blazor` for server-side Blazor configuration, and in `Blazor.Client` for client-side setup. Bootstrappers in `Blazor.App` apply to both server and client Blazor projects. -->

## Bootstrapper's methods

Bootstrapper methods fall into two categories: **application builder/service setup** and **application configuration**. During startup, all builder/service setup methods are executed first, ordered by the bootstrapper's `Priority` value. Configuration methods are then executed, also in order of `Priority`.

### Application Builder / Service Setup Methods

Rules and conventions:

- Methods must be **public**, and can be _static_ or _instance_ methods.
- Methods name and signatures:
  - `void ConfiguresBuilder(WebApplicationBuilder)`: used in server-side applications (e.g., `Blazor.Server`, `Api`).
  - `void ConfigureWasmBuilder(WebAssemblyHostBuilder)`: used in client-side (WASM) applications (e.g., `Blazor.Client`).
  - `void ConfigureServices(IServiceCollection)`: can be used on both server and client, typically in shared setup (e.g., `Blazor.App`).
  - A bootstrapper should implement **only one** of these methods.
- Async version of the methods are also supported (method names must end with _Async_), e.g., `async Task ConfiguresBuilderAsync(WebApplicationBuilder)`.
- Accepted method name variants:
  - `ConfigureServices`, `ConfiguresServices`, `ConfigureService`, `ConfiguresService`, and their async versions.
  - `ConfigureBuilder`, `ConfiguresBuilder`, and their async versions.
  - `ConfigureWasmBuilder`, `ConfiguresWasmBuilder`, and their async versions.

### Application Configuration Methods

Rules and conventions:

- Methods must be **public**, and can be _static_ or _instance_ methods.
- Methods name and signatures:
  - `void DecoratesApplication(WebApplication)`: used in server-side applications (e.g., `Blazor.Server`, `Api`).
  - `void DecoratesWasmApplication(WebAssemblyHost)`: used in client-side (WASM) applications (e.g., `Blazor.Client`).
  - `void InitializesServices(IServiceProvider)`: can be used on both server and client, typically in shared setup (e.g., `Blazor.App`).
  - A bootstrapper should implement **only one** of these methods.
- Async version of the methods are also supported (method names must end with _Async_), e.g., `async Task DecoratesApplicationAsync(WebApplication)`.
- Accepted method name variants:
  - `InitializeServices`, `InitializesServices`, `InitializeService`, `InitializesService`, and their async versions.
  - `DecorateApp`, `DecoratesApp`, `DecorateApplication`, `DecoratesApplication`, and their async versions.
  - `DecorateWasmApp`, `DecoratesWasmApp`, `DecorateWasmApplication`, `DecoratesWasmApplication`, and their async versions.

> A single bootstrapper can implement both types of methods.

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

