**Blazor Admin Template (BAT)** is a .NET solution template designed to help developers quickly create an Admin Control Panel application with Blazor.

**Table of Contents**

- [Features](#features)
- [Live demo](./Live-Demo)
- [Quick start](#quick-start)

## Features

- .NET solution template, including:
  - A RESTful API project, which can function independently to build an API server.
  - Blazor Server and Blazor WebAssembly (WASM) projects configured with [interactive auto-rendering mode](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes).
  - Shared projects for common code and resources.
- UI components and layouts based on [CoreUI Free Bootstrap Admin Template](https://coreui.io/product/free-bootstrap-admin-template/).
- JWT-based authentication and authorization, integrated with [ASP.NET Core Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity).
- Authentication using external providers:
  - [ ] Apple
  - [ ] Facebook
  - [X] GitHub
  - [ ] Google
  - [X] LinkedIn
  - [X] Microsoft
  - [ ] Twitter/X
- Sample database access implementation using [Entity Framework](https://learn.microsoft.com/en-us/ef/core/).
- Sample [Dockerfiles](https://docs.docker.com/get-started/overview/) for building Docker images for Linux and Windows environments.
- Other sample files: README, LICENSE, RELEASE-NOTES and `.gitignore`.
- GitHub Actions workflows:
  - `dependabot.yaml`, `automerge-dependabot.yaml`: Automatically update dependencies and merge PRs from Dependabot.
  - `ci.yaml`: Automate builds, tests, and code coverage reporting.
  - `release.yaml`: Automatically create new releases.
  - `codeql.yaml`: Perform automated CodeQL security analysis.

## Quick Start

Install (or update) the package from NuGet to make the template available:

```sh
$ dotnet new install Ddth.Templates.Blazor
```

After installation, create a new solution using the template:

```sh
$ dotnet new bat -n MyApp
```

The above command will create a new solution named `MyApp` in the current directory.
