**Table of Contents**

- [Define a custom claim/permission](#define-a-custom-claimpermission)
- [Define a custom authorization policy](#define-a-custom-authorization-policy)

## Define a custom claim/permission

Using the default generated structure, custom claims/permissions can be defined in the `BuiltinClaims`, under the `Bat.Shared.Identity` namespace, in the `Shared` project.

Conventions used in the template:

- The claim type is prefixed by `#`.
- There are two types of claims: roles, which have type `#role`, and permissions, which have type `#perm`.

Once the custom claims/permissions are defined, remember to add them to the `ALL_CLAIMS_*` collections and they are ready to be used in the application.

## Define a custom authorization policy

Using the default generated structure, custom authorization policies can be defined in the `BuiltinPolicies`, under the `Bat.Shared.Identity` namespace, in the `Shared` project.

Once the custom authorization policies are defined, they are ready to be used in the application.