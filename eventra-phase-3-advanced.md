# Eventra Phase 3: Advanced Features & AI Integration

Implement advanced features, AI integration, and multilingual support. Phase 2 should be fully functional before starting this phase.

## CRITICAL REQUIREMENTS
- All Phase 2 functionality must be working
- AI integration must be fully functional
- Multilingual support must be complete
- Advanced UI features must be polished
- All components must handle loading and error states

## 1. Complete AI Integration

### geminiService.ts - Full Gemini API Implementation
**Complete implementation with error handling:**
```typescript
import { GoogleGenAI, Type } from "@google/genai";
import type { City, Category, AISuggestionResponse, LocalizedString } from '../types';
import { loggingService } from './loggingService';

const ai = new GoogleGenAI({ apiKey: process.env.API_KEY });

export const generateEventDetailsFromPrompt = async (
  prompt: string,
  cities: City[],
  categories: Category[],
  imageBase64: string | null
): Promise<AISuggestionResponse> => {
  try {
    const cityOptions = cities.map(c => `id: "${c.id}", name: "${c.name.en}"`).join('; ');
    const categoryOptions = categories.filter(c => c.id !== 'all').map(c => `id: "${c.id}", name: "${c.name.en}"`).join('; ');

    const systemInstruction = `You are an expert event planner assistant for Kurdistan region. Your task is to take a user's event idea and generate structured, creative, and appealing event details in multiple languages.

    1. **Analyze the User's Prompt:** Understand the core concept, location hints, and event type.
    2. **Generate Titles & Descriptions:** Create catchy titles and engaging descriptions in English (en), Arabic (ar), and Kurdish (ku).
    3. **Suggest City & Category:** Choose the most appropriate city and category from the provided options.
        - Available Cities: ${cityOptions}
        - Available Categories: ${categoryOptions}
    4. **Create Image Prompt:** Generate a detailed, creative prompt for AI image generation that captures the event's essence.
    ${imageBase64 ? "5. **Analyze Uploaded Image:** Use the uploaded image for inspiration and align suggestions with its content and mood." : ""}

    Make all content culturally relevant to Kurdistan region and suitable for local audiences.`;

    const contentParts: ({ text: string; } | { inlineData: { mimeType: string; data: string; }; })[] = [
      { text: `Here is my event idea: "${prompt}"` }
    ];

    if (imageBase64) {
      const [mimeTypePart, base64Data] = imageBase64.split(';base64,');
      if (!mimeTypePart || !base64Data) {
        throw new Error("Invalid image format. Expected a base64 data URL.");
      }
      const mimeType = mimeTypePart.split(':')[1];
      
      contentParts.unshift({
        inlineData: {
          mimeType: mimeType,
          data: base64Data,
        },
      });
    }

    const response = await ai.models.generateContent({
        model: "gemini-2.0-flash-exp",
        contents: { parts: contentParts },
        config: {
            systemInstruction: systemInstruction,
            responseMimeType: "application/json",
            responseSchema: {
                type: Type.OBJECT,
                properties: {
                    title: {
                        type: Type.OBJECT,
                        properties: {
                            en: { type: Type.STRING, description: "Event title in English" },
                            ar: { type: Type.STRING, description: "Event title in Arabic" },
                            ku: { type: Type.STRING, description: "Event title in Kurdish" },
                        }
                    },
                    description: {
                        type: Type.OBJECT,
                        properties: {
                            en: { type: Type.STRING, description: "Event description in English" },
                            ar: { type: Type.STRING, description: "Event description in Arabic" },
                            ku: { type: Type.STRING, description: "Event description in Kurdish" },
                        }
                    },
                    suggestedCityId: {
                        type: Type.STRING,
                        description: `City ID from: [${cities.map(c => `"${c.id}"`).join(', ')}]`
                    },
                    suggestedCategoryId: {
                        type: Type.STRING,
                        description: `Category ID from: [${categories.filter(c => c.id !== 'all').map(c => `"${c.id}"`).join(', ')}]`
                    },
                    imagePrompt: {
                        type: Type.STRING,
                        description: "Creative prompt for AI image generation"
                    }
                }
            }
        },
    });

    const jsonText = response.text.trim();
    const details = JSON.parse(jsonText);

    // Generate image using the AI-created prompt
    const imageResponse = await ai.models.generateImages({
        model: 'imagen-3.0-generate-001',
        prompt: details.imagePrompt,
        config: {
          numberOfImages: 1,
          outputMimeType: 'image/png',
          aspectRatio: '16:9',
        },
    });

    if (!imageResponse.generatedImages || imageResponse.generatedImages.length === 0) {
        throw new Error("AI failed to generate an image.");
    }
    
    const generatedImageBase64 = imageResponse.generatedImages[0].image.imageBytes;

    return {
        title: details.title,
        description: details.description,
        suggestedCategoryId: details.suggestedCategoryId,
        suggestedCityId: details.suggestedCityId,
        generatedImageBase64: generatedImageBase64,
    };

  } catch (error) {
    loggingService.logError(error as Error, {
        context: 'generateEventDetailsFromPrompt',
        prompt: prompt,
    });
    throw new Error("Failed to get AI suggestions. Please try again later.");
  }
};
```

### AIAssistantModal.tsx - Complete AI Interface
**Requirements:**
- Text input for event description
- Image upload functionality
- File drag & drop support
- Image preview display
- Generate button with loading state
- AI response display with preview
- Apply to form functionality
- Error handling for AI failures
- Progress indicators
- Modal close/cancel functionality

**Must include:**
```typescript
interface AIAssistantModalProps {
  isOpen: boolean;
  onClose: () => void;
  onApply: (data: AIAutofillData) => void;
  cities: City[];
  categories: Category[];
}

// Image upload handling
// AI generation with loading states
// Error handling and retry functionality
// Response preview with all languages
// Apply data transformation
```

## 2. Complete Multilingual System

### LanguageSwitcher.tsx - Full Implementation
**Requirements:**
- Language dropdown or buttons (EN/AR/KU)
- Flag icons or language names
- Active language highlighting
- Smooth language switching
- Proper RTL/LTR direction handling
- Language persistence in localStorage

### Multilingual Content Implementation
**All components must support:**
- Dynamic text direction (RTL for Arabic/Kurdish)
- Localized text content
- Proper font rendering for all languages
- Cultural adaptations where appropriate
- Date/time formatting based on language

### Text Content System
Create comprehensive text content for all languages:
```typescript
export const texts = {
  navigation: {
    home: { en: 'Home', ar: 'الرئيسية', ku: 'سەرەتا' },
    events: { en: 'Events', ar: 'الفعاليات', ku: 'ڕووداوەکان' },
    create: { en: 'Create Event', ar: 'إنشاء فعالية', ku: 'ڕووداو دروستکردن' },
    // ... hundreds of text entries
  },
  // ... organized by component/feature
};
```

## 3. Advanced UI Components

### FeaturedCarousel.tsx - Professional Carousel
**Requirements:**
- Smooth horizontal scrolling
- Navigation arrows with hover effects
- Dot indicators
- Auto-play with pause on hover
- Touch/swipe gesture support
- Responsive breakpoints
- Loading skeletons
- Empty state handling

### TopEventsCarousel.tsx - Secondary Carousel
**Requirements:**
- Similar to FeaturedCarousel but for top-rated events
- Different styling/layout
- Rating-based sorting
- Performance optimization

### EventMap.tsx - Interactive Map (Basic)
**Requirements:**
- Display event locations on map
- Map markers for events
- Click to view event details
- Responsive map sizing
- Basic map controls
- Loading states

### Pagination.tsx - Smart Pagination
**Requirements:**
- Page number display
- Previous/Next buttons
- Jump to page functionality
- Items per page selector
- Mobile-friendly design
- Loading states during page changes

### ProfileHeader.tsx - User Profile Display
**Requirements:**
- User avatar with fallback
- User name and basic info
- Social media links (if available)
- Edit profile button (for own profile)
- Responsive layout
- Loading skeleton

## 4. Enhanced Search & Discovery

### Advanced SearchBar.tsx Features
**Add to existing implementation:**
- Search suggestions/autocomplete
- Recent searches history
- Advanced filters toggle
- Voice search button (UI only)
- Search analytics tracking
- Keyboard shortcuts support

### Enhanced DiscoveryBar.tsx Features
**Add to existing implementation:**
- Filter result counts
- Trending categories highlighting
- Recently viewed events
- Saved search filters
- Quick filter presets

## 5. Error Handling & Loading States

### ErrorBoundary.tsx - Complete Error Boundary
**Requirements:**
```typescript
interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
  errorInfo: ErrorInfo | null;
}

class ErrorBoundary extends Component<PropsWithChildren, ErrorBoundaryState> {
  // Complete error boundary implementation
  // Error logging integration
  // User-friendly error display
  // Retry functionality
  // Error reporting
}
```

### Loading States Throughout App
**Implement in all components:**
- Skeleton screens for data loading
- Button loading states with spinners
- Image loading placeholders
- Progressive loading for lists
- Error states with retry buttons
- Empty states with helpful messages

## 6. Performance Optimizations

### Lazy Loading Implementation
- Code splitting for components
- Image lazy loading
- Infinite scroll for event lists
- Component memoization where appropriate

### Caching Strategy
- API response caching
- Image caching
- User preference caching
- Search result caching

## 7. Accessibility Enhancements

### Complete A11y Support
**Requirements:**
- ARIA labels throughout
- Keyboard navigation support
- Focus management for modals
- Screen reader compatibility
- Color contrast compliance
- Alternative text for images

### Keyboard Navigation
- Tab order management
- Keyboard shortcuts
- Focus indicators
- Skip links
- Modal focus trapping

## 8. Cultural Adaptations

### Kurdistan Region Specific Features
- Local date/time formats
- Currency display (IQD)
- Phone number formats
- Cultural color preferences
- Local imagery and icons
- Region-appropriate categories

### Arabic/Kurdish Text Support
- Proper RTL text flow
- Font selection for readability
- Text input handling
- Search functionality for non-Latin text
- Sort order considerations

## Success Criteria

After Phase 3, the application must have:
- ✅ Fully functional AI event generation
- ✅ Complete multilingual support with RTL
- ✅ Polished UI with smooth animations
- ✅ Comprehensive error handling
- ✅ Loading states throughout
- ✅ Accessibility compliance
- ✅ Cultural adaptations
- ✅ Performance optimizations
- ✅ Professional-grade user experience

## Testing Checklist

Before proceeding to Phase 4:
- [ ] AI assistant generates events correctly
- [ ] All languages work properly with RTL
- [ ] All animations are smooth
- [ ] Error states display appropriately
- [ ] Loading states show during operations
- [ ] Keyboard navigation works
- [ ] Screen readers can navigate
- [ ] Mobile experience is optimized
- [ ] Performance is acceptable
- [ ] Cultural elements are appropriate

**Next Phase Preview:** Phase 4 will focus on final polish, deployment readiness, and production optimizations.