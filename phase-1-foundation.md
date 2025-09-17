# Phase 1: Foundation Setup

Create the complete foundation for two React TypeScript applications: **Eventra** (event discovery platform) and **Task Manager**.

## CRITICAL REQUIREMENTS
- Create EVERY file in the structure below
- No placeholder code or "TODO" comments
- Proper TypeScript interfaces and imports
- Working project structure that can run with `npm run dev`

## Eventra Project Structure

### Root Files
```
eventra/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── index.html
├── .env.local
├── .gitignore
├── README.md
├── metadata.json
├── App.tsx
├── index.tsx
├── types.ts
├── config.ts
└── constants.ts
```

### Components Directory (ALL 19 files)
```
components/
├── AIAssistantModal.tsx
├── AuthModal.tsx
├── CreateEventModal.tsx
├── DiscoveryBar.tsx
├── EmailVerificationNotice.tsx
├── ErrorBoundary.tsx
├── EventCard.tsx
├── EventDetailModal.tsx
├── EventGrid.tsx
├── EventMap.tsx
├── FeaturedCarousel.tsx
├── Header.tsx
├── icons.tsx
├── LanguageSwitcher.tsx
├── Pagination.tsx
├── ProfileHeader.tsx
├── SearchBar.tsx
├── TopEventsCarousel.tsx
├── UserMenu.tsx
└── UserProfileModal.tsx
```

### Services Directory (ALL 3 files)
```
services/
├── api.ts
├── geminiService.ts
└── loggingService.ts
```

### Data Directory
```
data/
└── mockData.ts
```

## Task Manager Project Structure

### Root Files
```
task-manager/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── index.html
├── .env.local
├── .gitignore
├── App.tsx
├── index.tsx
├── constants.ts
└── types.ts
```

### Components Directory (ALL 5 files)
```
components/
├── FilterControls.tsx
├── icons.tsx
├── TaskInput.tsx
├── TaskItem.tsx
└── TaskList.tsx
```

### Hooks Directory
```
hooks/
└── useLocalStorage.ts
```

## Exact Package.json Dependencies

### Eventra package.json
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

### Task Manager package.json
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

## Required TypeScript Types (types.ts for Eventra)

Create complete interfaces for:
- `Language = 'en' | 'ar' | 'ku'`
- `LocalizedString` interface
- `User`, `Event`, `City`, `Category` interfaces
- `Review`, `AuthMode` interfaces
- `AISuggestionResponse`, `AIAutofillData` interfaces

## Vite Configuration (vite.config.ts for both projects)

### Eventra vite.config.ts
```typescript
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

## Component Requirements

Each component must:
1. Be a proper React functional component with TypeScript
2. Have correct imports and exports
3. Use proper props interfaces
4. Include basic JSX structure (even if simple)
5. Have no syntax errors

## App.tsx Requirements

### Eventra App.tsx must include:
- All necessary state management with useState
- All component imports
- Basic routing/modal logic
- Props passing to all child components
- Language and theme management

### Task Manager App.tsx must include:
- Task state management
- All component imports
- Local storage integration setup
- Filter and sort state

## Environment Files (.env.local)
```
GEMINI_API_KEY=your_api_key_here
```

## Success Criteria
- Both projects can run `npm install` without errors
- Both projects can start with `npm run dev`
- All TypeScript types are properly defined
- All components are properly connected
- No missing imports or syntax errors

**IMPORTANT**: Create fully structured, syntactically correct files. Don't use placeholder comments like "// Add functionality here". Create basic but complete implementations that can be enhanced in later phases.