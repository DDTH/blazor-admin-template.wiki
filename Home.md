**Blazor Admin Template (BAT)** is a .NET solution template designed to help developers quickly create an Admin Control Panel application with Blazor.

**Table of Contents**

- [Features](#features)
- [Live Demo](#live-demo)
- [Quick Start](#quick-start)

## Features

- .NET solution template, including:
  - A RESTful API project, which can function independently to build an API server.
  - Blazor Server and Blazor WebAssembly (WASM) projects configured with [interactive auto-rendering mode](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes).
  - Shared projects for common code and resources.
- UI components and layouts based on [CoreUI Free Bootstrap Admin Template](https://coreui.io/product/free-bootstrap-admin-template/).
- JWT-based authentication and authorization, integrated with [ASP.NET Core Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity).
- Sample database access implementation using [Entity Framework](https://learn.microsoft.com/en-us/ef/core/).
- GitHub Actions workflows:
  - `dependabot.yaml`, `automerge-dependabot.yaml`: Automatically update dependencies and merge PRs from Dependabot.
  - `ci.yaml`: Automate builds, tests, and code coverage reporting.
  - `release.yaml`: Automatically create new releases.
  - `codeql.yaml`: Perform automated CodeQL security analysis.
- Sample [Dockerfiles](https://docs.docker.com/get-started/overview/) for building Docker images for Linux and Windows environments.
- Other sample files: README, LICENSE, RELEASE-NOTES and `.gitignore`.

## Live Demo

See BAT in action at [https://demo-bat.gpvcloud.com/](https://demo-bat.gpvcloud.com/)

Or try it on your local machine with Docker (linux/amd64 and linux/arm64):

```sh
$ docker run -p 8080:8080 --name bat-demo btnguyen2k/bat
```

or with Docker on Windows (windows/amd64):

```powershell
PS> docker run -p 8080:8080 --name bat-demo btnguyen2k/bat-windows:win
```

Then open your browser and navigate to [http://localhost:8080/](http://localhost:8080/)

![BAT Landing page](./images/bat-demo-landing.png "Landing page")

![BAT Dashboard](./images/bat-demo-dashboard.png "Dashboard")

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
