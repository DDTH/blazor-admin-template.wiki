**Table of Contents**

- [Authentication with Social Accounts](#authentication-with-social-accounts):
  - [GitHub](#github-authentication) - [LinkedIn](#linkedin-authentication) - [Microsoft](#microsoft-authentication).
- [Preconfigured GitHub Actions](#preconfigured-github-actions):
  - [dependabot.yaml](#dependabotyaml) - [codeql.yaml](#codeqlyaml) - [ci.yaml](#ciyaml) - [release.yaml](#releaseyaml).

## Authentication with Social Accounts

The Blazor Admin Template includes built-in support for social account authentication. Currently, it supports GitHub, LinkedIn, and Microsoft accounts. The following sections provide setup instructions for each provider.

### GitHub Authentication

To enable GitHub authentication, follow the [GitHub documentation](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app) to create a new OAuth application and obtain the **Client ID** and **Client Secret**.

Configure these values under the `Authentication:GitHub` section in the `appsettings.json` file of the `Blazor` project. Example:

```json
{
  ...
  "Authentication": {
	"GitHub": {
      "ClientId": "your-client-id",
      "ClientSecret": "your-client-secret"
    },
	...
  },
  ...
}
```

> **⚠️ Important:** Avoid storing your client secret in plain text `appsettings.json` file. Use a secret manager or environment variables to secure sensitive information. When using environment variables, set the `Authentication__GitHub__ClientId` and `Authentication__GitHub__ClientSecret` variables in your environment to store the client ID and secret.

### LinkedIn Authentication

To enable LinkedIn authentication, first [register your application on the LinkedIn Developer Portal](https://www.linkedin.com/developers/apps) to obtain a **Client ID** and **Client Secret**.

Configure these values under the `Authentication:LinkedIn` section in the `appsettings.json` file of the `Blazor` project. Example:

```json
{
  ...
  "Authentication": {
	"LinkedIn": {
      "ClientId": "your-client-id",
      "ClientSecret": "your-client-secret"
    },
	...
  },
  ...
}
```

> **⚠️ Important:** Avoid storing your client secret in plain text `appsettings.json` file. Use a secret manager or environment variables to secure sensitive information. When using environment variables, set the `Authentication__LinkedIn__ClientId` and `Authentication__LinkedIn__ClientSecret` variables in your environment to store the client ID and secret.

For more details on LinkedIn authentication, refer to the official documentation:
- [Authorization Code Flow (3-legged OAuth)](https://learn.microsoft.com/en-us/linkedin/shared/authentication/authorization-code-flow)
- [Client Credential Flow (2-legged OAuth)](https://learn.microsoft.com/en-us/linkedin/shared/authentication/client-credentials-flow)

### Microsoft Authentication

To enable authentication with Microsoft accounts, start by [registering an application in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app). Once registered, note the **Application (client) ID**, generate a **Client Secret** under the _Certificates & secrets_ section, and record your **Tenant ID**.

To enable authentication with Microsoft accounts, first follow the [Microsoft Entra ID document](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) to register an application in Microsoft Entra ID. After registration, note the **Application (client) ID** and [generate a **Client Secret**](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials?tabs=client-secret) under _Certificates & secrets_ section. Also, note your **Tenant ID**.

Add these values under the `Authentication:Microsoft` section in the `appsettings.json` file of your `Blazor` project. Example:

```json
{
  ...
  "Authentication": {
	"Microsoft": {
      "TenantId": "your-tentant-id-or-common",
      "ClientId": "your-client-id",
      "ClientSecret": "your-client-secret"
    }
	...
  },
  ...
}
```

> **⚠️ Important:** Never store your client secret in plain text in `appsettings.json`. Use a secret manager or environment variables to protect sensitive information. If using environment variables, set the `Authentication__Microsoft__TenantId`, `Authentication__Microsoft__ClientId` and `Authentication__Microsoft__ClientSecret` variables in your environment to store the tenant ID, client ID and secret.

**Note on Tenant ID:** You can use your specific Microsoft Entra tenant ID or `"common"` to allow users from any Microsoft tenant to sign in.

For more information on authentication with Microsoft accounts, refer to the official documentation:
- [Microsoft identity platform and OAuth 2.0 authorization code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow)

## Preconfigured GitHub Actions

The Blazor Admin Template comes with a collection of preconfigured [GitHub Actions](https://docs.github.com/en/actions) workflows designed to streamline common development tasks. These workflows automate processes such as building, testing, and deploying your application. The sections below outline each workflow and its specific purpose.

Unless otherwise noted, all workflows are located in the `.github/workflows` directory of the repository.

> Tailor these workflows to fit your project's needs. Feel free to customize triggers, steps, or configurations - or remove workflows entirely if they're not relevant to your setup.

### `dependabot.yaml`

This workflow automatically checks for outdated dependencies in your project and creates pull requests (PRs) to update them. It is located in the `.github` directory and runs on a weekly schedule (every weekend). You can customize the workflow to better fit your needs, including the schedule, update rules, and more.

For more details, see the official [GitHub Dependabot documentation](https://docs.github.com/en/code-security/getting-started/dependabot-quickstart-guide).

The template also includes a companion workflow, `automerge-dependabot.yaml`, which automatically merges PRs created by Dependabot. This workflow is triggered when the [`ci.yaml`](#ciyaml) workflow completes successfully for a Dependabot-generated PR.

### `codeql.yaml`

This workflow performs automated security analysis of your code using [CodeQL](https://codeql.github.com/). It is scheduled to run weekly on weekend and on every push and pull request to any branch. The results are available in the `Security` tab of your GitHub repository.

### `ci.yaml`

This workflow is triggered on every push and pull request to any branch. It builds the solution, runs unit tests, and performs a basic validation of the Dockerfile by building and running the image.

Additionally, it automatically drafts a release by compiling changelog information from commit messages. The release is informational only and is _not_ published.

### `release.yaml`

This workflow is triggered when a pull request (PR) is merged into the `release` branch. It starts by invoking the `ci.yaml` workflow to validate the merged changes. If the validation passes, it creates a new release, tags the commit with the appropriate version number, and publishes the release to the GitHub repository.

After the release is published, the workflow creates a PR to the `main` branch to merge changes from `release`. **Note:** This PR is _not_ merged automatically.

Feel free to customize the release process to fit your project's needs.

## Program.cs and Application bootstrapping

In the Blazor Admin Template, `Program.cs` typically doesn't require modification. Instead, application setup is handled through bootstrappers—classes marked with the `[Bootstrapper]` attribute. Bootstrappers can be placed anywhere in the assembly and are auto-discovered by the application. For organization purposes, it is suggested place them in the `Bootstrap` namespace.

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
