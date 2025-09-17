# AI Studio Project Recreation Prompt

## Project Overview
Create two React TypeScript applications following the exact structure and functionality described below. These projects should be production-ready with proper error handling, environment configuration, and deployment considerations.

## Project 1: Eventra - Event Discovery Platform

### Core Requirements
- **Framework**: React 19.1.1 with TypeScript 5.8.2
- **Build Tool**: Vite 6.2.0
- **AI Integration**: Google Gemini API for event creation assistance and image generation
- **Styling**: CSS-in-JS with custom design system
- **State Management**: React hooks (useState, useEffect, useCallback)

### Architecture & File Structure
```
eventra/
├── components/
│   ├── AIAssistantModal.tsx       # AI-powered event creation assistant
│   ├── AuthModal.tsx              # Authentication with email/social login
│   ├── CreateEventModal.tsx       # Event creation/editing form
│   ├── DiscoveryBar.tsx           # City/category filter buttons
│   ├── EmailVerificationNotice.tsx # Email verification flow
│   ├── ErrorBoundary.tsx          # Global error handling
│   ├── EventCard.tsx              # Individual event display card
│   ├── EventDetailModal.tsx       # Full event details with reviews
│   ├── EventGrid.tsx              # Grid layout for events
│   ├── EventMap.tsx               # Map integration (optional)
│   ├── FeaturedCarousel.tsx       # Featured events carousel
│   ├── Header.tsx                 # Navigation with language switcher
│   ├── icons.tsx                  # SVG icon components
│   ├── LanguageSwitcher.tsx       # Multi-language support (EN/AR/KU)
│   ├── Pagination.tsx             # Event pagination
│   ├── ProfileHeader.tsx          # User profile display
│   ├── SearchBar.tsx              # Advanced search with filters
│   ├── TopEventsCarousel.tsx      # Top-rated events
│   ├── UserMenu.tsx               # User account dropdown
│   └── UserProfileModal.tsx       # User profile management
├── data/
│   └── mockData.ts                # Sample data for development
├── services/
│   ├── api.ts                     # API layer with mock backend
│   ├── geminiService.ts           # Google Gemini AI integration
│   └── loggingService.ts          # Event tracking and error logging
├── .env.local                     # Environment variables
├── App.tsx                        # Main application component
├── config.ts                      # Configuration management
├── index.html                     # HTML template
├── index.tsx                      # React entry point
├── metadata.json                  # App metadata
├── package.json                   # Dependencies and scripts
├── README.md                      # Documentation
├── tsconfig.json                  # TypeScript configuration
├── types.ts                       # TypeScript type definitions
└── vite.config.ts                 # Vite build configuration
```

### Key Features to Implement

#### 1. Multilingual Support (EN/AR/KU)
- RTL support for Arabic and Kurdish
- LocalizedString interface for all text content
- Dynamic language switching with proper text direction

#### 2. AI-Powered Event Creation
- Integration with Google Gemini API
- Natural language event description processing
- Automatic image generation for events
- Smart categorization and city suggestions

#### 3. Authentication System
- Email/password authentication
- Social login simulation (Google, Facebook)
- Email verification flow
- User profile management

#### 4. Event Management
- CRUD operations for events
- Review system with ratings
- Featured and top events
- Advanced filtering (city, category, date, search)

#### 5. UI/UX Requirements
- Modern, responsive design
- Smooth animations and transitions
- Loading states and error handling
- Accessibility considerations

### Technical Specifications

#### Package.json Dependencies
```json
{
  "name": "eventara",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@google/genai": "^1.19.0",
    "react": "^19.1.1",
    "react-dom": "^19.1.1"
  },
  "devDependencies": {
    "@types/node": "^22.14.0",
    "@vitejs/plugin-react": "^5.0.0",
    "typescript": "~5.8.2",
    "vite": "^6.2.0"
  }
}
```

#### Environment Configuration
```typescript
// vite.config.ts
import path from 'path';
import { defineConfig, loadEnv } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig(({ mode }) => {
    const env = loadEnv(mode, '.', '');
    return {
      plugins: [react()],
      define: {
        'process.env.API_KEY': JSON.stringify(env.GEMINI_API_KEY),
        'process.env.GEMINI_API_KEY': JSON.stringify(env.GEMINI_API_KEY)
      },
      resolve: {
        alias: {
          '@': path.resolve(__dirname, '.'),
        }
      }
    };
});
```

#### Type Definitions (types.ts)
Include comprehensive TypeScript interfaces for:
- Language support (Language = 'en' | 'ar' | 'ku')
- LocalizedString interface for multilingual content
- User, Event, City, Category, Review interfaces
- AI integration types (AISuggestionResponse, AIAutofillData)
- Authentication modes and states

#### Gemini AI Service Integration
- Event detail generation from natural language
- Multi-language content creation
- Image generation using Imagen-4.0
- Proper error handling and logging

## Project 2: Task Manager Application

### Core Requirements
- **Framework**: React 18.3.1 with TypeScript 5.4.5
- **Build Tool**: Vite 5.2.12
- **Storage**: Local Storage for persistence
- **Styling**: CSS modules or styled components
- **Features**: CRUD operations, filtering, sorting

### File Structure
```
task-manager/
├── components/
│   ├── FilterControls.tsx
│   ├── icons.tsx
│   ├── TaskInput.tsx
│   ├── TaskItem.tsx
│   └── TaskList.tsx
├── hooks/
│   └── useLocalStorage.ts
├── App.tsx
├── constants.ts
├── index.html
└── index.tsx
```

### Package.json Dependencies
```json
{
  "name": "task-manager",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "uuid": "^9.0.1"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "@types/uuid": "^9.0.8",
    "@typescript-eslint/eslint-plugin": "^7.11.0",
    "@typescript-eslint/parser": "^7.11.0",
    "@vitejs/plugin-react": "^4.3.0",
    "eslint": "^8.57.0",
    "eslint-plugin-react-hooks": "^4.6.2",
    "eslint-plugin-react-refresh": "^0.4.7",
    "typescript": "^5.4.5",
    "vite": "^5.2.12"
  }
}
```

## Local Environment Requirements

### Prerequisites
- Node.js 18+ with npm/yarn
- Google Gemini API key for AI features
- Modern web browser with ES2020+ support

### Setup Instructions
1. **Environment Variables**:
   ```bash
   # .env.local
   GEMINI_API_KEY=your_actual_api_key_here
   ```

2. **Installation**:
   ```bash
   npm install
   npm run dev
   ```

3. **Build for Production**:
   ```bash
   npm run build
   npm run preview
   ```

## Deployment Considerations

### Error Handling & Production Readiness
1. **API Key Validation**: Fail build if GEMINI_API_KEY is missing
2. **Error Boundaries**: Catch and display user-friendly error messages
3. **Loading States**: Show loading indicators for async operations
4. **Offline Support**: Graceful degradation when API is unavailable
5. **Performance**: Code splitting, lazy loading, and optimization

### Security Requirements
- Environment variables properly configured
- No API keys in client-side code
- Input validation and sanitization
- CORS configuration for production

### Build Optimization
- Tree shaking for bundle size reduction
- Asset optimization (images, fonts)
- Browser compatibility configuration
- Service worker for caching (optional)

## Design System Requirements

### Color Scheme
- Primary: Modern blue/teal gradient
- Secondary: Warm accent colors
- Neutral: Grayscale for text and backgrounds
- Success/Error/Warning states

### Typography
- System fonts with fallbacks
- Responsive font scaling
- Proper contrast ratios for accessibility

### Layout
- Mobile-first responsive design
- Consistent spacing system
- Grid-based layouts
- Modern card-based UI components

## Additional Features to Include

### Eventra Specific
- Event sharing functionality
- Calendar integration
- Location-based services
- Push notifications (PWA)
- Advanced search with filters

### Task Manager Specific
- Due date tracking
- Priority levels
- Category organization
- Export/Import functionality
- Statistics dashboard

## Quality Assurance
- TypeScript strict mode enabled
- ESLint configuration for code quality
- Comprehensive error handling
- Loading and empty states
- Accessibility (ARIA labels, keyboard navigation)
- Cross-browser compatibility

---

**Important**: Ensure all components are fully functional, properly typed, and follow React best practices. The applications should work seamlessly in development and be ready for production deployment with proper environment variable configuration and error handling.