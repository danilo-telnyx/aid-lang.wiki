# Functions

## Declaration

```aid
fn greet(name: string) -> string {
    return "Hello, " + name
}
```

## Single-Expression Shorthand

When a function body is a single expression, use `=>`:

```aid
fn double(x: int) -> int => x * 2
fn is_admin(user: User) -> bool => user.role == "admin"
```

## Multiple Return Values

```aid
fn divide(a: float, b: float) -> (float, bool) {
    if b == 0.0 {
        return (0.0, false)
    }
    return (a / b, true)
}

(result, ok) := divide(10.0, 3.0)
```

## Named Parameters

Parameters can be passed by name for clarity at the call site:

```aid
fn create_server(host: string, port: int, tls: bool) -> Server {
    // ...
}

server := create_server(host: "0.0.0.0", port: 443, tls: true)
```

## Default Parameters

```aid
fn connect(host: string, port: int = 5432, timeout: int = 30) -> Connection {
    // ...
}

conn := connect("localhost")                    // port=5432, timeout=30
conn := connect("localhost", timeout: 10)       // port=5432, timeout=10
```

## Lambdas

Anonymous functions (lambdas) use the same `fn` keyword:

```aid
numbers := [1, 2, 3, 4, 5]
evens := numbers.filter(fn(n) => n % 2 == 0)
doubled := numbers.map(fn(n) => n * 2)
```

## Async Functions

Asynchronous functions are declared with `async` and return a future that must be awaited:

```aid
async fn fetch(url: string) -> result<string, HttpError> {
    response := await http.get(url)
    return Ok(response.body)
}

// Usage
data := await fetch("https://api.example.com/data")
```

## Visibility

Functions are **public by default** within their module. Use `private` to restrict:

```aid
fn public_handler(req: Request) -> Response { ... }         // accessible from other modules

private fn internal_logic(data: string) -> string { ... }   // only accessible in this module
```

See [[Modules]] for more on visibility rules.
