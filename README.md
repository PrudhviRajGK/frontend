# Kraya-AI Frontend

Modern React-based frontend for AI-powered sales automation platform with real-time updates and intuitive UI.

## Tech Stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- TanStack Query (React Query)
- Zustand (State Management)
- React Router v6
- Socket.IO Client
- Axios
- React Hot Toast
- Lucide Icons
- @dnd-kit (Drag & Drop)

## Prerequisites

- Node.js 18 or higher
- npm or yarn
- Backend API running (default: http://localhost:4000)

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Setup

```bash
cp .env.example .env
```

Edit `.env`:

```env
VITE_API_BASE_URL=http://localhost:4000/api
VITE_SOCKET_URL=http://localhost:4000
```

### 3. Start Development Server

```bash
npm run dev
```

Application will run on: http://localhost:3000

## Default Login Credentials

```
Email: admin@kraya.ai
Password: Admin@123
Tenant: demo-tenant
```

## Available Scripts

```bash
npm run dev        # Start development server
npm run build      # Build for production
npm run preview    # Preview production build
npm run lint       # Run ESLint
npm run type-check # TypeScript type checking
npm test           # Run tests
```

## Project Structure

```
frontend/
├── src/
│   ├── pages/           # Page components
│   │   ├── Login.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Leads.tsx
│   │   ├── LeadDetail.tsx
│   │   ├── Conversations.tsx
│   │   ├── ConversationView.tsx
│   │   ├── Workflows.tsx
│   │   ├── LeadsPipeline.tsx
│   │   ├── Analytics.tsx
│   │   └── KnowledgeBase.tsx
│   ├── components/      # Reusable components
│   │   └── Layout.tsx
│   ├── services/        # API services
│   │   └── api.ts
│   ├── store/           # State management
│   │   └── authStore.ts
│   ├── types/           # TypeScript types
│   │   └── index.ts
│   ├── App.tsx          # Main app component
│   ├── main.tsx         # Entry point
│   └── index.css        # Global styles
├── public/              # Static assets
├── index.html
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

## Features

### Pages

1. **Dashboard** - Overview with key metrics
2. **Leads** - Lead management with create/edit/delete
3. **Lead Detail** - Individual lead view with conversation history
4. **Conversations** - WhatsApp conversation list
5. **Conversation View** - Real-time messaging interface
6. **Workflows** - Workflow automation management
7. **Pipeline** - Drag-and-drop kanban board
8. **Analytics** - Performance metrics and charts
9. **Knowledge Base** - AI prompts configuration

### Key Features

- Real-time updates via Socket.IO
- Drag-and-drop pipeline management
- AI-powered lead qualification
- WhatsApp message integration
- Workflow automation
- Multi-tenant support
- Role-based access control
- Responsive design
- Toast notifications
- Loading states
- Error handling

## Configuration

### API Base URL

Update `VITE_API_BASE_URL` in `.env` to point to your backend:

```env
# Development
VITE_API_BASE_URL=http://localhost:4000/api

# Production
VITE_API_BASE_URL=https://api.yourdomain.com/api
```

### Socket.IO URL

Update `VITE_SOCKET_URL` for real-time features:

```env
VITE_SOCKET_URL=http://localhost:4000
```

## Building for Production

```bash
# Build
npm run build

# Preview build locally
npm run preview
```

Build output will be in `dist/` directory.

## Deployment

### Static Hosting (Vercel, Netlify, etc.)

1. Build the project: `npm run build`
2. Deploy the `dist/` folder
3. Configure environment variables on hosting platform
4. Set up redirects for SPA routing

### Nginx

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /path/to/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://backend:4000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Docker

```dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| VITE_API_BASE_URL | Backend API URL | Yes |
| VITE_SOCKET_URL | Socket.IO server URL | Yes |

## Styling

### Tailwind CSS

The project uses Tailwind CSS for styling. Configuration in `tailwind.config.js`.

### Custom Styles

Global styles in `src/index.css`.

## State Management

### Zustand (Auth State)

```typescript
// src/store/authStore.ts
const useAuthStore = create<AuthState>((set) => ({
  user: null,
  token: null,
  login: (user, token) => set({ user, token }),
  logout: () => set({ user: null, token: null }),
}));
```

### TanStack Query (Server State)

```typescript
const { data, isLoading } = useQuery({
  queryKey: ['leads'],
  queryFn: async () => {
    const response = await api.get('/leads');
    return response.data.data;
  },
});
```

## API Integration

All API calls go through `src/services/api.ts`:

```typescript
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
});

// Request interceptor adds auth token
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

## Real-Time Updates

Socket.IO integration for live updates:

```typescript
import io from 'socket.io-client';

const socket = io(import.meta.env.VITE_SOCKET_URL, {
  auth: { token: authStore.token }
});

socket.on('message:new', (message) => {
  // Handle new message
});
```

## Testing

```bash
# Run tests
npm test

# Run with coverage
npm run test:coverage

# Run in watch mode
npm run test:watch
```

## Troubleshooting

### API Connection Issues
- Verify backend is running
- Check VITE_API_BASE_URL in .env
- Check CORS settings on backend

### Build Errors
- Clear node_modules: `rm -rf node_modules && npm install`
- Clear Vite cache: `rm -rf node_modules/.vite`
- Check TypeScript errors: `npm run type-check`

### Socket.IO Not Connecting
- Verify VITE_SOCKET_URL is correct
- Check backend Socket.IO configuration
- Verify authentication token is valid

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Proprietary - All rights reserved

## Support

For issues and questions, please contact the development team.
