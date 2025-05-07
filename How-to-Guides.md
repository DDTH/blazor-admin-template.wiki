**Table of Contents**

- [Define a custom claim/permission](#define-a-custom-claimpermission)
- [Define a custom authorization policy](#define-a-custom-authorization-policy)
- [Implement an API](#implement-an-api)

## Define a custom claim/permission

Using the default generated structure, custom claims/permissions can be defined in the `BuiltinClaims`, under the `Bat.Shared.Identity` namespace, in the `Shared` project.

Conventions used in the template:

- The claim type is prefixed by `#`.
- There are two types of claims: roles, which have type `#role`, and permissions, which have type `#perm`.

Once the custom claims/permissions are defined, remember to add them to the `ALL_CLAIMS_*` collections and they are ready to be used in the application.

## Define a custom authorization policy

Using the default generated structure, custom authorization policies can be defined in the `BuiltinPolicies`, under the `Bat.Shared.Identity` namespace, in the `Shared` project.

Once the custom authorization policies are defined, they are ready to be used in the application.

## Implement an API

This template adopts the [ASP.NET Core controller-based web APIs](https://learn.microsoft.com/en-us/aspnet/core/web-api/) approach:

- API controllers are automatically discovered and registered if they are annotated with the `[ApiController]` attribute.
- Controllers can be placed in any assembly; however, this template organizes them within the `Api` project.
- Use the `[Authorize]` attribute to secure API endpoints.
- API controllers may extend the `ApiBaseController` class, which offers utility methods and properties to simplify development.
