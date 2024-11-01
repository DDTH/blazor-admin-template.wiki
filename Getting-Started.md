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
$ dotnet new list
```

You should see the `bat` template listed in the output.

```terminal
$ dotnet new list
These templates matched your input:

Template Name                                 Short Name                  Language    Tags
--------------------------------------------  --------------------------  ----------  ------------------------------------------------------------------------------
.NET Aspire App Host                          aspire-apphost              [C#]        Common/.NET Aspire/Cloud
.NET Aspire Empty App                         aspire                      [C#]        Common/.NET Aspire/Cloud/Web/Web API/API/Service
.NET Aspire Service Defaults                  aspire-servicedefaults      [C#]        Common/.NET Aspire/Cloud/Web/Web API/API/Service
.NET Aspire Starter App                       aspire-starter              [C#]        Common/.NET Aspire/Blazor/Web/Web API/API/Service/Cloud
.NET Aspire Test Project (MSTest)             aspire-mstest               [C#]        Common/.NET Aspire/Cloud/Web/Web API/API/Service/Test
.NET Aspire Test Project (NUnit)              aspire-nunit                [C#]        Common/.NET Aspire/Cloud/Web/Web API/API/Service/Test
.NET Aspire Test Project (xUnit)              aspire-xunit                [C#]        Common/.NET Aspire/Cloud/Web/Web API/API/Service/Test
API Controller                                apicontroller               [C#]        Web/ASP.NET
ASP.NET Core Empty                            web                         [C#],F#     Web/Empty
ASP.NET Core gRPC Service                     grpc                        [C#]        Web/gRPC/API/Service
ASP.NET Core Web API                          webapi                      [C#],F#     Web/Web API/API/Service
ASP.NET Core Web API (native AOT)             webapiaot                   [C#]        Web/Web API/API/Service
ASP.NET Core Web App (Model-View-Controller)  mvc                         [C#],F#     Web/MVC
ASP.NET Core Web App (Razor Pages)            webapp,razor                [C#]        Web/MVC/Razor Pages
Blazor Admin Template                         bat                         [C#]        Blazor/Admin Template/AdminCP/Web API/WebAPI/API/Web Assembly/WebAssembly/WASM
Blazor Web App                                blazor                      [C#]        Web/Blazor/WebAssembly
Blazor WebAssembly Standalone App             blazorwasm                  [C#]        Web/Blazor/WebAssembly/PWA
Class Library                                 classlib                    [C#],F#,VB  Common/Library
Console App                                   console                     [C#],F#,VB  Common/Console
...
```
