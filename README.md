# SahiCar 2.0 — Used Car Marketplace

A used car listing platform for the Indian pre-owned car market. Browse, search, filter, and inspect verified car listings - powered by a real database.

## Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **Next.js 15 (App Router)** | Core framework, routing, and rendering strategies |
| **TypeScript** | Static typing and strict compiler validation |
| **Tailwind CSS** | Utility-first styling system |
| **Shadcn/UI** | Accessible, composable component primitives |
| **Zustand** | Client-side UI state (filters, sort, search) |
| **TanStack Query** | Server state management, caching, and async data fetching |
| **Supabase** | PostgreSQL database and JS client |
| **Lucide Icons** | Icon library |

## What's different from v1

- Data comes from a real Supabase database - not a hardcoded file
- Filters and search run as database queries, not in-memory JavaScript
- TanStack Query manages all async state, caching, and loading states
- Zustand is scoped only to UI state - not server data