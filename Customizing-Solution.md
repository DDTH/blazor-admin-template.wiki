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
