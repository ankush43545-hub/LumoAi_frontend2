# 🎨 LUMO Frontend

Complete React + TypeScript frontend for the LumoAI chatbot.

---

## 📁 Frontend Structure

```
Frontend/
├── HTML Entry
│   ├── client/index.html
│   └── client/lumo-complete.html (standalone)
│
├── React Application
│   └── client/src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── index.css
│       ├── pages/
│       │   ├── chat.tsx
│       │   └── not-found.tsx
│       ├── components/
│       │   ├── theme-provider.tsx
│       │   └── ui/ (48+ shadcn components)
│       ├── lib/
│       │   ├── chat-api.ts
│       │   ├── queryClient.ts
│       │   └── utils.ts
│       └── hooks/
│           ├── use-toast.ts
│           └── use-mobile.tsx
│
└── Configuration
    ├── vite.config.ts
    ├── tsconfig.json
    ├── tailwind.config.ts
    ├── postcss.config.js
    └── package.json
```

---

## 🟥 React Frontend

### Entry Files

#### **client/index.html** (16 lines)
HTML entry point for React app.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Open+Sans:..." rel="stylesheet">
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

#### **client/src/main.tsx** (5 lines)
React entry point.

```typescript
import { createRoot } from "react-dom/client";
import App from "./App";
import "./index.css";

createRoot(document.getElementById("root")!).render(<App />);
```

---

### Core Application

#### **client/src/App.tsx** (32 lines)
Root component with routing and providers.

**Structure:**
```
App
├── QueryClientProvider (React Query)
├── ThemeProvider (Dark/Light)
│   └── TooltipProvider (Radix UI)
│       ├── Toaster (Toast notifications)
│       └── Router
│           ├── / → Chat page
│           └── * → 404 page
```

**Features:**
- Query client configuration
- Theme management (dark/light)
- Toast notifications
- Routing with Wouter

---

### Pages

#### **client/src/pages/chat.tsx** (256 lines)
Main chat interface component.

**Features:**
- ✅ Send/receive messages
- ✅ Message history
- ✅ Copy message button
- ✅ Auto-scrolling to latest message
- ✅ Textarea auto-resize
- ✅ Theme toggle (sun/moon icon)
- ✅ Empty state
- ✅ Typing indicator
- ✅ Error handling

**State Management:**
```typescript
const [message, setMessage] = useState("")
const [conversationId, setConversationId] = useState<string | null>(null)
const [aiMode, setAiMode] = useState<string>("default")
```

**Hooks:**
- `useQuery` - Fetch messages
- `useMutation` - Send message
- `useTheme` - Theme toggle
- `useToast` - Notifications

**UI Flow:**
1. User types message → textarea auto-resizes
2. Press Enter or click Send button
3. Create conversation (if first message)
4. Show typing indicator
5. Send message to API
6. Receive and display AI response
7. Auto-scroll to bottom

#### **client/src/pages/not-found.tsx** (22 lines)
404 error page.

```typescript
export default function NotFound() {
  return (
    <div className="min-h-screen flex items-center justify-center">
      <Card>
        <AlertCircle className="h-8 w-8" />
        <h1 className="text-2xl font-bold">404 Page Not Found</h1>
        <p>Did you forget to add the page to the router?</p>
      </Card>
    </div>
  );
}
```

---

### Components

#### **client/src/components/theme-provider.tsx** (57 lines)
React Context for theme management.

**Context:**
```typescript
type Theme = "dark" | "light"

type ThemeProviderState = {
  theme: Theme
  setTheme: (theme: Theme) => void
}
```

**Features:**
- Theme persistence in localStorage
- Toggles "dark" class on document.html
- `useTheme()` hook for components

**Usage:**
```typescript
const { theme, setTheme } = useTheme()
setTheme(theme === "dark" ? "light" : "dark")
```

#### **client/src/components/ui/** (48+ Components)
Shadcn UI components built on Radix UI.

**Used in Lumo:**
- `button.tsx` - Primary, secondary, ghost variants
- `textarea.tsx` - Auto-resizable text input
- `card.tsx` - Card containers
- `form.tsx` - Form wrapper (react-hook-form)
- `input.tsx` - Text input
- `label.tsx` - Form labels
- `toaster.tsx` - Toast container
- `toast.tsx` - Toast notification
- `tooltip.tsx` - Tooltip component
- `typing-indicator.tsx` - **Custom** typing animation

**Other Components:**
- accordion, alert, alert-dialog, avatar, badge
- breadcrumb, calendar, carousel, chart, checkbox
- collapsible, command, context-menu, dialog, dropdown-menu
- hover-card, input-otp, menubar, navigation-menu, pagination
- popover, progress, radio-group, scroll-area, select
- separator, sheet, skeleton, slider, switch, tabs
- toggle, toggle-group, and more...

---

### Utilities & Hooks

#### **client/src/lib/chat-api.ts** (57 lines)
API client for Lumo chat endpoints.

**Functions:**
```typescript
// Send message and get AI response
sendChatMessage(
  conversationId: string,
  content: string,
  mode: string
): Promise<ChatResponse>

// Get all messages in conversation
getMessages(conversationId: string): Promise<Message[]>

// Create new conversation
createConversation(mode: string, title?: string): Promise<Conversation>

// Get all conversations
getConversations(): Promise<Conversation[]>

// Delete conversation
clearConversation(conversationId: string): Promise<void>

// Get label for AI mode
getModeLabel(mode: string): string
```

**Response Type:**
```typescript
interface ChatResponse {
  userMessage: Message
  aiMessage: Message
}
```

#### **client/src/lib/queryClient.ts** (58 lines)
React Query configuration.

**Features:**
```typescript
// API request wrapper
async function apiRequest(
  method: string,
  url: string,
  data?: unknown
): Promise<Response>

// Query function factory
getQueryFn({ on401: "throw" | "returnNull" }): QueryFunction

// Configured QueryClient
queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      refetchInterval: false,
      refetchOnWindowFocus: false,
      staleTime: Infinity,
      retry: false,
    },
    mutations: {
      retry: false,
    },
  },
})
```

#### **client/src/lib/utils.ts** (7 lines)
Utility functions.

```typescript
// Tailwind + clsx class merging
export function cn(...inputs: ClassValue[]): string
```

#### **client/src/hooks/use-toast.ts** (≈100 lines)
Toast notification hook.

**Usage:**
```typescript
const { toast } = useToast()

toast({
  title: "Success",
  description: "Message sent!",
  variant: "default", // or "destructive"
})
```

#### **client/src/hooks/use-mobile.tsx** (≈30 lines)
Mobile device detection hook.

**Usage:**
```typescript
const isMobile = useMobile()
```

---

### Styling

#### **client/src/index.css** (150 lines)
Global styles with Tailwind CSS.

**Features:**
- Tailwind directives (@tailwind)
- Custom CSS variables
- Light & dark theme colors
- Custom animations
- Typography styles

**Color Scheme:**
```css
:root {
  --background: hsl(0 0% 100%);
  --foreground: hsl(210 25% 7.8431%);
  --primary: hsl(203.8863 88.2845% 53.1373%);
  --muted: hsl(240 1.9608% 90%);
  --card: hsl(180 6.6667% 97.0588%);
  /* ... more colors ... */
}

.dark {
  --background: hsl(0 0% 0%);
  --foreground: hsl(200 6.6667% 91.1765%);
  --primary: hsl(203.7736 87.6033% 52.5490%);
  --muted: hsl(0 0% 9.4118%);
  --card: hsl(228 9.8039% 10%);
  /* ... dark mode colors ... */
}
```

**Custom Animations:**
```css
@keyframes slideDown {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slideRight {
  from { opacity: 0; transform: translateX(-10px); }
  to { opacity: 1; transform: translateX(0); }
}

.animate-slide-down { animation: slideDown 0.3s ease-out; }
.animate-slide-right { animation: slideRight 0.3s ease-out; }
```

---

## ⚙️ Configuration Files

### **vite.config.ts**
Vite build configuration.

```typescript
export default defineConfig({
  plugins: [
    react(),
    runtimeErrorOverlay(),
    // Replit-specific plugins in development
  ],
  resolve: {
    alias: {
      "@": path.resolve(..., "client", "src"),
      "@shared": path.resolve(..., "shared"),
      "@assets": path.resolve(..., "attached_assets"),
    },
  },
  root: path.resolve(..., "client"),
  build: {
    outDir: path.resolve(..., "dist/public"),
    emptyOutDir: true,
  },
})
```

### **tsconfig.json**
TypeScript configuration.

```json
{
  "compilerOptions": {
    "jsx": "preserve",
    "strict": true,
    "paths": {
      "@/*": ["./client/src/*"],
      "@shared/*": ["./shared/*"]
    }
  }
}
```

### **tailwind.config.ts**
Tailwind CSS customization.

```typescript
export default {
  darkMode: ["class"],
  theme: {
    extend: {
      borderRadius: { DEFAULT: "1.3rem" },
      colors: { /* CSS variables */ }
    }
  }
}
```

### **postcss.config.js**
PostCSS plugins.

```javascript
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

### **package.json**
Dependencies and scripts.

```json
{
  "scripts": {
    "dev": "NODE_ENV=development tsx server/index.ts",
    "build": "vite build && esbuild server/index.ts ...",
    "check": "tsc"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "@tanstack/react-query": "^5.60.5",
    "wouter": "^3.3.5",
    "tailwindcss": "^3.4.17",
    "@radix-ui/react-*": "^1.x.x",
    /* ... more ... */
  }
}
```

---

## 🚀 Running the Frontend

### Development
```bash
npm install
npm run dev
```

Runs on: http://localhost:5000

**Features:**
- Hot module reload (HMR)
- TypeScript checking
- Vite dev server
- Backend served on same port

### Production Build
```bash
npm run build
npm start
```

**Build Output:**
- Frontend: `dist/public/`
- Backend: `dist/index.js`

### Type Checking
```bash
npm run check
```

---

## 🎯 Component Usage

### Send Message
```typescript
const { mutate } = useMutation({
  mutationFn: (content: string) => sendChatMessage(conversationId, content, "default"),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ["/api/messages", conversationId] })
  }
})

mutate("Hello Lumo!")
```

### Display Toast
```typescript
const { toast } = useToast()

toast({
  title: "Success",
  description: "Message copied!"
})
```

### Toggle Theme
```typescript
const { theme, setTheme } = useTheme()

<Button onClick={() => setTheme(theme === "dark" ? "light" : "dark")}>
  Toggle Theme
</Button>
```

### Query Messages
```typescript
const { data: messages } = useQuery({
  queryKey: ["/api/messages", conversationId],
  queryFn: () => getMessages(conversationId),
  enabled: !!conversationId
})
```

---

## 📊 Data Flow

```
User Input (Textarea)
    ↓
handleSendMessage()
    ↓
Create Conversation (if first message)
    ↓
sendMessageMutation.mutate()
    ↓
sendChatMessage() → POST /api/chat/{id}
    ↓
API Response
    ↓
Invalidate Query Cache
    ↓
useQuery re-fetches messages
    ↓
renderMessages()
    ↓
Display in UI
```

---

## 🎨 UI Components Layout

```
┌─────────────────────────────────┐
│      Header                     │
│  LumoAI     [Theme Toggle]      │
├─────────────────────────────────┤
│                                 │
│                                 │
│   Messages Area                 │
│   (scrollable)                  │
│                                 │
│                                 │
├─────────────────────────────────┤
│  [Textarea]              [Send] │
│  Type message...         Button │
└─────────────────────────────────┘
```

---

## 🔑 Environment Variables

Frontend uses:
- `import.meta.env.VITE_API_URL` - Backend API URL (optional)

Default: Uses same origin `/api`

---

## 📦 Key Dependencies

| Package | Purpose |
|---------|---------|
| `react` | UI framework |
| `react-dom` | DOM rendering |
| `@tanstack/react-query` | Data fetching |
| `wouter` | Client-side routing |
| `react-hook-form` | Form management |
| `zod` | Schema validation |
| `tailwindcss` | Styling |
| `@radix-ui/*` | Accessible components |
| `lucide-react` | Icons |
| `next-themes` | Theme management |

---

## 🎨 Styling Philosophy

### Tailwind CSS
- Utility-first CSS
- Responsive design
- Dark mode support
- Custom CSS variables

### Component Variants
Using `class-variance-authority`:
```typescript
const buttonVariants = cva("...", {
  variants: {
    variant: {
      default: "bg-primary text-primary-foreground",
      secondary: "bg-secondary",
      ghost: "hover:bg-accent"
    },
    size: {
      default: "h-10 px-4",
      sm: "h-9 px-3",
      icon: "h-10 w-10"
    }
  }
})
```

---

## 🧪 Testing

### Manual Testing
1. **Send Message**
   - Type message → Press Enter
   - Verify message appears
   - Wait for AI response

2. **Theme Toggle**
   - Click sun/moon icon
   - Verify colors change
   - Check localStorage

3. **Copy Message**
   - Click "Copy" button on AI message
   - Paste to verify content

4. **Empty State**
   - Fresh conversation
   - Verify "Start a Conversation" message

5. **Error Handling**
   - Disconnect API
   - Send message
   - Verify error toast appears

---

## 🔄 Standalone HTML Version

### **client/lumo-complete.html**
Single HTML file with everything included:
- ✅ All CSS (embedded)
- ✅ All JavaScript (embedded)
- ✅ No build required
- ✅ No dependencies
- ✅ Can run offline

**Usage:**
1. Open in browser: `file:///path/to/lumo-complete.html`
2. Or serve via HTTP server: `python -m http.server 8000`

**Features:**
- ✅ Full chat functionality
- ✅ Dark/Light theme
- ✅ Message copying
- ✅ Connects to backend API

**Perfect for:**
- Quick testing
- Deployment
- No-build environments
- Embedded scenarios

---

## 📈 Performance Optimizations

1. **Code Splitting** - Vite automatic
2. **Lazy Loading** - Routes with Wouter
3. **Query Caching** - React Query staleTime: Infinity
4. **Debouncing** - Textarea resize
5. **Memoization** - React.memo components

---

## 🔐 Security Notes

1. **API Calls** - Use credentials: "include"
2. **XSS Protection** - Sanitize user input
3. **CORS** - Configured in backend
4. **Tokens** - Stored securely in backend
5. **Validation** - Zod schemas on frontend

---

## 🐛 Debugging

### Browser Console
```javascript
// Check query client cache
window.__queryClient

// View theme
document.documentElement.className

// Test API
fetch('/api/conversations').then(r => r.json()).then(console.log)
```

### React DevTools
- Inspect component tree
- Check props/state
- View query cache
- Profile performance

---

## 🚢 Deployment

### Vite Build
```bash
npm run build
```

Creates:
- `dist/public/` - Static frontend (index.html, JS, CSS)
- `dist/index.js` - Backend server

### Serve Production
```bash
npm start
```

Server runs on PORT 5000, serves both API and frontend.

---

This frontend is designed to be:
✅ Type-safe (TypeScript)
✅ Fast (Vite + React Query)
✅ Responsive (Tailwind CSS)
✅ Accessible (Radix UI)
✅ Themable (Dark/Light mode)
✅ Testable (All components have test IDs)
