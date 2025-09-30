# Trello Clone - Comprehensive Kanban Board

## Overview
This project is a comprehensive Trello clone, offering advanced collaboration, automation, and personalization features within a Kanban board system. It aims to provide a robust platform for project management, team collaboration, and task organization. The system includes real-time collaboration, voting, notifications, templates, and attachments, designed for an intuitive user experience and high performance.

## User Preferences
- **Linguagem**: Interface em português brasileiro
- **Estilo de Código**: Functional components com hooks
- **Nomenclatura**: camelCase para variáveis, PascalCase para componentes
- **Formatação**: Prettier + ESLint
- **Debug**: Utilizar logs do servidor via console.log, WebSocket logs para debug de conexão, LSP diagnostics para erros TypeScript e browser console para debug frontend.

## System Architecture

### UI/UX Decisions
The project utilizes Radix UI with Tailwind CSS for accessible and modern UI components (Button, Card, Badge, Avatar, Dialog, Popover, Tooltip, etc.). It supports extensive personalization, including board background customization with solid colors, gradients, Unsplash images, and geometric patterns, all with real-time preview.

### Technical Implementations
The frontend is built with **React 18** and **Vite**, using **TypeScript** for type safety, **Tailwind CSS** + **Radix UI** for styling, **@dnd-kit** for drag & drop, **React Query** for state management, and **Wouter** for routing. Real-time features are handled via the native **WebSocket API**.

The backend is powered by **Express.js** with **PostgreSQL** (Neon) as the database, managed by **Drizzle ORM**. Authentication is handled by **Passport.js** (Local Strategy), and real-time communication uses the **ws library** for WebSockets. Sessions are managed with `express-session` and `connect-pg-simple`.

### Feature Specifications
- **Attachment Manager**: Multiple file uploads, external links, image previews, downloads, and comprehensive management, integrated into `CardDetailModal`.
- **Template Manager**: Reusable card and board templates (featured, team, personal), including predefined options and custom template creation.
- **Voting System**: Positive/negative voting on cards with visual scores, voter lists, and trend indicators, integrated into `CardDetailModal`.
- **Notification Center**: Real-time notifications for mentions, assignments, deadlines, comments, and card movements, integrated into `TrelloHeader`.
- **Permissions Manager**: Four permission levels (Owner, Admin, Member, Observer) with email invitations, role changes, and member removal.
- **Real-time Collaboration**: Persistent WebSocket connection for automatic synchronization, online user indicators, presence tracking, and push notifications.
- **Card Aging**: Visual indicators for card age (New, Normal, Warning, Critical) with configurable badges and tooltips, integrated into `TrelloCard`.
- **Custom Labels**: Dynamic custom label colors using HEX codes, stored and rendered dynamically.

### System Design Choices
- **Database Schema**: Centralized `shared/schema.ts` defines all main tables: `users`, `boards`, `boardMembers`, `lists`, `cards`, `cardVotes`, `attachments`, `notifications`, `cardTemplates`, `boardTemplates`, `comments`, `activities`.
- **Project Structure**: Clear separation between `client/` (frontend), `server/` (backend), and `shared/` (shared code).
- **Authentication & Security**: Passport.js for authentication, persistent PostgreSQL sessions, bcrypt for password hashing, protected backend routes, and Zod for validation.
- **WebSocket Events**: Defined events for `join`, `leave`, `update`, `presence`, `sync`, and `notification`.
- **Card Data Structure**: `TrelloCardData` interface includes `id`, `title`, `description`, `labels`, `members`, `comments`, `attachments`, `location`, `votes`, `checklist`, `dueDate`, `position`, `createdAt`, `attachmentsList`, and `votesList`.

## External Dependencies
- **Frontend**:
    - `react`, `react-dom`
    - `@tanstack/react-query`
    - `@dnd-kit/*`
    - `@radix-ui/*`
    - `date-fns`
    - `lucide-react`
    - `tailwindcss`
- **Backend**:
    - `express`
    - `drizzle-orm`
    - `@neondatabase/serverless` (for PostgreSQL)
    - `passport`, `passport-local`
    - `ws` (WebSocket library)
    - `bcrypt`
- **Deployment & Hosting**:
    - Replit (Node.js, PostgreSQL with `DATABASE_URL`, port 5000)