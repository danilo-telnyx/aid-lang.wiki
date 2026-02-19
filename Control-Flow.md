# Control Flow

## If/Else

```aid
if temperature > 30 {
    alert("Too hot")
} else if temperature < 0 {
    alert("Freezing")
} else {
    log("Normal")
}
```

Conditionals are **expressions** — they return values:

```aid
label := if score > 90 { "excellent" } else if score > 70 { "good" } else { "needs work" }
```

## Pattern Matching

`match` is AID's primary branching construct. It must be **exhaustive** — all possible values must be covered (use `_` as a wildcard).

```aid
match status_code {
    200 => handle_success(body)
    201 => handle_created(body)
    400 => handle_bad_request()
    401 | 403 => handle_unauthorized()      // multiple values
    404 => handle_not_found()
    500..599 => handle_server_error()       // range
    _ => handle_unknown(status_code)        // wildcard (required)
}
```

Match on entity types:

```aid
match event {
    UserCreated(user) => send_welcome(user)
    UserDeleted(id) => cleanup(id)
    _ => log("Unknown event")
}
```

Match is an expression:

```aid
message := match role {
    "admin" => "Full access granted"
    "editor" => "Edit access granted"
    _ => "Read-only access"
}
```

## For-In Loops

Iterate over collections:

```aid
for user in users {
    send_notification(user)
}
```

With index using `enumerate()`:

```aid
for (i, user) in users.enumerate() {
    log(i.to_string() + ": " + user.name)
}
```

## While Loops

Condition-based iteration:

```aid
mut attempts := 0
while attempts < 3 {
    if try_connect() {
        break
    }
    attempts = attempts + 1
}
```

## Break and Continue

```aid
for item in items {
    if item.skip { continue }     // skip to next iteration
    if item.stop { break }        // exit loop
    process(item)
}
```
