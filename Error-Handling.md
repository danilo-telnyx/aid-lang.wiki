# Error Handling

AID uses the `result<T, E>` type for explicit error handling. There are no exceptions. Every function that can fail declares it in its return type.

## The `result` Type

```
result<T, E>
├── Ok(T)       // success, contains value of type T
└── Err(E)      // failure, contains error of type E
```

## Returning Errors

```aid
fn parse_port(input: string) -> result<int, ParseError> {
    port := try_parse_int(input)
    if port < 0 || port > 65535 {
        return Err(ParseError { message: "Port out of range: " + input })
    }
    return Ok(port)
}
```

## The `try` Keyword

`try` propagates errors upward. If the expression evaluates to `Err`, the enclosing function immediately returns that error. If `Ok`, the value is unwrapped.

```aid
fn load_config(path: string) -> result<Config, Error> {
    content := try read_file(path)          // returns Err if read fails
    data := try parse_json(content)         // returns Err if parse fails
    config := try validate(data)            // returns Err if validation fails
    return Ok(config)
}
```

Without `try`, the equivalent code requires deeply nested match statements:

```aid
fn load_config(path: string) -> result<Config, Error> {
    match read_file(path) {
        Ok(content) => {
            match parse_json(content) {
                Ok(data) => {
                    match validate(data) {
                        Ok(config) => return Ok(config)
                        Err(e) => return Err(e)
                    }
                }
                Err(e) => return Err(e)
            }
        }
        Err(e) => return Err(e)
    }
}
```

## Custom Error Types

```aid
entity ApiError {
    code: int
    message: string
    details: option<string> = None
}

fn handle_request(req: Request) -> result<Response, ApiError> {
    if !req.has_auth() {
        return Err(ApiError { code: 401, message: "Unauthorized" })
    }
    // ...
}
```

## The `option` Type

For values that may not exist (but are not errors):

```aid
fn find_user(id: int) -> option<User> {
    // returns Some(user) or None
}

// Unwrap with default
user := find_user(42).unwrap_or(default_user)

// Convert to result for error propagation
fn get_user_name(id: int) -> result<string, Error> {
    user := try find_user(id).ok_or(Error { message: "Not found" })
    return Ok(user.name)
}
```
