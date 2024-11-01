[[_TOC_]]

# Introduction

Blazor Admin Template (BAT) is a .NET solution template aiming to help developers quickly create an Admin Control Panel application with Blazor.

**Features:**

- Template to rapidly generate a .NET solution, including:
  - A RESTful API project that can function independently to build an API server.
  - Blazor Server and Blazor WebAssembly (WASM) projects configured with [interactive auto-rendering mode](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes).
  - Shared projects for common code and resources.
- UI components and layouts built on [CoreUI Free Bootstrap Admin Template](https://coreui.io/product/free-bootstrap-admin-template/).
- Authentication and authorization using JWT and [ASP.NET Core Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity).
- Sample database access implementation using [Entity Framework](https://learn.microsoft.com/en-us/ef/core/).
- GitHub Actions workflows:
  - `dependabot.yaml`, `automerge-dependabot.yaml`: Automatically update dependencies and merge PRs from Dependabot.
  - `ci.yaml`: Automate builds, tests, and code coverage reporting.
  - `release.yaml`: Automatically create new releases.
  - `codeql.yaml`: Perform automated CodeQL security analysis.
- Sample [Dockerfiles](https://docs.docker.com/get-started/overview/) to build Docker images for both Linux and Windows environments.
- Sample files included: README, LICENSE, RELEASE-NOTES and `.gitignore`.

**Live Demo:**

[https://demo-bat.gpvcloud.com/](https://demo-bat.gpvcloud.com/)

![BAT Landing page](./images/bat-screen01.png "Landing page")

![BAT Dashboard](./images/bat-screen02.png "Dashboard")

# Quick Start

Install (or update) the package from NuGet to make the template available:

```sh
$ dotnet new install Ddth.Templates.Blazor
```

After the package is installed, create a new solution using the template:

```sh
$ dotnet new bat -n MyApp
```

The above command will create a new solution named MyApp in the current directory.
