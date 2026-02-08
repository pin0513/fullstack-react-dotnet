---
name: React Development
description: Implement React web applications with TypeScript, state management, CSS/RWD, and frontend testing
---

# React Development

## Description

Implement React web applications using TypeScript with responsive design, state management, API integration, and test-driven component development. This skill covers component architecture, hooks, CSS/RWD methodology, accessibility, and frontend testing with Vitest and React Testing Library.

## Users

This skill belongs exclusively to `agents/frontend/frontend-engineer.md`

## Core Knowledge

### Project Structure

```
src/
├── components/
│   ├── common/              # Reusable UI components (Button, Input, Modal)
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.test.tsx
│   │   │   └── Button.module.css
│   │   └── ...
│   └── features/            # Feature-specific components
│       ├── UserProfile/
│       └── Dashboard/
├── hooks/                   # Custom hooks
│   ├── useAuth.ts
│   ├── useAuth.test.ts
│   └── useApi.ts
├── services/                # API client layer
│   ├── api.ts               # Base API configuration (axios/fetch)
│   └── userService.ts       # User-related API calls
├── store/                   # State management
│   └── ...
├── types/                   # TypeScript type definitions
│   ├── api.types.ts
│   └── domain.types.ts
├── utils/                   # Utility functions
├── styles/                  # Global styles
│   ├── variables.css
│   ├── reset.css
│   └── breakpoints.css
└── App.tsx
```

### Component Patterns

#### Functional Component with TypeScript

```tsx
interface UserCardProps {
  user: User;
  onEdit: (id: number) => void;
  isLoading?: boolean;
}

export const UserCard: React.FC<UserCardProps> = ({ user, onEdit, isLoading = false }) => {
  if (isLoading) return <Skeleton />;

  return (
    <article className={styles.card} aria-label={`Profile for ${user.name}`}>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
      <button onClick={() => onEdit(user.id)}>Edit Profile</button>
    </article>
  );
};
```

#### Custom Hook

```tsx
export function useApi<T>(fetcher: () => Promise<T>) {
  const [data, setData] = useState<T | null>(null);
  const [error, setError] = useState<Error | null>(null);
  const [isLoading, setIsLoading] = useState(false);

  const execute = useCallback(async () => {
    setIsLoading(true);
    setError(null);
    try {
      const result = await fetcher();
      setData(result);
    } catch (err) {
      setError(err instanceof Error ? err : new Error(String(err)));
    } finally {
      setIsLoading(false);
    }
  }, [fetcher]);

  return { data, error, isLoading, execute };
}
```

### CSS / Responsive Web Design

#### Breakpoints (Mobile-First)

Use these standard breakpoints: `sm: 640px`, `md: 768px`, `lg: 1024px`, `xl: 1280px`. Base styles target mobile; use `min-width` media queries to scale up.

#### RWD Patterns

1. **Fluid Grid**: Use `%`, `fr`, `vw` units instead of fixed `px`
2. **Flexible Images**: `img { max-width: 100%; height: auto; }`
3. **CSS Grid for Layouts**: Use `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))` for responsive grids
4. **Flexbox for Components**: Use `flex-wrap: wrap` for adaptive component layouts
5. **Container Queries**: Use `@container` for component-level responsiveness when supported

#### CSS-in-JS (Styled Components / CSS Modules)

Prefer CSS Modules for component-scoped styles. Use CSS custom properties for theme values.

### State Management Decision

| Data Type | Solution |
|-----------|----------|
| Server state (API data) | React Query / TanStack Query |
| Global UI state (theme, sidebar) | Zustand or React Context |
| Form state | React Hook Form |
| URL state (filters, pagination) | URL search params |
| Component-local state | useState / useReducer |

### API Integration

Create a centralized API client in `services/api.ts` using axios or fetch:
- Set `baseURL` from environment variable (`import.meta.env.VITE_API_URL`)
- Add request interceptor to attach `Authorization: Bearer {token}` header
- Add response interceptor to handle 401 (token refresh) and global error formatting
- Create per-resource service files (e.g., `userService.ts`) that use the base client

### Frontend Testing

```tsx
// UserCard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { UserCard } from './UserCard';

describe('UserCard', () => {
  const mockUser = { id: 1, name: 'John Doe', email: 'john@example.com' };

  it('renders user information', () => {
    render(<UserCard user={mockUser} onEdit={vi.fn()} />);
    expect(screen.getByText('John Doe')).toBeInTheDocument();
    expect(screen.getByText('john@example.com')).toBeInTheDocument();
  });

  it('calls onEdit with user id when edit button clicked', () => {
    const onEdit = vi.fn();
    render(<UserCard user={mockUser} onEdit={onEdit} />);
    fireEvent.click(screen.getByText('Edit Profile'));
    expect(onEdit).toHaveBeenCalledWith(1);
  });

  it('shows skeleton when loading', () => {
    render(<UserCard user={mockUser} onEdit={vi.fn()} isLoading />);
    expect(screen.queryByText('John Doe')).not.toBeInTheDocument();
  });
});
```

## Quality Checkpoints

- [ ] All components have TypeScript props interface defined
- [ ] No `any` type usage
- [ ] Responsive layout tested at 320px, 768px, 1024px, 1280px viewports
- [ ] All interactive elements are keyboard accessible
- [ ] Images have alt text; ARIA labels on non-semantic interactive elements
- [ ] API calls go through the service layer, not directly from components
- [ ] Tests written before component implementation (TDD)

## Example

### Input

"Build a user list page with search, pagination, and responsive card layout"

### Output

Components: UserListPage, UserSearchBar, UserCard, Pagination. Custom hooks: useUsers (React Query), useDebounce. Responsive grid: 1 column on mobile, 2 on tablet, 3 on desktop. Tests for each component and hook.
