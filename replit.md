# Overview

ImobSite is a comprehensive real estate management system (CRM) that combines property management, lead tracking, and a customizable website frontend. The system is built as a full-stack application with React frontend and Express.js backend, designed for real estate agencies to manage their properties, leads, clients, and agents while providing a public-facing website for property listings.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for build tooling
- **Routing**: Wouter for client-side routing with both admin dashboard and public website routes
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Components**: Radix UI primitives with custom styling via Tailwind CSS
- **Styling**: Tailwind CSS with custom theme configuration and shadcn/ui components
- **Authentication**: Simple localStorage-based session management with fixed credentials

## Backend Architecture
- **Framework**: Express.js with TypeScript
- **Database ORM**: Drizzle ORM configured for PostgreSQL
- **API Design**: RESTful API with `/api` prefix for all endpoints
- **File Uploads**: Multer middleware for handling property images and CSV imports
- **Development**: Vite middleware integration for hot module replacement in development

## Data Storage Solutions
- **Primary Database**: PostgreSQL via Drizzle ORM with comprehensive schema for properties, leads, clients, users, tasks, and website configuration
- **File Storage**: Firebase Storage for image uploads and assets
- **Session Storage**: Browser localStorage for authentication state
- **Database Migrations**: Drizzle Kit for schema migrations and database management

## Authentication and Authorization
- **Admin Authentication**: Fixed username/password authentication (imobsite/Admstation12345)
- **Session Management**: 8-hour session timeout with localStorage persistence
- **Route Protection**: Protected route wrapper component for admin areas
- **Firebase Auth**: Configured but primarily used for storage access

## External Dependencies

### Firebase Services
- **Firestore**: Primary data persistence layer for all application data
- **Firebase Storage**: File storage for property images and user avatars
- **Firebase Authentication**: User authentication system (configured but using fixed credentials)

### Third-Party APIs and Services
- **Google Tag Manager**: Marketing tag integration for analytics
- **Google Ads**: Conversion and remarketing tag support
- **Facebook Pixel**: Social media tracking integration
- **WhatsApp Integration**: Lead communication and contact features

### Development and Build Tools
- **Vite**: Frontend build tool and development server
- **TypeScript**: Type safety across frontend and backend
- **ESBuild**: Backend bundling for production
- **Tailwind CSS**: Utility-first CSS framework
- **PostCSS**: CSS processing with autoprefixer

### UI and Component Libraries
- **Radix UI**: Accessible component primitives
- **FontAwesome**: Icon library for UI elements
- **React Hook Form**: Form validation and management
- **Zod**: Schema validation for API requests and forms
- **React Quill**: Rich text editor for notes and descriptions

### Deployment and Infrastructure
- **Docker**: Containerization support with Dockerfile configuration
- **EasyPanel**: Deployment platform integration
- **VPN Deployment**: Custom deployment scripts for VPN environments
- **Neon Database**: PostgreSQL hosting service integration