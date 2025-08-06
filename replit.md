# Overview

This is a production-ready full-stack weather application built with React and Express, styled to resemble AccuWeather and optimized for monetization. The application provides comprehensive weather information including current conditions, hourly and daily forecasts, weather maps, alerts, and popular city comparisons. The project uses a monorepo structure with separate client and server directories, sharing common schemas through a dedicated shared folder.

**Monetization Features:**
- SEO-optimized for search engine ranking
- Advertisement spaces ready for Google AdSense
- Affiliate marketing sections for weather gear
- Social media sharing optimization
- Professional branding as "WeatherPro"

**Revenue Potential:** $50-3000/month based on traffic and user engagement

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The client is built with **React 18** using a component-based architecture with the following key decisions:

- **Build Tool**: Vite for fast development and optimized production builds
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design system
- **State Management**: TanStack Query for server state management and data fetching
- **Routing**: Wouter for lightweight client-side routing
- **Component Structure**: Modular components organized by feature (weather dashboard, forecasts, maps, alerts)
- **UI Components**: Radix UI primitives wrapped with custom styling via shadcn/ui
- **Form Handling**: React Hook Form with Zod validation for type-safe forms

The frontend follows a feature-based organization with reusable UI components, custom hooks for business logic, and TypeScript for type safety throughout.

## Backend Architecture  

The server uses **Express.js** with a clean, modular architecture:

- **Framework**: Express.js with TypeScript for type safety
- **API Design**: RESTful endpoints under `/api` namespace
- **Data Layer**: Abstracted storage interface allowing for multiple implementations (currently in-memory)
- **External Integration**: OpenWeather API for real-time weather data
- **Caching Strategy**: In-memory caching with TTL for API responses to reduce external API calls
- **Error Handling**: Centralized error middleware with structured error responses
- **Development**: Vite integration for hot module replacement in development

The server implements a repository pattern for data access, making it easy to switch between storage backends without changing business logic.

## Data Storage Solutions

**Current Implementation**: In-memory storage with planned database migration
- **Cache Management**: Time-based expiration for weather data (10-minute TTL)
- **City Database**: Pre-populated list of popular cities for quick search
- **Future Migration**: Configured for PostgreSQL with Drizzle ORM (schema defined but not yet implemented)

The storage layer uses an interface-based design, allowing seamless transition from memory storage to persistent database storage.

## Development and Build System

**Build Configuration**:
- **Development**: Vite dev server with Express backend integration
- **Production**: Vite builds static assets, esbuild bundles server code
- **TypeScript**: Shared configuration across client, server, and shared modules
- **Path Aliases**: Configured for clean imports and better developer experience

**Development Tools**:
- **Hot Reload**: Vite HMR for frontend, tsx for backend development
- **Type Checking**: TypeScript strict mode across all modules
- **Code Quality**: ESLint and Prettier configuration (implied by tooling setup)

# External Dependencies

## Weather Data Service
- **OpenWeather API**: Primary data source for current weather, forecasts, and geocoding
- **API Features**: Current weather, 5-day forecast, geocoding for city search
- **Rate Limiting**: Handled through caching layer to minimize API calls
- **Fallback**: Graceful degradation when API is unavailable

## UI and Styling Framework
- **shadcn/ui**: Complete component library built on Radix UI primitives
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Radix UI**: Unstyled, accessible components for complex UI elements
- **Lucide React**: Icon library for consistent iconography

## Database and ORM (Configured)
- **PostgreSQL**: Planned primary database (via DATABASE_URL environment variable)
- **Neon Database**: Serverless PostgreSQL provider integration configured
- **Drizzle ORM**: Type-safe ORM with migration support configured but not yet implemented
- **Connection**: Connection pooling ready via @neondatabase/serverless

## Development and Deployment
- **Replit Integration**: Specialized plugins for Replit environment development
- **Environment**: Node.js runtime with ES modules support
- **Session Management**: PostgreSQL session store configured for future authentication features

The application is architected for scalability with clear separation of concerns, making it easy to add features like user authentication, saved locations, and extended weather data sources.