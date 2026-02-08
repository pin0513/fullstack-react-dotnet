---
name: Node.js Development
description: Implement Node.js backend with Express or NestJS, TypeScript, and async patterns
---

# Node.js Development

## Description

Implement Node.js backend applications using TypeScript with Express or NestJS frameworks. This skill covers project structure, middleware patterns, database access with Prisma or TypeORM, error handling, and async programming patterns specific to the Node.js ecosystem.

## Users

This skill belongs exclusively to `agents/backend/backend-engineer.md`

## Core Knowledge

### Project Structure (NestJS)

```
src/
├── modules/
│   ├── users/
│   │   ├── users.module.ts
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── users.repository.ts
│   │   ├── dto/
│   │   │   ├── create-user.dto.ts
│   │   │   └── user-response.dto.ts
│   │   └── entities/
│   │       └── user.entity.ts
│   └── auth/
│       ├── auth.module.ts
│       ├── auth.controller.ts
│       ├── auth.service.ts
│       └── guards/
│           └── jwt-auth.guard.ts
├── common/
│   ├── filters/
│   │   └── http-exception.filter.ts
│   ├── interceptors/
│   │   └── logging.interceptor.ts
│   └── pipes/
│       └── validation.pipe.ts
├── config/
│   └── configuration.ts
├── app.module.ts
└── main.ts

tests/
├── unit/
└── e2e/
```

### Express Middleware Pattern

```typescript
import { Request, Response, NextFunction } from 'express';

const errorHandler = (err: Error, req: Request, res: Response, next: NextFunction): void => {
  const status = err instanceof AppError ? err.statusCode : 500;
  const message = err instanceof AppError ? err.message : 'Internal Server Error';

  res.status(status).json({
    type: err.name,
    title: message,
    status,
    detail: process.env.NODE_ENV === 'development' ? err.stack : undefined,
  });
};
```

### Database Access with Prisma

```typescript
// prisma/schema.prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  createdAt DateTime @default(now())
  posts     Post[]
}

// Repository pattern over Prisma
export class UserRepository {
  constructor(private readonly prisma: PrismaClient) {}

  async findById(id: number): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: { id },
      include: { posts: true },
    });
  }

  async findPaged(page: number, pageSize: number): Promise<PagedResult<User>> {
    const [items, total] = await Promise.all([
      this.prisma.user.findMany({
        skip: (page - 1) * pageSize,
        take: pageSize,
        orderBy: { id: 'asc' },
      }),
      this.prisma.user.count(),
    ]);
    return { items, total, page, pageSize };
  }
}
```

### Async Error Handling

```typescript
// Wrap async route handlers to catch unhandled rejections
const asyncHandler = (fn: Function) => (req: Request, res: Response, next: NextFunction) =>
  Promise.resolve(fn(req, res, next)).catch(next);

router.get('/users/:id', asyncHandler(async (req: Request, res: Response) => {
  const user = await userService.findById(parseInt(req.params.id));
  if (!user) throw new NotFoundError('User not found');
  res.json(user);
}));
```

### Validation with class-validator (NestJS)

```typescript
import { IsEmail, IsNotEmpty, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsNotEmpty()
  @MinLength(2)
  name: string;

  @IsEmail()
  email: string;

  @MinLength(8)
  password: string;
}
```

## Quality Checkpoints

- [ ] All async operations have error handling (try-catch or error middleware)
- [ ] Environment variables accessed via configuration module, not `process.env` directly
- [ ] Database queries use parameterized inputs (Prisma/TypeORM handle this)
- [ ] No `any` type usage (use proper TypeScript types)
- [ ] All endpoints have input validation (class-validator or Zod)
- [ ] Tests written before implementation (TDD)

## Example

### Input

"Implement user CRUD endpoints with NestJS and Prisma"

### Output

Complete module with: UsersController (5 endpoints), UsersService (business logic), UserRepository (Prisma), CreateUserDto/UpdateUserDto (validation), and corresponding unit tests with mocked Prisma client.
