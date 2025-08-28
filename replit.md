# GigWorks - Inclusive Gig Economy Platform

## Overview

GigWorks is a full-stack web application designed as an inclusive gig economy platform for the Indian market. The platform connects workers (including housewives) with employers, providing guaranteed minimum earnings and flexible work opportunities. The application features multi-language support for major Indian languages, user authentication, job management, messaging, and earnings tracking.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Routing**: Wouter for client-side routing with role-based navigation
- **State Management**: TanStack Query (React Query) for server state management
- **UI Framework**: Shadcn/ui components built on Radix UI primitives with Tailwind CSS
- **Form Handling**: React Hook Form with Zod validation
- **Mobile-First Design**: Responsive design optimized for mobile devices with bottom navigation

### Backend Architecture
- **Runtime**: Node.js with Express.js server
- **Language**: TypeScript with ES modules
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Authentication**: Replit Auth with OpenID Connect integration
- **Session Management**: Express sessions stored in PostgreSQL using connect-pg-simple
- **API Design**: RESTful API with comprehensive error handling middleware

### Data Storage Solutions
- **Primary Database**: PostgreSQL using Neon Database as the provider
- **ORM**: Drizzle ORM with automatic migrations
- **Schema Management**: Comprehensive database schema with user profiles, jobs, applications, messages, transactions, and reviews
- **Session Storage**: Database-backed session storage for authentication persistence

### Authentication and Authorization
- **Provider**: Replit Auth with OAuth 2.0/OpenID Connect
- **Session Management**: Server-side sessions with secure cookies
- **Role-Based Access**: Multi-role system (worker, housewife, employer, admin)
- **Protected Routes**: Client-side route protection based on authentication status

### Key Design Patterns
- **Shared Schema**: Common TypeScript types and Zod schemas shared between client and server
- **Error Handling**: Centralized error handling with user-friendly error messages
- **Mobile Optimization**: Touch-friendly interfaces with mobile-specific navigation patterns
- **Internationalization**: Comprehensive multi-language support with browser language detection
- **Type Safety**: End-to-end TypeScript implementation with strict type checking

### Development Architecture
- **Monorepo Structure**: Single repository with client, server, and shared code
- **Hot Reload**: Vite dev server with HMR for rapid development
- **Build Process**: Separate build processes for client (Vite) and server (esbuild)
- **Path Aliases**: Configured path aliases for clean imports across the application

## External Dependencies

### Core Infrastructure
- **Database**: Neon Database (PostgreSQL provider) via `@neondatabase/serverless`
- **Authentication**: Replit Auth platform integration
- **Build Tools**: Vite for frontend bundling and esbuild for server compilation

### UI and Styling
- **Component Library**: Radix UI primitives for accessible components
- **Styling**: Tailwind CSS with custom design tokens and CSS variables
- **Icons**: Lucide React for consistent iconography
- **Fonts**: Google Fonts (Inter, DM Sans, Architects Daughter, Fira Code, Geist Mono)

### Development Tools
- **Runtime**: tsx for TypeScript execution in development
- **Database Migration**: Drizzle Kit for schema migrations
- **Type Safety**: Zod for runtime type validation
- **Date Handling**: date-fns for date manipulation and formatting
- **Session Storage**: connect-pg-simple for PostgreSQL session management

### Utility Libraries
- **Class Management**: clsx and tailwind-merge for conditional CSS classes
- **Form Validation**: Hookform resolvers with Zod integration
- **Command Palette**: cmdk for search interfaces
- **Memoization**: memoizee for caching expensive operations