[[_TOC_]]

## Solution Structure

```mermaid
flowchart LR
    Shared["`**Shared**
        Common code shared by other projects`"]
    Shared.EF["`**Shared.EF**
        Data access implemented using Entity Framework`"]

    Shared --> Shared.EF
```
