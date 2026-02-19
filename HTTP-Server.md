# HTTP Server

AID is an API-first language. HTTP server capabilities are built into the standard library as first-class constructs.

## Creating a Server

```aid
use std.http

server := http.new(port: 8080)
server := http.new(port: 443, host: "0.0.0.0", tls: true)
```

## Route Registration

```aid
server.get("/path")    => fn(req) -> Response { ... }
server.post("/path")   => fn(req) -> Response { ... }
server.put("/path")    => fn(req) -> Response { ... }
server.patch("/path")  => fn(req) -> Response { ... }
server.delete("/path") => fn(req) -> Response { ... }
```

## Path Parameters

```aid
server.get("/users/:id") => fn(req) -> Response {
    id := req.param("id")      // string
    id := req.param_int("id")  // int (returns result)
    // ...
}

server.get("/files/*path") => fn(req) -> Response {
    path := req.param("path")  // captures everything after /files/
    // ...
}
```

## Request Object

```aid
entity Request {
    method: string                     // "GET", "POST", etc.
    path: string                       // "/users/42"
    headers: map<string, string>
    query: map<string, string>
    body: Body

    fn param(name: string) -> string
    fn param_int(name: string) -> result<int, ParseError>
    fn header(name: string) -> option<string>
    fn has_auth() -> bool
}

entity Body {
    raw: string
    fn json<T>() -> result<T, ParseError>
    fn text() -> string
    fn bytes() -> array<byte>
}
```

## Response Object

```aid
entity Response {
    status: int = 200
    headers: map<string, string> = {}
    body: string = ""
}

// Factory methods
Response.json(data)                           // 200 + JSON body
Response.json(data, status: 201)              // custom status
Response.text("Hello")                        // 200 + plain text
Response.error(message: "Not found", status: 404)
Response.redirect(url: "/login")              // 302 redirect
Response.empty(status: 204)                   // no body
```

## Middleware

```aid
fn logger(next: fn(Request) -> Response) -> fn(Request) -> Response {
    return fn(req) -> Response {
        start := time.now()
        response := next(req)
        duration := time.since(start)
        log(req.method + " " + req.path + " → " + response.status.to_string() + " (" + duration + ")")
        return response
    }
}

fn cors(next: fn(Request) -> Response) -> fn(Request) -> Response {
    return fn(req) -> Response {
        response := next(req)
        response.headers["Access-Control-Allow-Origin"] = "*"
        return response
    }
}

// Apply middleware
server.use(logger)
server.use(cors)
```

## Route Grouping

```aid
api := server.group("/api/v1")
api.use(auth_middleware)

api.get("/users")      => list_users
api.post("/users")     => create_user
api.get("/users/:id")  => get_user
```
