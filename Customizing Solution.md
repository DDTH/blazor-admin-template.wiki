**Table of Contents**

- [Solution Structure](#solution-structure)
- [API-only Solution](#api-only-solution)
- [Change Blazor Render Mode](#change-blazor-render-mode)
- [appsettings.json](#appsettings-json)

## Solution Structure

![BAT Solution Structure](./images/bat-solution-structure.png "BAT Solution Structure")

```mermaid
flowchart LR
    Shared("`**Shared**
        {directory **MyApp.Shared/**}
        Common code shared by other projects`")
    Shared.EF("`**Shared.EF**
        {directory **MyApp.Shared.EF/**}
        Data access implemented using Entity Framework`")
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

    Shared --refby--> Shared.EF
    Shared --refby--> API
    Shared.EF --refby--> API
    Shared --refby--> Blazor.Client
    Blazor.App --refby--> Blazor.Client
    Shared --refby--> Blazor.App
    API --refby--> Blazor
    Blazor.App --refby--> Blazor
    Blazor.Client --refby--> Blazor
```

## API-only Solution

If only a RESTful API server is needed, the Blazor projects can be removed. Run these commands in the solution root to remove them:

```terminal
$ cd /workspace/MyApp

$ dotnet sln remove MyApp.Blazor/MyApp.Blazor/MyApp.Blazor.csproj
Project `MyApp.Blazor\MyApp.Blazor\MyApp.Blazor.csproj` removed from the solution.

$ dotnet sln remove MyApp.Blazor/MyApp.Blazor.Client/MyApp.Blazor.Client.csproj
Project `MyApp.Blazor\MyApp.Blazor.Client\MyApp.Blazor.Client.csproj` removed from the solution.

$ dotnet sln remove MyApp.Blazor/MyApp.Blazor.App/MyApp.Blazor.App.csproj
Project `MyApp.Blazor\MyApp.Blazor.App\MyApp.Blazor.App.csproj` removed from the solution.
```

> Note: These commands only remove the projects from the solution. To delete their files, remove the directories manually.

## Change Blazor Render Mode

The Blazor projects are configured with [interactive auto-rendering mode](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes). To change the render mode, modify the following code in the `<head>` section of `MyApp.Blazor/MyApp.Blazor/Components/App.razor`:

```html
    <!--
        Docs: https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes
        - Recommend to turn off prerender (prerender: false)
        - new InteractiveServerRenderMode(...) to use interactive SSR.
        - new InteractiveWebAssemblyRenderMode(...) to use interactive CSR.
        - new InteractiveAutoRenderMode(...) to use "auto" mode.
    -->
    <HeadOutlet @rendermode="new InteractiveAutoRenderMode(prerender: false)" />
</head>
```

And in the `<body>` section:

```html
<body>
    <!--
        Docs: https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes
        - Recommend to turn off prerender (prerender: false)
        - new InteractiveServerRenderMode(...) to use interactive SSR.
        - new InteractiveWebAssemblyRenderMode(...) to use interactive CSR.
        - new InteractiveAutoRenderMode(...) to use "auto" mode.
    -->
    <Routes @rendermode="new InteractiveAutoRenderMode(prerender: false)" />
    <script src="_framework/blazor.web.js"></script>
```

For more information, see [ASP.NET Core Blazor render modes](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes).

## appsettings.json

There are 3 `appsettings.json` files in the solution:

- `MyApp.API/appsettings.json`
- `MyApp.Blazor/MyApp.Blazor/appsettings.json`
- `MyApp.Blazor/MyApp.Blazor.Client/wwwroot/appsettings.json`

If only the API server is needed, you can ignore the `appsettings.json` files in the Blazor projects. In fact, all Blazor project directories, files, and resources can be removed from the solution. Likewise, if building the Blazor application, you can ignore the `appsettings.json` file in the API project.

For Blazor applications:
- The `appsettings.json` file in `wwwroot` of the Blazor Client project serves as a lightweight config for WASM mode.
- The file in the Blazor (server) project is the main configuration file.
