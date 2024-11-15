**Table of Contents**

[[_TOC_]]

## Define a custom claim/permission

Using the default generated structure, custom claims/permissions can be defined in the `BuiltinClaims`, under the `Bat.Shared.Identity` namespace, in the `Shared` project.

Conventions used in the template:

- The claim type is prefixed by `#`.
- There are two types of claims: roles, which have type `#role`, and permissions, which have type `#perm`.

## Define a custom authorization policy

Using the default generated structure, custom authorization policies can be defined in the `BuiltinPolicies`, under the `Bat.Shared.Identity` namespace, in the `Shared` project.
