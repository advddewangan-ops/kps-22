# KPS Kids School Website

## Overview

This is a modern, responsive school website for KPS Kids, a primary/kindergarten school located in Saddu, Raipur, India. The application serves as a public-facing website to inform parents about the school's programs, facilities, faculty, and to handle admission inquiries. The design emphasizes trust, warmth, and professionalism with a child-friendly aesthetic using a clean, minimal UI approach.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **UI Components**: shadcn/ui component library (Radix UI primitives)
- **Animations**: Framer Motion for page transitions and scroll animations
- **Forms**: React Hook Form with Zod validation
- **State Management**: TanStack React Query for server state

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript (ESM modules)
- **API Pattern**: RESTful endpoints defined in `shared/routes.ts`
- **Build Tool**: Vite for development, esbuild for production bundling

### Data Layer
- **ORM**: Drizzle ORM
- **Database**: PostgreSQL
- **Schema Location**: `shared/schema.ts`
- **Migrations**: Drizzle Kit (`db:push` command)

### Project Structure
```
├── client/           # React frontend
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── pages/        # Route page components
│   │   ├── hooks/        # Custom React hooks
│   │   └── lib/          # Utilities and query client
│   └── public/           # Static assets (images)
├── server/           # Express backend
│   ├── index.ts      # Server entry point
│   ├── routes.ts     # API route handlers
│   ├── storage.ts    # Database operations
│   └── db.ts         # Database connection
├── shared/           # Shared code between client/server
│   ├── schema.ts     # Drizzle database schema
│   └── routes.ts     # API route definitions with Zod schemas
└── migrations/       # Database migrations
```

### Key Design Patterns
- **Shared Schema Validation**: Zod schemas defined in `shared/` are used both for API validation and form validation
- **Type-safe API**: Route definitions include input/output schemas for end-to-end type safety
- **Component-based Architecture**: UI built with composable shadcn/ui components
- **CSS Variables Theming**: Colors defined as HSL CSS variables for consistent theming

### Build & Development
- **Development**: `npm run dev` - Runs Vite dev server with HMR
- **Production Build**: `npm run build` - Bundles client with Vite, server with esbuild
- **Database Sync**: `npm run db:push` - Pushes schema changes to database

## External Dependencies

### Database
- **PostgreSQL**: Primary database, connection via `DATABASE_URL` environment variable
- **connect-pg-simple**: Session storage in PostgreSQL

### Frontend Libraries
- **@tanstack/react-query**: Server state management and caching
- **framer-motion**: Animation library for page transitions
- **react-hook-form**: Form state management
- **@hookform/resolvers**: Zod integration for form validation
- **wouter**: Lightweight client-side routing
- **lucide-react**: Icon library

### UI Framework
- **Radix UI**: Headless UI primitives (dialogs, dropdowns, forms, etc.)
- **class-variance-authority**: Component variant management
- **tailwind-merge**: Tailwind class merging utility

### Backend Libraries
- **express**: Web server framework
- **drizzle-orm**: TypeScript ORM for PostgreSQL
- **drizzle-zod**: Zod schema generation from Drizzle schemas
- **zod**: Schema validation library

### Development Tools
- **Vite**: Frontend build tool and dev server
- **esbuild**: Server bundling for production
- **TypeScript**: Type checking across the entire codebase
- **Drizzle Kit**: Database migration tooling