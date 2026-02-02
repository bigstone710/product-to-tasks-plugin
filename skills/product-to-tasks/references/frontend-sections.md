# Frontend Design Document Sections Template

The frontend subagent must generate these sections:

## Required Sections

1. **Frontend Architecture**
   - Directory structure (App Router / Pages layout)
   - Server vs Client Components rules (when to use each, with examples)
   - State management strategy (global vs local, which tool for each)
   - API client (typed fetch wrapper, error handling, token refresh)
   - Real-time setup (WebSocket class with reconnection/backoff)
   - Auth middleware (route protection, role-based access)

2. **Design System**
   - Design tokens (colors, typography, spacing, shadows, radius)
   - CSS framework config (theme customization using latest syntax)
   - Dark mode strategy
   - Responsive breakpoints (mobile-first or desktop-first, justify choice)
   - Base components implemented with TypeScript props:
     Button, Input, Badge, Card, Modal, Table, Skeleton, EmptyState, ErrorState

3. **Screens (one subsection per screen)**
   For each screen:
   - Layout wireframe (ASCII or descriptive)
   - Components list with TypeScript props interfaces
   - Data fetching strategy (server fetch, client fetch, cache)
   - Interactions and micro-interactions
   - Loading states (skeleton screens)
   - Error states
   - Empty states
   - Accessibility requirements (ARIA, keyboard nav, screen reader)

4. **Interaction Flows**
   - Auth flow (login, token storage, refresh, logout)
   - Key user flows with step-by-step diagrams
   - Real-time events (WebSocket event types, visual/audio behavior)
   - Routing table (path, component, auth required, roles)

5. **Performance**
   - Code splitting strategy (route-based, component-based)
   - Caching table (data type, strategy, TTL)
   - Rendering optimizations (memo, useCallback, virtualization)
   - Lazy loading and prefetching

6. **TypeScript Types**
   - tsconfig strict settings
   - Enums for all status fields
   - Domain interfaces (aligned with backend schemas)
   - API response types with pagination generics
   - WebSocket event types with discriminated unions + type guards
   - Project utility types

7. **Testing Strategy**
   - 4 levels: unit, component, integration, e2e
   - Priority table (component, test type, priority P0/P1/P2)
   - Example test for a key component
