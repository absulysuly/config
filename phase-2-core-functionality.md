# Phase 2: Core Functionality Implementation

Now implement the **complete core functionality** for both applications. The project structure from Phase 1 should already be created.

## CRITICAL: Make Everything Interactive

No basic components allowed. Every component must be fully functional with real interactions, state management, and data flow.

## Eventra - Core Features Implementation

### 1. Authentication System (Fully Functional)

#### AuthModal.tsx Requirements:
- Complete login/signup forms with validation
- Email and password inputs with proper validation
- Social login buttons (simulated)
- Form submission with loading states
- Error handling and display
- Mode switching (login/signup/forgot-password)
- Integration with App.tsx state

#### EmailVerificationNotice.tsx:
- Display unverified email message
- Simulation button for email verification
- Back to login functionality
- Proper styling and user experience

### 2. Event Management (Complete CRUD)

#### api.ts Service - Implement ALL functions:
```typescript
export const api = {
  getCities: async () => Promise<City[]>
  getCategories: async () => Promise<Category[]>  
  getEvents: async () => Promise<Event[]>
  getUserById: async (id: string) => Promise<User | undefined>
  addEvent: async (eventData, organizerId) => Promise<Event>
  updateEvent: async (eventId, eventData) => Promise<Event>
  addReview: async (eventId, reviewData, userId) => Promise<Event>
  login: async (email, password) => Promise<User | {error}>
  signup: async (userData) => Promise<User>
  verifyUser: async (email) => Promise<User>
}
```

#### CreateEventModal.tsx:
- Complete event creation/editing form
- All form fields (title, description, date, venue, etc.)
- Image upload handling
- Form validation and submission
- Integration with AI autofill data
- Multilingual text inputs
- Category and city selection
- Save and cancel functionality

#### EventCard.tsx:
- Display event information attractively
- Event image, title, date, location
- Category and city display
- Click handling to open event details
- Responsive design

#### EventGrid.tsx:
- Grid layout for event cards
- Loading states
- Empty state handling
- Responsive grid system

#### EventDetailModal.tsx:
- Complete event details display
- Review system with add/display functionality
- Event editing button (for organizers)
- User profile viewing
- Contact information display
- Image gallery
- Responsive modal design

### 3. Data Layer (Complete)

#### mockData.ts:
Create realistic sample data including:
- 20+ events with complete information
- 10+ users with profiles
- 8+ cities with localized names
- 6+ categories with localized names
- Multiple reviews per event
- Featured and top events

#### loggingService.ts:
- Event tracking functions
- Error logging
- User activity tracking
- Console logging for development

### 4. User Interface Components

#### Header.tsx:
- Navigation with logo
- Language switcher integration
- User menu (when logged in)
- Create event button
- AI assistant button
- Authentication buttons (when logged out)
- Responsive navigation

#### SearchBar.tsx:
- Search input with filtering
- Month filter dropdown
- Category filter dropdown
- City filter dropdown
- Filter application and clearing
- Search functionality

#### DiscoveryBar.tsx:
- City filter buttons
- Category filter buttons
- Active filter highlighting
- Filter toggle functionality

## Task Manager - Complete Implementation

### 1. Task Management (Full CRUD)

#### useLocalStorage.ts Hook:
- Get/set values from localStorage
- JSON serialization/deserialization
- Type-safe implementation
- Initial value handling

#### TaskInput.tsx:
- Task creation form
- Input validation
- Form submission
- Clear input after submission
- Enter key handling

#### TaskItem.tsx:
- Individual task display
- Edit/delete buttons
- Task completion toggle
- Inline editing functionality
- Due date display (if applicable)
- Priority indicators

#### TaskList.tsx:
- Display all tasks
- Empty state handling
- Task filtering integration
- Sorting functionality

#### FilterControls.tsx:
- Filter by completion status
- Sort by date/priority/name
- Clear filters option
- Filter state management

### 2. App.tsx Integration

#### Task Manager App.tsx:
- Complete task state management
- Add/edit/delete/toggle task functions
- Filter and sort state
- Local storage persistence
- Component integration

#### Eventra App.tsx:
- All state management (events, users, UI states)
- Authentication flow
- Modal management
- Filter state
- Event CRUD operations
- Review functionality

## State Management Requirements

### Eventra State (in App.tsx):
```typescript
// Data state
const [events, setEvents] = useState<Event[]>([]);
const [cities, setCities] = useState<City[]>([]);
const [categories, setCategories] = useState<Category[]>([]);
const [currentUser, setCurrentUser] = useState<User | null>(null);

// UI State
const [selectedEvent, setSelectedEvent] = useState<Event | null>(null);
const [isCreateModalOpen, setCreateModalOpen] = useState(false);
const [isAuthModalOpen, setAuthModalOpen] = useState(false);
const [lang, setLang] = useState<Language>('en');

// Filtering State
const [filters, setFilters] = useState({
  query: '',
  month: '',
  category: null,
  city: null,
});
```

## User Interactions Required

### Eventra:
- ✅ User can register and login
- ✅ User can create/edit events
- ✅ User can view event details
- ✅ User can add reviews
- ✅ User can filter/search events
- ✅ User can change language
- ✅ User can view profiles

### Task Manager:
- ✅ User can add tasks
- ✅ User can edit tasks
- ✅ User can delete tasks
- ✅ User can mark tasks complete
- ✅ User can filter tasks
- ✅ User can sort tasks
- ✅ Data persists in localStorage

## Validation Requirements

### Form Validation:
- Required field validation
- Email format validation
- Password strength requirements
- Input length limits
- Error message display

### Data Validation:
- Type checking with TypeScript
- Null/undefined handling
- Array bounds checking
- Object property validation

## Loading States

Every async operation must have:
- Loading indicators
- Disabled buttons during loading
- Skeleton screens where appropriate
- Error states with retry options

## Success Criteria

After Phase 2, both applications should be:
- ✅ Fully interactive and functional
- ✅ Have working authentication (Eventra)
- ✅ Have complete CRUD operations
- ✅ Persistent data (localStorage for tasks, memory for events)
- ✅ Proper error handling
- ✅ Loading states throughout
- ✅ Form validation working
- ✅ Responsive design basics

**CRITICAL**: Test all functionality. Every button should do something, every form should submit, every modal should open/close properly.