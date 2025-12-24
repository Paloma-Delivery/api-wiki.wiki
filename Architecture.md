# 📘 Paloma Delivery – Architecture Wiki  
**DDD + Clean Architecture + CQRS + Event-Driven (In-Process)**

---

## 1. 🎯 Architecture Goals

The goal of this architecture is to build a system that is:

- Business-centric (Domain-Driven Design)
- Highly maintainable
- Testable
- Framework-agnostic at the core
- Easy to evolve (monolith → modular → microservices)
- Event-driven without unnecessary complexity

This project strictly follows:

- Clean Architecture
- Dependency Inversion Principle
- CQRS (Command Query Responsibility Segregation)
- Domain Events (in-process)

---

## 2. 🧱 High-Level Architecture Overview

```
┌─────────────────────┐
│   Presentation      │  (Web API)
│   (Controllers)     │
└─────────▲───────────┘
          │
┌─────────┴───────────┐
│   Application       │  (Use cases, CQRS)
│   (Commands/Queries)│
└─────────▲───────────┘
          │
┌─────────┴───────────┐
│   Domain             │  (Pure business logic)
│   (Entities, VO)     │
└─────────────────────┘

Infrastructure
(implements Application interfaces, never referenced directly)
```

### Dependency Rules

- ❌ Domain depends on nothing
- ✅ Application depends only on Domain
- ✅ Infrastructure depends on Application + Domain
- ❌ No layer depends on Infrastructure
- ❌ Presentation contains no business logic

---

## 3. 🧠 Domain Layer (Pure & Clean)

The **Domain layer** represents business truth.  
It contains **no frameworks**, **no persistence**, **no DTOs**, **no annotations**.

### 📂 Domain Folder Structure

```text
Domain/
 ├── Common/
 │    ├── Entity.cs
 │    ├── AggregateRoot.cs
 │    ├── AuditableEntity.cs
 │    ├── DomainEvent.cs
 │
 ├── Entities/
 │    ├── User.cs
 │    ├── Order.cs
 │
 ├── ValueObjects/
 │    ├── Email.cs
 │    ├── Money.cs
 │
 ├── Interfaces/
 │    ├── IDateTime.cs
 │
 ├── Exceptions/
 │    ├── DomainException.cs
 │    ├── UserAlreadyBlockedException.cs
 │
 ├── Enums/
 │    ├── UserStatus.cs
```

---

### ✅ Domain Best Practices (MANDATORY)

#### 1. No Data Annotations

```csharp
// ❌ Not allowed
[Required]
public string Email { get; set; }
```

Use **Fluent API** in Infrastructure.

---

#### 2. Use Value Objects

```csharp
public sealed class Email : ValueObject
{
    public string Value { get; }

    private Email(string value)
    {
        if (!value.Contains("@"))
            throw new InvalidEmailException(value);

        Value = value;
    }

    public static Email Create(string value) => new(value);
}
```

---

#### 3. Initialize Collections & Use Private Setters

```csharp
public class User : AggregateRoot
{
    private readonly List<Order> _orders = new();
    public IReadOnlyCollection<Order> Orders => _orders;

    public UserStatus Status { get; private set; }
}
```

---

#### 4. Custom Domain Exceptions

```csharp
public class UserAlreadyBlockedException : DomainException
{
    public UserAlreadyBlockedException(Guid userId)
        : base($"User {userId} is already blocked.") { }
}
```

---

#### 5. AuditableEntity

```csharp
public abstract class AuditableEntity : Entity
{
    public DateTime Created { get; set; }
    public string? CreatedBy { get; set; }
    public DateTime? LastModified { get; set; }
    public string? LastModifiedBy { get; set; }
}
```

---

#### 6. Avoid System Clock Dependency

```csharp
public interface IDateTime
{
    DateTime Now { get; }
}
```

Implemented in Infrastructure.

---

## 4. ⚙️ Application Layer (Use Cases)

The **Application layer** orchestrates business use cases using CQRS.

### 📂 Application Folder Structure

```text
Application/
 ├── Common/
 │    ├── Behaviours/
 │    │    ├── RequestLoggingBehaviour.cs
 │    │    ├── RequestPerformanceBehaviour.cs
 │    │    ├── RequestValidationBehaviour.cs
 │    │
 │    ├── Mappings/
 │    │    ├── IMapFrom.cs
 │    │
 │    ├── Exceptions/
 │    │    ├── NotFoundException.cs
 │    │    ├── ValidationException.cs
 │    │
 │    ├── Interfaces/
 │    │    ├── IApplicationDbContext.cs
 │    │    ├── ICurrentUserService.cs
 │    │    ├── IIdentityService.cs
 │
 ├── Features/
 │    ├── Users/
 │    │    ├── Commands/
 │    │    ├── Queries/
```

---

### ✅ Application Rules

- Uses CQRS
- Commands = write operations
- Queries = read operations
- No EF Core
- No Identity
- No HTTP concerns
- Uses MediatR
- Validation via FluentValidation
- Mapping via Mapperly

---

## 5. 🏗 Infrastructure Layer

Infrastructure contains technical implementations.

### 📂 Infrastructure Folder Structure

```text
Infrastructure/
 ├── Identity/
 │    ├── ApplicationUser.cs
 │    ├── IdentityService.cs
 │    ├── IdentityResultExtensions.cs
 │
 ├── Persistence/
 │    ├── Configurations/
 │    ├── Migrations/
 │    ├── ApplicationDbContext.cs
 │    ├── ApplicationDbContextSeed.cs
 │
 ├── Services/
 │    ├── DateTimeService.cs
```

---

### Infrastructure Rules

- Implements Application interfaces
- Uses Fluent API
- Automatically applies entity configurations
- No other layer depends on Infrastructure

---

## 6. 🌐 Presentation Layer (Web API)

Controllers are thin and contain **no business logic**.

### Rules

- Controllers send Commands / Queries only
- No domain logic
- No EF Core
- No Identity
- No mapping logic

---

### Base ApiController

```csharp
[ApiController]
public abstract class ApiController : ControllerBase
{
    protected ISender Mediator =>
        HttpContext.RequestServices.GetRequiredService<ISender>();
}
```

---

### Example Controller

```csharp
[HttpPost("{id}/block")]
public async Task<IActionResult> Block(Guid id)
{
    await Mediator.Send(new BlockUserCommand(id));
    return NoContent();
}
```

---

## 7. 📣 Event-Driven (In-Process)

We use **Domain Events** for decoupling.

### Why?

- No RabbitMQ complexity
- Easy to maintain
- Easy to evolve later

### Domain Event Example

```csharp
public sealed record UserBlockedDomainEvent(Guid UserId) : DomainEvent;
```

Events are raised in the Domain and handled in Application or Infrastructure.

---

## 8. 📌 Key Principles Summary

- Domain is pure
- DTOs only in Presentation
- Fluent API over Data Annotations
- CQRS everywhere
- Event-driven without messaging
- No Infrastructure dependency leaks

---

## 9. 📚 Inspiration

This architecture is inspired by:

- Jason Taylor – Clean Architecture  
  https://github.com/jasontaylordev/CleanArchitecture
