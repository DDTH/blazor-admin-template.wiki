[[_TOC_]]

## Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/en-us/download) or later
- An IDE or code editor that supports .NET development, such as [Visual Studio Code](https://code.visualstudio.com/), [Visual Studio](https://visualstudio.microsoft.com/), or [Rider](https://www.jetbrains.com/rider/).

## Install the template

The template is made available as a NuGet package. To install it, run the following command:

```sh
$ dotnet new install Ddth.Templates.Blazor
```

If the installation is successful, you should see a message similar to the following:

```terminal
$ dotnet new install Ddth.Templates.Blazor
The following template packages will be installed:
   Ddth.Templates.Blazor

Success: Ddth.Templates.Blazor::1.1.0 installed the following templates:
Template Name          Short Name  Language  Tags
---------------------  ----------  --------  ------------------------------------------------------------------------------
Blazor Admin Template  bat         [C#]      Blazor/Admin Template/AdminCP/Web API/WebAPI/API/Web Assembly/WebAssembly/WASM
```

Verify that the template is installed and available to use by running the following command:

```sh
$ dotnet new list blazor
```

You should see the `bat` template listed in the output.

```terminal
$ dotnet new list blazor
These templates matched your input: 'blazor'

Template Name                      Short Name  Language  Tags
---------------------------------  ----------  --------  ------------------------------------------------------------------------------
Blazor Admin Template              bat         [C#]      Blazor/Admin Template/AdminCP/Web API/WebAPI/API/Web Assembly/WebAssembly/WASM
Blazor Web App                     blazor      [C#]      Web/Blazor/WebAssembly
Blazor WebAssembly Standalone App  blazorwasm  [C#]      Web/Blazor/WebAssembly/PWA
```

## Create a new .NET solution using the template

Once the template is installed, you can create a new solution based on the template with the following command

```sh
$ dotnet new bat -n MyApp
```

The command above creates a new solution named `MyApp` in the _current directory_. You can replace `MyApp` with your desired solution name.

If can use the `-o` option to specify a different output directory for the new solution:

```sh
$ dotnet new bat -n MyApp -o /workspaces/MyApp
```

Once the command completes, you should see the following files and directories created:

```terminal
$ dotnet new bat -n MyApp -o /workspaces/MyApp
The template "Blazor Admin Template" was created successfully.

$ ls -la /workspaces/MyApp/
total 95
drwxr-xr-x 1 SOUTHPACIFIC+thanhn 4096     0 Nov  2 01:34 ./
drwxr-xr-x 1 SOUTHPACIFIC+thanhn 4096     0 Nov  2 01:34 ../
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096   361 Nov  2 01:34 .dockerignore
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096 38456 Nov  2 01:34 .editorconfig
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096   485 Nov  2 01:34 .gitattributes
drwxr-xr-x 1 SOUTHPACIFIC+thanhn 4096     0 Nov  2 01:34 .github/
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096  6914 Nov  2 01:34 .gitignore
drwxr-xr-x 1 SOUTHPACIFIC+thanhn 4096     0 Nov  2 01:34 dbschema/
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096  1926 Nov  2 01:34 Dockerfile
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096  1520 Nov  2 01:34 Dockerfile.win
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096  1076 Nov  2 01:34 LICENSE.md
drwxr-xr-x 1 SOUTHPACIFIC+thanhn 4096     0 Nov  2 01:34 MyApp.Api/
drwxr-xr-x 1 SOUTHPACIFIC+thanhn 4096     0 Nov  2 01:34 MyApp.Blazor/
drwxr-xr-x 1 SOUTHPACIFIC+thanhn 4096     0 Nov  2 01:34 MyApp.Shared/
drwxr-xr-x 1 SOUTHPACIFIC+thanhn 4096     0 Nov  2 01:34 MyApp.Shared.EF/
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096  4053 Nov  2 01:34 MyApp.sln
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096  1670 Nov  2 01:34 README.md
-rw-r--r-- 1 SOUTHPACIFIC+thanhn 4096   281 Nov  2 01:34 RELEASE-NOTES.md
```
