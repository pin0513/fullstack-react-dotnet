---
name: .NET Architecture
description: Design .NET Clean Architecture solutions with DDD, CQRS, and SOLID principles
---

# .NET Architecture

## Description

Design .NET solution architectures following Clean Architecture principles with Domain-Driven Design patterns. This skill covers solution structure, layer boundaries, DDD tactical patterns, CQRS implementation, and dependency management.

## Users

This skill belongs exclusively to `agents/backend/architect.md`

## Core Knowledge

### Clean Architecture Layers

```
┌─────────────────────────────────────┐
│         Presentation (API)          │  Controllers, Minimal APIs, Middleware
├─────────────────────────────────────┤
│         Application                 │  Use Cases, DTOs, Interfaces, MediatR Handlers
├─────────────────────────────────────┤
│         Domain                      │  Entities, Value Objects, Domain Events, Aggregates
├─────────────────────────────────────┤
│         Infrastructure              │  EF Core, Repositories, External APIs, Email
└─────────────────────────────────────┘

Dependency rule: outer layers depend on inner layers. Domain has ZERO external dependencies.
```

### Solution Structure

```
src/
├── {Project}.Api/                  # Presentation layer
│   ├── Controllers/
│   ├── Middleware/
│   ├── Filters/
│   └── Program.cs
├── {Project}.Application/          # Application layer
│   ├── Commands/                   # CQRS write operations
│   ├── Queries/                    # CQRS read operations
│   ├── DTOs/
│   ├── Interfaces/                 # Abstractions for infrastructure
│   ├── Behaviors/                  # MediatR pipeline behaviors
│   └── Mapping/                    # AutoMapper profiles
├── {Project}.Domain/               # Domain layer
│   ├── Entities/
│   ├── ValueObjects/
│   ├── Aggregates/
│   ├── Events/
│   ├── Enums/
│   └── Exceptions/
├── {Project}.Infrastructure/       # Infrastructure layer
│   ├── Data/
│   │   ├── AppDbContext.cs
│   │   ├── Configurations/         # EF Core entity configurations
│   │   ├── Repositories/
│   │   └── Migrations/
│   ├── Services/                   # External service clients
│   └── Extensions/                 # DI registration extensions
└── {Project}.Shared/               # Cross-cutting (optional)

tests/
├── {Project}.UnitTests/
├── {Project}.IntegrationTests/
└── {Project}.E2ETests/
```

### DDD Tactical Patterns

#### Entity

Has identity. Equality based on ID.

```csharp
public abstract class Entity
{
    public int Id { get; protected set; }
    private readonly List<IDomainEvent> _domainEvents = new();
    public IReadOnlyList<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();
    protected void AddDomainEvent(IDomainEvent domainEvent) => _domainEvents.Add(domainEvent);
}
```

#### Value Object

No identity. Equality based on all properties. Immutable.

```csharp
public record Email
{
    public string Value { get; }
    public Email(string value)
    {
        if (!IsValid(value)) throw new DomainException("Invalid email format");
        Value = value;
    }
    private static bool IsValid(string email) => Regex.IsMatch(email, @"^[^@]+@[^@]+\.[^@]+$");
}
```

#### Aggregate Root

Entry point for a cluster of related entities. External code must reference the aggregate root only.

#### Domain Event

Signals that something meaningful happened in the domain.

### CQRS with MediatR

- **Commands**: Write operations. Return `Result<T>` or `Result`. One handler per command.
- **Queries**: Read operations. Return DTOs, never domain entities. One handler per query.
- **Pipeline Behaviors**: Cross-cutting concerns (validation, logging, transaction management).

### Design Review Checklist

1. Dependencies point inward (Domain has no references to other projects)
2. Domain entities have behavior, not just data (no Anemic Domain Model)
3. Repository interfaces live in Application layer, implementations in Infrastructure
4. Controllers are thin (delegate to MediatR handlers)
5. No business logic in controllers or infrastructure
6. Value Objects used for domain concepts with validation rules

## Quality Checkpoints

- [ ] Solution follows the standard project structure
- [ ] Domain project has zero NuGet dependencies (except abstractions)
- [ ] Every aggregate root has clearly defined boundaries
- [ ] CQRS commands and queries are separated into distinct folders
- [ ] All design decisions have corresponding ADRs

## Example

### Input

"Design architecture for a user management module with registration, profile management, and role-based access"

### Output

```
Bounded Context: UserManagement

Aggregate Root: User
  Entities: User
  Value Objects: Email, PasswordHash, UserRole
  Domain Events: UserRegistered, UserProfileUpdated, UserRoleChanged

Commands:
  - RegisterUserCommand -> Result<int>
  - UpdateUserProfileCommand -> Result
  - AssignUserRoleCommand -> Result

Queries:
  - GetUserByIdQuery -> UserDto
  - ListUsersQuery -> PagedResult<UserListDto>
  - GetUserRolesQuery -> List<RoleDto>

Layer placement:
  - Domain: User entity, Email/PasswordHash/UserRole value objects
  - Application: Commands, Queries, IUserRepository interface
  - Infrastructure: UserRepository (EF Core), UserConfiguration
  - API: UserController with endpoints mapped to MediatR requests
```
