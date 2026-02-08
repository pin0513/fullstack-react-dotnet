---
name: .NET Development
description: Implement .NET Core backend with EF Core, SQL, multi-threading, TDD, and BDD
---

# .NET Development

## Description

Implement .NET Core backend applications following Clean Architecture designs. This skill covers C# implementation patterns, Entity Framework Core data access, SQL query optimization, multi-threading, and test-driven development practices specific to the .NET ecosystem.

## Users

This skill belongs exclusively to `agents/backend/backend-engineer.md`

## Core Knowledge

### Implementation Patterns

#### Repository Implementation

```csharp
public class UserRepository : IUserRepository
{
    private readonly AppDbContext _context;

    public UserRepository(AppDbContext context)
    {
        _context = context;
    }

    public async Task<User?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        return await _context.Users
            .Include(u => u.Roles)
            .FirstOrDefaultAsync(u => u.Id == id, ct);
    }

    public async Task<PagedResult<User>> GetPagedAsync(int page, int pageSize, CancellationToken ct = default)
    {
        var totalCount = await _context.Users.CountAsync(ct);
        var items = await _context.Users
            .OrderBy(u => u.Id)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync(ct);

        return new PagedResult<User>(items, totalCount, page, pageSize);
    }
}
```

#### MediatR Command Handler

```csharp
public class CreateUserCommandHandler : IRequestHandler<CreateUserCommand, Result<int>>
{
    private readonly IUserRepository _repository;
    private readonly IPasswordHasher _hasher;
    private readonly ILogger<CreateUserCommandHandler> _logger;

    public CreateUserCommandHandler(
        IUserRepository repository,
        IPasswordHasher hasher,
        ILogger<CreateUserCommandHandler> logger)
    {
        _repository = repository;
        _hasher = hasher;
        _logger = logger;
    }

    public async Task<Result<int>> Handle(CreateUserCommand request, CancellationToken ct)
    {
        var existing = await _repository.GetByEmailAsync(request.Email, ct);
        if (existing is not null)
            return Result<int>.Failure("Email already registered");

        var user = new User(request.Name, new Email(request.Email), _hasher.Hash(request.Password));
        await _repository.AddAsync(user, ct);

        _logger.LogInformation("User created with ID {UserId}", user.Id);
        return Result<int>.Success(user.Id);
    }
}
```

### EF Core Best Practices

1. **Use `AsNoTracking()` for read-only queries** to reduce memory overhead
2. **Use `Include()`/`ThenInclude()`** to avoid N+1 queries
3. **Use `IQueryable` projection** with `Select()` to load only needed columns
4. **Configure entities with `IEntityTypeConfiguration<T>`** instead of inline in DbContext
5. **Use `CancellationToken`** in all async database operations
6. **Use migrations** for schema changes. Never modify the database directly.

### SQL Optimization

- Index frequently queried columns (foreign keys, filter columns, sort columns)
- Use `EXPLAIN ANALYZE` to verify query plans
- Avoid `SELECT *` in raw SQL; specify columns explicitly
- Use pagination (`OFFSET`/`FETCH`) for large result sets
- Use read replicas for workloads exceeding 1000 reads/second on a single database

### Multi-Threading

```csharp
// Use SemaphoreSlim for async concurrency control
private static readonly SemaphoreSlim _semaphore = new(10);

public async Task ProcessBatchAsync(IEnumerable<Item> items, CancellationToken ct)
{
    var tasks = items.Select(async item =>
    {
        await _semaphore.WaitAsync(ct);
        try
        {
            await ProcessItemAsync(item, ct);
        }
        finally
        {
            _semaphore.Release();
        }
    });

    await Task.WhenAll(tasks);
}
```

Rules for multi-threading:
- Use `async`/`await` for I/O-bound operations. Never use `.Result` or `.Wait()`.
- Use `Channel<T>` for producer-consumer patterns
- Use `ConcurrentDictionary` instead of `Dictionary` with manual locks for shared state across threads
- Always pass `CancellationToken` through the call chain
- Use `ConfigureAwait(false)` in library code

### Validation with FluentValidation

```csharp
public class CreateUserCommandValidator : AbstractValidator<CreateUserCommand>
{
    public CreateUserCommandValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(100);
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
        RuleFor(x => x.Password).NotEmpty().MinimumLength(8)
            .Matches("[A-Z]").WithMessage("Password must contain uppercase letter")
            .Matches("[0-9]").WithMessage("Password must contain digit");
    }
}
```

## Quality Checkpoints

- [ ] All async methods use CancellationToken
- [ ] No `.Result` or `.Wait()` calls on async methods
- [ ] EF Core queries use AsNoTracking for read-only operations
- [ ] All public methods have unit tests written before implementation (TDD)
- [ ] No hardcoded connection strings or secrets
- [ ] Logging uses structured format with ILogger (no Console.WriteLine)

## Example

### Input

Architecture design: "Implement UserRepository with GetByIdAsync, GetPagedAsync, AddAsync"

### Output

A complete repository implementation with:
- EF Core DbContext injection
- Include for related entities
- Pagination support with PagedResult
- CancellationToken on all methods
- Corresponding unit tests using Moq and in-memory database
