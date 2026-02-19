# Entities

Entities are AID's structured data types, equivalent to structs in Rust or Go. They define the shape of data.

## Declaration

```aid
entity User {
    id: int
    name: string
    email: string
    role: string = "viewer"         // default value
    created_at: string = now()      // default from function (evaluated at instantiation)
}
```

Fields without defaults are required. The compiler reports missing fields as errors.

## Instantiation

```aid
user := User {
    id: 1,
    name: "Danilo",
    email: "danilo@example.com"
    // role defaults to "viewer"
    // created_at defaults to now()
}
```

## Nested Entities

```aid
entity Address {
    street: string
    city: string
    country: string
}

entity Company {
    name: string
    address: Address
    employees: array<User>
}
```

## Entity Methods

Entities can have associated methods:

```aid
entity Circle {
    radius: float

    fn area() -> float => 3.14159 * radius * radius

    fn scale(factor: float) -> Circle {
        return Circle { radius: radius * factor }
    }
}

c := Circle { radius: 5.0 }
a := c.area()              // 78.539...
bigger := c.scale(2.0)     // Circle { radius: 10.0 }
```

## Immutability Behavior

Entity instances follow the same immutability rules as all AID bindings:

- **Immutable binding** — no fields can be modified
- **Mutable binding (`mut`)** — fields can be modified

```aid
user := User { id: 1, name: "Dan", email: "dan@x.com" }
user.name = "Danilo"    // ❌ COMPILE ERROR

mut user := User { id: 1, name: "Dan", email: "dan@x.com" }
user.name = "Danilo"    // ✅ OK
```

Note that methods like `scale` above return a **new** entity rather than modifying the original — this is the idiomatic pattern in AID.
