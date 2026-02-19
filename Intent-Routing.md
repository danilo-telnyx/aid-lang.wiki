# Intent Routing

> **Status: ✅ Implemented** (v0.1.0-alpha)

Intent routing is an AI-native approach to HTTP request routing. Instead of manually mapping URL patterns to handlers, the compiler analyzes your handler functions by naming convention and builds an optimized routing table at compile time.

## Auto-Discovery Rules

The compiler discovers handler functions by their naming prefix:

| Prefix | HTTP Method | Example |
|--------|-------------|---------|
| `create_` | POST | `create_user` → `POST /api/users` |
| `get_` | GET | `get_user` → `GET /api/users/:id` |
| `list_` | GET | `list_users` → `GET /api/users` |
| `delete_` | DELETE | `delete_user` → `DELETE /api/users/:id` |

## The `/api/routes` Endpoint

Every intent-routed server automatically exposes a `GET /api/routes` endpoint that returns the routing table as JSON:

```json
{
  "routes": [
    { "method": "POST", "path": "/api/users", "handler": "create_user", "source": "intent" },
    { "method": "GET", "path": "/api/users/:id", "handler": "get_user", "source": "intent" },
    { "method": "GET", "path": "/api/users", "handler": "list_users", "source": "intent" }
  ]
}
```

## Working Example: `intent.aid`

The `intent.aid` example demonstrates 7 auto-discovered routes from handler functions. All routes are auto-discovered, explicit routes always override intent routes, and unmatched paths return 404.

## Test Results

All intent routing tests pass:
- ✅ Auto-discovery of handler functions by naming convention
- ✅ Correct HTTP method mapping (create→POST, get→GET, list→GET, delete→DELETE)
- ✅ `/api/routes` endpoint returns routing table as JSON
- ✅ Explicit routes override intent routes
- ✅ 404 fallback for unmatched paths
- ✅ 7 routes auto-discovered in intent.aid example

## Syntax

```aid
server.intent(<base_path>) => fn(req) -> Response { ... }
```

## How Handler Discovery Works

1. **Discovery** — The Cortex scans all functions in scope matching the handler signature pattern
2. **Analysis** — It examines function names, parameter types, entity types, and any `reason` blocks to understand each handler's purpose
3. **Routing table** — At compile time, it generates a deterministic routing table mapping request characteristics (method, path, body shape, headers) to handlers
4. **Explicit priority** — Routes declared with `server.get()`, `server.post()`, etc. always take priority over intent routes

## Example

```aid
module main

use std.http
use models.{ User, Ticket, TicketFilter }

fn main() {
    server := http.new(port: 8080)

    // Explicit routes — these always win
    server.get("/health") => fn(req) -> Response {
        Response.json({ status: "ok" })
    }

    // Intent routing for /api/*
    server.intent("/api") => fn(req) -> Response {
        // If Cortex can't match, this body executes as fallback
        Response.json({ error: "No handler found for " + req.path }, status: 404)
    }

    server.start()
}

// Handlers (auto-discovered by Cortex)

fn create_user(user: User) -> result<User, ApiError> {
    // Cortex maps: POST /api/users → create_user
}

fn get_user(id: int) -> option<User> {
    // Cortex maps: GET /api/users/:id → get_user
}

fn list_tickets(filter: TicketFilter) -> array<Ticket> {
    // Cortex maps: GET /api/tickets?... → list_tickets
}

fn update_ticket(id: int, changes: TicketPatch) -> result<Ticket, ApiError> {
    // Cortex maps: PATCH /api/tickets/:id → update_ticket
}
```

## Generated Routing Table

Visible in auto-generated documentation:

| Method | Path | Handler | Source |
|--------|------|---------|--------|
| GET | /health | (inline) | explicit |
| POST | /api/users | create_user | intent/cortex |
| GET | /api/users/:id | get_user | intent/cortex |
| GET | /api/tickets | list_tickets | intent/cortex |
| PATCH | /api/tickets/:id | update_ticket | intent/cortex |

## Explicit vs Intent Routes

| Scenario | Recommendation |
|----------|----------------|
| CRUD APIs with predictable patterns | ✅ Intent routing saves boilerplate |
| Performance-critical paths (< 1ms) | ❌ Use explicit routes |
| Complex middleware chains | ❌ Use explicit routes with middleware |
| Rapid prototyping | ✅ Intent routing accelerates development |
| Public APIs with strict contracts | ⚠️ Use with `contract` for validation |

## Conflict Resolution

If the Cortex cannot determine a unique handler for a request pattern, the build fails:

```
BUILD ERROR: intent routing conflict at '/api'
  Both 'get_user' and 'find_user' match pattern GET /api/users/:id
  Suggestion: Rename one function, or use explicit routing for this path.
```
