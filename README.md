# C# Developer Code vs Production Code

![C# and ASP.NET Core developer code vs production code, illustrated by a terminal and a shield](docs/banner.svg)

A user lookup works on your machine. Then someone requests a deleted account, a client disconnects mid-query, or a new column appears on the database entity. **What should the API do in each case?**

This guide follows one ASP.NET Core endpoint from a quick prototype to a version with explicit behavior. The snippets illustrate design choices for an existing application.

## 🧪 Start with the happy path

```csharp
[HttpGet("{id:int}")]
public User GetUser(int id)
{
    return _db.Users.First(user => user.Id == id);
}
```

For an existing user, this returns a result in one line. Three details matter once other people depend on it.

- **Missing data** — `First` throws if no row matches. An ordinary lookup miss can become a server error.
- **Response shape** — Returning the entity ties the API to its public, serializable properties. Adding a property can expose data unintentionally.
- **Database waits** — The synchronous query occupies a request thread while the database responds.

## 🛡️ Define the API contract

![After authorization, a nonpositive ID returns 400 Bad Request, a missing user returns 404 Not Found, and a match returns 200 OK with a UserDto.](docs/user-lookup.svg)

Assume IDs are positive integers and the `Users.Read` policy grants access to all users in this directory. The controller receives a scoped EF Core context through dependency injection.

```csharp
public sealed record UserDto(int Id, string Name);

[ApiController]
[Route("api/users")]
[Authorize(Policy = "Users.Read")]
public sealed class UsersController : ControllerBase
{
    private readonly AppDbContext _db;

    public UsersController(AppDbContext db) => _db = db;

    [HttpGet("{id:int}")]
    public async Task<ActionResult<UserDto>> GetUser(
        int id, CancellationToken cancellationToken)
    {
        if (id <= 0)
            return BadRequest("User ID must be positive.");

        var user = await _db.Users
            .Where(u => u.Id == id)
            .Select(u => new UserDto(u.Id, u.Name))
            .SingleOrDefaultAsync(cancellationToken);

        if (user is null)
            return NotFound();

        return Ok(user);
    }
}
```

The projection selects only `Id` and `Name`. EF Core has no entity instance to track in this DTO. The cancellation token lets the database provider stop work if the caller disconnects.

> [!IMPORTANT]
> Register the database context, authentication scheme, and authorization policy in the host application. For a multi-tenant directory, also restrict the query to the caller’s authorized tenant using trusted identity data. A valid user ID alone proves nothing about access.

## 🔍 Test the behavior

Use integration tests with known records and a configured authentication scheme. For the first four cases, sign in with directory read access.

| Request or condition | Expected result |
| --- | --- |
| `GET /api/users/42` when Ada exists | `200 OK` with only `{"id":42,"name":"Ada"}` under default web JSON settings |
| `GET /api/users/99` when the row is absent | `404 Not Found` |
| `GET /api/users/0` | `400 Bad Request` before any database query |
| `GET /api/users/abc` | `404 Not Found` because the integer route constraint rejects the path, assuming no other route matches |
| Missing bearer credentials | `401 Unauthorized` with standard JWT bearer authentication |
| Authenticated caller without `Users.Read` access | `403 Forbidden` with standard JWT bearer authentication |

A useful regression test adds a private field such as `InternalNotes` to the stored record and checks the **exact set of JSON keys**. A test that checks only the status code would miss a data leak.

## 🧰 Apply the same thinking elsewhere

| Area | Prototype shortcut | Production practice |
| --- | --- | --- |
| Errors | Catch every exception and continue | Handle recoverable failures locally. Map unexpected failures centrally to safe responses. |
| Logging | Print an entire request | Log the operation, outcome, and trace ID. Keep credentials and sensitive fields out of logs. |
| Configuration | Embed a key in source | Load secrets from a protected provider and validate required settings at startup. |
| HTTP calls | Block on `.Result` | Await calls, set timeouts, and pass cancellation tokens. Retry only when repeating the operation is safe. |
| Lists | Load every row and filter in memory | Filter and project in SQL. Use stable ordering and bounded pages. |
| Writes | Assume a request arrives once | Enforce uniqueness or use an idempotency key when duplicate submissions matter. |

## 🚀 Before release

- [ ] Verify authorization failures, missing records, and the exact response fields.
- [ ] Simulate a database outage. Confirm callers receive a safe error and operators can trace the failure.
- [ ] Measure latency and database load with realistic traffic and data volumes.
- [ ] Test deployment and recovery, including any schema changes.

**Build configuration and runtime environment are separate choices.** A Release build can run in Development. Check the deployed configuration and failure behavior independently of the build label.
