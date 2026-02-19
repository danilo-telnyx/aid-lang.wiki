# Contracts

> **Status: Planned** — This feature is designed but not yet implemented.

Contracts combine interfaces with AI-generated validation. Describe validation rules in natural language; the Cortex generates type-safe, efficient validation code at compile time.

## Syntax

```aid
contract <Name> {
    "<validation rule in natural language>"
    "<another rule>"

    fn <method>(<params>) -> <return_type>
}
```

A contract contains two types of declarations:
1. **Rules** — Quoted strings describing validation requirements in natural language
2. **Methods** — Function signatures that the contract enforces

## Example

```aid
contract UserAPI {
    "User ID must be a positive integer"
    "Email must contain exactly one @ symbol followed by a valid domain"
    "Name must be between 2 and 100 characters"
    "Name must not contain HTML tags or script injections"
    "Role must be one of: admin, editor, viewer"
    "If role is admin, email domain must be @company.com"

    fn create(user: User) -> result<User, ValidationError>
    fn get(id: int) -> option<User>
    fn update(id: int, changes: UserPatch) -> result<User, ValidationError>
    fn delete(id: int) -> result<bool, ValidationError>
}
```

## How Rules Become Validators

1. **Parse rules** — Each quoted string is analyzed as a validation requirement
2. **Map to types** — The Cortex identifies which fields of which entities each rule applies to
3. **Generate validators** — For each rule, a type-safe validation function is generated
4. **Wrap methods** — Every method is wrapped with automatic validation of its inputs

The generated validators are visible in auto-documentation for full transparency.

## Implementing Contracts

```aid
module handlers.users

use contracts.UserAPI

implement UserAPI {
    fn create(user: User) -> result<User, ValidationError> {
        // Validation runs automatically before this code executes
        saved := try db.insert(user)
        return Ok(saved)
    }

    fn get(id: int) -> option<User> {
        // ID validation runs automatically (must be positive)
        return db.find_by_id(id)
    }

    fn update(id: int, changes: UserPatch) -> result<User, ValidationError> {
        user := try db.update(id, changes)
        return Ok(user)
    }

    fn delete(id: int) -> result<bool, ValidationError> {
        return db.delete(id)
    }
}
```

## ValidationError Entity

AID provides a built-in `ValidationError`:

```aid
entity ValidationError {
    field: string           // which field failed
    rule: string            // the natural language rule that was violated
    value: string           // the offending value (as string)
    code: string = ""       // optional machine-readable code
}
```

## Auto-Documentation Output

Contracts produce rich documentation because the rules are already natural language:

| Method | Parameters | Returns | Validations Applied |
|--------|-----------|---------|---------------------|
| create | user: User | result<User, ValidationError> | Rules 1-6 |
| get | id: int | option<User> | Rule 1 |
| update | id: int, changes: UserPatch | result<User, ValidationError> | Rules 1-6 |
| delete | id: int | result<bool, ValidationError> | Rule 1 |
