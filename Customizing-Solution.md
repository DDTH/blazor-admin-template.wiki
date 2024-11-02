[[_TOC_]]

## Solution Structure

```mermaid
flowchart LR
    Shared["`**Shared**
        Common code shared by other projects`"]
    Shared.EF["`**Shared.EF**
        Data access implemented using Entity Framework`"]
    API["`**API**
        RESTful API server`"]
    Blazor.App["`**Blazor.App**
        Blazor components shared by Blazor Server and Blazor Wasm projects`"]
    Blazor["`**Blazor**
        Blazor Server project`"]
    Blazor.Client["`**Blazor.Client**
        Blazor WebAssembly (WASM) project`"]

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
