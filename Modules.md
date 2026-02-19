# Modules

## Module Declaration

Every `.aid` file begins with a module declaration:

```aid
// src/models/user.aid
module models.user

entity User {
    id: int
    name: string
    email: string
}
```

## Imports

```aid
module main

use std.http                     // standard library module
use std.json
use models.user.User             // specific entity from a module
use models.user.*                // all exports from a module
use utils.{ validate, sanitize } // multiple specific imports
```

## Visibility Rules

| Modifier | Scope |
|----------|-------|
| *(none)* | Public — accessible from any module that imports this one |
| `private` | Private — accessible only within the declaring module |

```aid
module auth

fn verify_token(token: string) -> result<Claims, AuthError> {
    // Public: other modules can call this
    decoded := try private_decode(token)
    return validate_claims(decoded)
}

private fn private_decode(token: string) -> result<Decoded, Error> {
    // Private: only this module can call this
}
```

## Module Organization Conventions

```
src/
├── main.aid                    // module main
├── models/
│   ├── user.aid                // module models.user
│   └── ticket.aid              // module models.ticket
├── handlers/
│   ├── auth.aid                // module handlers.auth
│   └── tickets.aid             // module handlers.tickets
└── reasoning/
    ├── classifier.aid          // module reasoning.classifier
    └── router.aid              // module reasoning.router
```

Module names map directly to the file path within `src/`. This convention keeps the codebase navigable as it grows.
