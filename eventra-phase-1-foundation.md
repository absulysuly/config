# Eventra Phase 1: Complete Foundation Setup

Create a **complete foundation** for the Eventra event discovery platform - a React TypeScript application with AI-powered features, multilingual support, and modern design.

## CRITICAL REQUIREMENTS
- Create EVERY file listed below with proper structure
- No "TODO" or placeholder comments
- All files must be syntactically correct and runnable
- Project must start with `npm run dev` after `npm install`

## Complete Project Structure

```
eventra/
├── package.json                    # Exact dependencies
├── vite.config.ts                  # With Gemini API configuration
├── tsconfig.json                   # TypeScript configuration
├── index.html                      # HTML template
├── .env.local                      # Environment variables
├── .gitignore                      # Git ignore file
├── README.md                       # Documentation
├── metadata.json                   # App metadata
├── App.tsx                         # Main application with state management
├── index.tsx                       # React entry point
├── types.ts                        # Complete TypeScript definitions
├── config.ts                       # Configuration management
├── components/
│   ├── AIAssistantModal.tsx        # AI-powered event creation
│   ├── AuthModal.tsx               # Authentication modal
│   ├── CreateEventModal.tsx        # Event creation/editing
│   ├── DiscoveryBar.tsx            # Filter buttons bar
│   ├── EmailVerificationNotice.tsx # Email verification flow
│   ├── ErrorBoundary.tsx           # Global error handling
│   ├── EventCard.tsx               # Individual event card
│   ├── EventDetailModal.tsx        # Full event details
│   ├── EventGrid.tsx               # Event grid layout
│   ├── EventMap.tsx                # Map integration
│   ├── FeaturedCarousel.tsx        # Featured events carousel
│   ├── Header.tsx                  # Navigation header
│   ├── icons.tsx                   # SVG icon components
│   ├── LanguageSwitcher.tsx        # Language selection
│   ├── Pagination.tsx              # Event pagination
│   ├── ProfileHeader.tsx           # User profile header
│   ├── SearchBar.tsx               # Advanced search
│   ├── TopEventsCarousel.tsx       # Top-rated events
│   ├── UserMenu.tsx                # User account menu
│   └── UserProfileModal.tsx        # User profile management
├── services/
│   ├── api.ts                      # API layer with mock backend
│   ├── geminiService.ts            # Google Gemini AI integration
│   └── loggingService.ts           # Event tracking and logging
└── data/
    └── mockData.ts                 # Sample data for development
```

## Exact Package.json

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

## Vite Configuration (vite.config.ts)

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

## Complete TypeScript Types (types.ts)

Create comprehensive interfaces including:

```typescript
export type Language = 'en' | 'ar' | 'ku';
export type AuthMode = 'login' | 'signup' | 'forgot-password';

export interface LocalizedString {
  en: string;
  ar: string;
  ku: string;
}

export interface City {
  id: string;
  name: LocalizedString;
  image: string;
}

export interface Category {
  id: string;
  name: LocalizedString;
  image: string;
}

export interface User {
  id: string;
  name: string;
  avatarUrl: string;
  phone: string;
  email: string;
  password?: string;
  isVerified: boolean;
}

export interface Review {
  id: string;
  user: User;
  rating: number;
  comment: string;
  timestamp: string;
}

export interface Event {
  id: string;
  title: LocalizedString;
  description: LocalizedString;
  organizerId: string;
  organizerName: string;
  categoryId: string;
  cityId: string;
  date: string;
  venue: string;
  coordinates?: { lat: number; lon: number };
  organizerPhone: string;
  whatsappNumber?: string;
  imageUrl: string;
  ticketInfo?: string;
  reviews: Review[];
  isFeatured?: boolean;
  isTop?: boolean;
}

export interface AISuggestionResponse {
  title: LocalizedString;
  description: LocalizedString;
  suggestedCategoryId: string;
  suggestedCityId: string;
  generatedImageBase64: string;
}

export interface AIAutofillData {
  title: LocalizedString;
  description: LocalizedString;
  categoryId: string;
  cityId: string;
  imageBase64: string;
}
```

## App.tsx State Management Structure

Create complete App.tsx with all required state:

```typescript
const App: React.FC = () => {
  // Data state
  const [events, setEvents] = useState<Event[]>([]);
  const [cities, setCities] = useState<City[]>([]);
  const [categories, setCategories] = useState<Category[]>([]);
  const [isLoading, setIsLoading] = useState(true);

  // UI State
  const [lang, setLang] = useState<Language>('en');
  const [selectedEvent, setSelectedEvent] = useState<Event | null>(null);
  const [eventToEdit, setEventToEdit] = useState<Event | null>(null);
  const [isCreateModalOpen, setCreateModalOpen] = useState(false);
  const [isAuthModalOpen, setAuthModalOpen] = useState(false);
  const [authMode, setAuthMode] = useState<AuthMode>('login');
  const [isAIAssistantOpen, setAIAssistantOpen] = useState(false);
  const [aiAutofill, setAiAutofill] = useState<AIAutofillData | null>(null);
  const [profileUser, setProfileUser] = useState<User | null>(null);
  
  // Auth State
  const [currentUser, setCurrentUser] = useState<User | null>(null);
  const [unverifiedEmail, setUnverifiedEmail] = useState<string | null>(null);

  // Filtering State
  const [filters, setFilters] = useState({
    query: '',
    month: '',
    category: null as string | null,
    city: null as string | null,
  });

  // Include all handler functions and component rendering
  // Make sure all components are imported and used properly
};
```

## Component Requirements

Each component must:

1. **Be a proper React functional component** with TypeScript
2. **Have complete props interfaces** defined
3. **Include basic JSX structure** (not just empty divs)
4. **Have proper imports/exports**
5. **Be syntactically correct** with no errors
6. **Include event handlers** (even if basic)

### Example Component Structure:
```typescript
interface ComponentNameProps {
  // Define all required props
}

export const ComponentName: React.FC<ComponentNameProps> = ({ 
  // destructured props 
}) => {
  // Basic state if needed
  // Event handlers
  
  return (
    <div>
      {/* Complete JSX structure with real content */}
    </div>
  );
};
```

## Service Files Structure

### api.ts - Basic API functions:
```typescript
export const api = {
  getCities: async (): Promise<City[]> => { /* implementation */ },
  getCategories: async (): Promise<Category[]> => { /* implementation */ },
  getEvents: async (): Promise<Event[]> => { /* implementation */ },
  getUserById: async (id: string): Promise<User | undefined> => { /* implementation */ },
  addEvent: async (eventData: any, organizerId: string): Promise<Event> => { /* implementation */ },
  updateEvent: async (eventId: string, eventData: any): Promise<Event> => { /* implementation */ },
  addReview: async (eventId: string, reviewData: any, userId: string): Promise<Event> => { /* implementation */ },
  login: async (email: string, password?: string): Promise<User | { error: string; email: string }> => { /* implementation */ },
  signup: async (userData: any): Promise<User> => { /* implementation */ },
  verifyUser: async (email: string): Promise<User> => { /* implementation */ }
};
```

### geminiService.ts - AI integration setup:
```typescript
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.API_KEY });

export const generateEventDetailsFromPrompt = async (
  prompt: string,
  cities: City[],
  categories: Category[],
  imageBase64: string | null
): Promise<AISuggestionResponse> => {
  // Basic structure for AI integration
};
```

### loggingService.ts - Logging functions:
```typescript
export const loggingService = {
  trackEvent: (eventName: string, data?: any) => { /* implementation */ },
  logError: (error: Error, context?: any) => { /* implementation */ }
};
```

## Essential Files Content

### .env.local:
```
GEMINI_API_KEY=your_api_key_here
```

### metadata.json:
```json
{
  "name": "Eventara",
  "description": "An interactive event discovery platform for finding, creating, and sharing local events. Features AI-powered event creation, multilingual support, and a modern, visually appealing interface.",
  "requestFramePermissions": []
}
```

### config.ts:
```typescript
const API_KEY = process.env.API_KEY;

if (!API_KEY) {
  console.error("FATAL: Gemini API key is not configured in environment variables.");
}

export const config = {
  geminiApiKey: API_KEY as string,
};
```

## Success Criteria

After Phase 1 completion:
- ✅ Project runs `npm install` without errors
- ✅ Project starts with `npm run dev`
- ✅ All 19 components are created and importable
- ✅ All 3 services are created with basic structure
- ✅ TypeScript compiles without errors
- ✅ All state management is properly set up
- ✅ Environment variables are configured
- ✅ Basic routing/modal logic works

## Next Phase Preview

Phase 2 will focus on making every component fully interactive with:
- Complete authentication flow
- Full event CRUD operations
- Working filters and search
- Real data flow between components
- Form validation and submission

**CRITICAL**: Focus only on structure and basic functionality. Don't implement complex features yet - that's for Phase 2. But make sure everything is properly connected and runnable.