[[_TOC_]]

## Solution Structure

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
        Blazor Server project`")
    Blazor.Client("`**Blazor.Client**
        {directory **MyApp.Blazor/MyApp.Blazor.Client/**}
        Blazor WebAssembly (WASM) project`")

    Shared --> Shared.EF
    Shared --> API
    Shared.EF --> API
    Shared --> Blazor.Client
    Blazor.App --> Blazor.Client
    Shared --> Blazor.App
    API --> Blazor
    Blazor.App --> Blazor
    Blazor.Client --> Blazor
```

## API-only Solution

If you only need a RESTFul API server, you can remove the Blazor projects from the solution. Run the following commands at the _root of the solution_ to quickly remove the Blazor projects:

```terminal
$ cd /workspace/MyApp

$ dotnet sln remove MyApp.Blazor/MyApp.Blazor/MyApp.Blazor.csproj
Project `MyApp.Blazor\MyApp.Blazor\MyApp.Blazor.csproj` removed from the solution.

$ dotnet sln remove MyApp.Blazor/MyApp.Blazor.Client/MyApp.Blazor.Client.csproj
Project `MyApp.Blazor\MyApp.Blazor.Client\MyApp.Blazor.Client.csproj` removed from the solution.

$ dotnet sln remove MyApp.Blazor/MyApp.Blazor.App/MyApp.Blazor.App.csproj
Project `MyApp.Blazor\MyApp.Blazor.App\MyApp.Blazor.App.csproj` removed from the solution.
```

> The above commands remove the Blazor projects from the solution. However, the projects' files and directories are still in the solution directory. You can manually delete them if you want.

## Change Blazor Render Mode

The Blazor projects are configured with [interactive auto-rendering mode](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes). You can change the render mode by modifying the following code in the `<head>` section of the file `MyApp.Blazor/MyApp.Blazor/Components/App.razor`:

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

also the code in the `<body>` part:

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

To learn more about Blazor render modes, see https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes.
