# DigiSahayak & FigmaDashboard - Repository Overview

## Overview

This repository hosts two applications:

1.  **DigiSahayak**: A mobile-first Progressive Web Application (PWA) built with Next.js 15, providing Indian citizens easy access to government scheme information. It features a clean, minimal, and premium UI, optimized for mobile devices, and is fully database-driven. The application focuses on user-friendly discovery of schemes categorized by beneficiary types (e.g., Farmers, Students, Women).

2.  **FigmaDashboard**: A full-stack web application with an Express.js backend and a React frontend (Vite). It incorporates a component-based UI library leveraging Radix UI primitives and Tailwind CSS.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### DigiSahayak Architecture

**Frontend Framework**
-   Next.js 16.0.3 with App Router, utilizing React Server Components.
-   Mobile-first responsive design implemented with Tailwind CSS v4.
-   Framer Motion is used for animations.

**Authentication System**
-   Session-based authentication with HTTPOnly cookies.
-   Email-based OTP verification.
-   Protected routes with automatic redirects.

**Data Layer**
-   SQLite database managed with `better-sqlite3`.
-   Drizzle ORM for type-safe database operations.
-   Database schema includes `users`, `categories`, `schemes`, `userDocuments`, `userApplications`, `passwordReset`, `tickets`, `notifications`, and `favoriteSchemes`.
-   Comprehensive scheme data includes title, ministry, description, benefits, eligibility, required documents, application process, and more.
-   Enhanced users table with demographic fields: age, gender, occupation, annualIncome, state, district, category, maritalStatus, familyMembers, aadhaarNumber, panNumber
-   userApplications table with applicationNumber (unique), status tracking (submitted/under_review/approved/rejected/on_hold), formData (JSON), attachedDocuments (JSON), reviewNotes, reviewedBy, reviewedAt
-   userDocuments table with verification workflow: verifiedBy, verificationNotes, verifiedAt, status (uploaded/pending_verification/verified/rejected)
-   notifications table with entityType/entityId for tracking related entities
-   favoriteSchemes table for many-to-many user-scheme favorites
-   Tickets table supports ticketNumber, subject, priority, status, response, and assignedTo fields for full support ticket management.

**UI/UX Decisions**
-   **Color Scheme**: Dominant blue (`#4568F0`), with rounded-2xl cards and gradient backgrounds.
-   **Layout**: Modern scheme detail page with a two-column layout on desktop (main content + sticky sidebar) and a single-column layout on mobile. Color-coded sections improve visual hierarchy.
-   **Responsive Design**: Utilizes `max-w` classes for container widths and scales padding, section spacing, and typography across mobile, tablet, and desktop breakpoints. Intelligent grid layouts are used for lists and documents on desktop.
-   **PWA Features**: `manifest.json` for installability, mobile viewport configuration, and standalone display mode.
-   **Key Components**: DocumentUploadSection, UserProfileCard, SchemeStatsBar, SchemeBadges, TableOfContents, and various cards for schemes and categories.

**Technical Implementations**
-   **OTP Email System**: Configured with SMTP using Gmail for real OTP delivery.
-   **Document Upload System**: Backend APIs for uploading and retrieving user documents, stored in `/public/uploads/` with clean filenames, and database tracking. Frontend includes a comprehensive `DocumentUploadSection` with progress tracking and status indicators.
-   **Scheme Application Submission System**: Full application workflow with form at `/schemes/[slug]/apply`, auto-generated application numbers (APP{timestamp}{random}), document attachment from user uploads, API endpoints for submission and tracking.
-   **Application Management Dashboard**: Admin/Employee interface at `/admin/applications` for reviewing applications, updating status, adding review notes, filtering by status, and search functionality.
-   **Application Tracking System**: User-facing pages at `/profile/applications` (list view) and `/profile/applications/[id]` (detail view) showing application status, timeline, attached documents, and review notes.
-   **Real-Time Notifications System**: Notification center at `/profile/notifications`, NotificationBell component with unread badge (auto-refreshes every 30s), API for creating/reading/marking notifications, type-based icons and colors (application_status, document_verification, ticket_response, new_scheme, deadline).
-   **Advanced Search & Filters**: Search API at `/api/schemes/search` with keyword/ministry/category filters, sort options (recent, title A-Z/Z-A), favorites system at `/api/favorites` for saving preferred schemes.
-   **Theme Toggle**: Light/Dark mode using `next-themes` with localStorage persistence.
-   **Language Selector**: Multi-language support (Hindi/English/Hinglish) using `LanguageContext` with localStorage persistence for UI labels.
-   **Support Ticket System**: Full-featured ticketing system with priority levels (low/medium/high/urgent), status tracking (open/in_progress/resolved/closed), employee assignment, and response management.
-   **Employee Dashboard**: Dedicated module at `/employee/dashboard` for ticket management with stats overview, filtering, and CRUD operations. Accessible by users with 'employee' or 'admin' role.
-   **Document Verification System**: Admin/Employee interface at `/admin/documents` for reviewing uploaded documents. Supports Approve/Reject actions with verification notes modal, document preview (image inline, PDF via new tab), status badges (pending=yellow, verified=green, rejected=red), and automatic `document_verification` notifications to users on status change. APIs: `GET /api/admin/documents` (list all docs with user info), `PATCH /api/admin/documents/[id]` (update status/verifiedBy/verifiedAt/verificationNotes).

**Role-Based Access Control**
-   Three-tier system: `user` (default), `employee`, `admin`
-   Employee: hardik.me.chadda@gmail.com (password: password123)
-   Admin: umamalam4@gmail.com (password: password123)
-   Role-based authentication embedded in JWT tokens and session cookies
-   Protected routes with automatic role-based redirects

### FigmaDashboard Architecture

**Backend Framework**
-   Express.js with TypeScript, including custom middleware and `connect-pg-simple` for session management.

**Frontend Framework**
-   React 19 with TypeScript, built using Vite.
-   Wouter for routing and TanStack Query for state management.

**UI Component Library & Design System**
-   Shadcn UI (built on Radix UI primitives) and Tailwind CSS v4.
-   CVA for variant management and custom hooks.
-   Features CSS custom properties, dark mode support, and consistent styling elements like border radius and shadows.

## External Dependencies

### DigiSahayak Dependencies

**Database & ORM**
-   `better-sqlite3`
-   `drizzle-orm`
-   `drizzle-kit`

**UI & Animation**
-   `framer-motion`
-   `lucide-react`
-   `tailwindcss`
-   `@tailwindcss/postcss`
-   `@radix-ui/react-tabs`

**Authentication & Security**
-   `bcryptjs`
-   `jsonwebtoken`
-   `nodemailer`

**Framework**
-   `next`
-   `react`
-   `react-dom`
-   `babel-plugin-react-compiler`

**Development Tools**
-   `typescript`
-   `tsx`
-   `eslint`

### FigmaDashboard Dependencies

**Backend**
-   `express`
-   `@neondatabase/serverless` (PostgreSQL via Neon serverless)
-   `connect-pg-simple`
-   `drizzle-orm`
-   `drizzle-zod`

**Frontend Core**
-   `react` & `react-dom`
-   `wouter`
-   `@tanstack/react-query`
-   `vite`
-   `@vitejs/plugin-react`

**UI Components (Radix UI Primitives)**
-   `@radix-ui/react-accordion`, `alert-dialog`, `avatar`, `checkbox`, `dialog`, `dropdown-menu`, `popover`, `select`, `slider`, `tabs`, `toast`, `tooltip`

**Styling & Utilities**
-   `tailwindcss`, `class-variance-authority`, `clsx`, `tailwind-merge`, `cmdk`, `embla-carousel-react`, `date-fns`

**Form Handling**
-   `react-hook-form`, `@hookform/resolvers`, `zod`

**Development Tools**
-   `typescript`, `@replit/vite-plugin-*`, `esbuild`