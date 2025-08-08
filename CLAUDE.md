# Confs.tech - Tech Conference Discovery Platform

## Overview
Confs.tech is an open-source, crowd-sourced platform for discovering upcoming tech conferences worldwide. Built with React and TypeScript, it provides a searchable, filterable interface for finding conferences by topic, location, and date.

## Architecture

### Frontend Stack
- **React 18** with TypeScript for type safety
- **React Router** for client-side routing
- **Algolia Search** for real-time conference search and filtering
- **SCSS Modules** for component-scoped styling
- **Webpack 5** for bundling and development server

### Core Features
- **Conference Discovery**: Browse upcoming tech conferences with advanced filtering
- **Call for Papers (CFP)**: Track open CFPs with deadline sorting
- **Conference Submission**: Community-driven form for adding new conferences
- **Search & Filter**: Real-time search with filters for topics, countries, online/in-person
- **Dark Mode**: Theme switching with user preference persistence

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── App/            # Main application router
│   ├── Search/         # Algolia search integration
│   ├── Page/           # Layout wrapper component
│   └── [others]/       # Card, Header, Footer, etc.
├── scenes/             # Feature-specific page components
│   ├── ConferenceList/ # Main conference browsing interface
│   └── ConferenceForm/ # Conference submission form
├── contexts/           # React contexts (DarkMode)
├── hooks/              # Custom React hooks
└── types/              # TypeScript type definitions
```

### Key Components

**ConferenceList** (`src/scenes/ConferenceList/`)
- Main interface for browsing conferences
- Integrates Algolia InstantSearch with refinement lists
- Supports topic, country, continent, and accessibility filters
- Handles URL state synchronization for shareable links

**ConferenceForm** (`src/scenes/ConferenceForm/`)
- Community submission form for new conferences
- Form validation with reCAPTCHA spam protection
- Supports conference details, CFP information, and social links

**App Router** (`src/components/App/`)
- React Router configuration
- Handles legacy URL redirects
- Routes: home, topic filtering, CFP pages, past conferences

## Data Model

**Conference Interface** (`types/conference.ts`)
```typescript
interface Conference {
  objectID: string
  name: string
  online: boolean
  topics: string[]
  url: string
  city: string
  country: string
  startDate: string
  endDate: string
  cfpEndDate: string
  cfpUrl: string
  // Social and accessibility fields
}
```

## External Integrations

- **Algolia**: Powers search, filtering, and conference data indexing
- **GitHub**: Conference data stored in separate repository
- **reCAPTCHA**: Spam protection for form submissions
- **OpenCollective**: Community funding integration

## Development Commands

```bash
npm start          # Development server
npm run build      # Production build
npm run test       # Run tests
npm run lint       # ESLint code checking
npm run format     # Auto-fix linting issues
```

## Key Features Implementation

### Search & Filtering
- Algolia InstantSearch with real-time updates
- URL state management for bookmarkable filters
- Date-based filtering (upcoming, past, CFP deadlines)
- Geographic and topic-based refinements

### Responsive Design
- Mobile-first SCSS architecture
- Component-scoped styling with CSS Modules
- Dark mode theme switching

### Community Features
- Conference submission workflow
- Sponsored conference highlighting
- GitHub integration for open-source collaboration

This codebase represents a production-ready React application with modern development practices, comprehensive TypeScript coverage, and scalable architecture patterns.