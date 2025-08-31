# ChatGPT Production Clone - Complete AI Development Prompt

## Project Overview

Build a production-ready ChatGPT clone application using Next.js 15, React 19, TypeScript, Firebase, and OpenAI API integration. This is a full-stack web application that provides AI chat functionality, user authentication, subscription management, and admin features.

## Tech Stack & Dependencies

### Core Framework

- **Next.js 15** with App Router
- **React 19** with React DOM 19
- **TypeScript** for type safety
- **Tailwind CSS 4.1.12** for styling
- **PostCSS** for CSS processing

### Authentication & Database

- **NextAuth.js 5.0.0-beta** for authentication (Google & GitHub OAuth)
- **Firebase 10.14.1** (Firestore database, Authentication, Storage)
- **Firebase Admin 12.6.0** for server-side operations
- **React Firebase Hooks 5.1.1** for Firebase React integration

### AI & External Services

- **OpenAI API 4.80.1** for ChatGPT integration
- **Stripe 18.5.0** for payment processing and subscriptions
- **Node Fetch 3.3.2** for API requests

### UI & Styling

- **Radix UI** components (Dialog, Dropdown, Popover, Tabs, etc.)
- **Framer Motion 11.11.9** for animations
- **Lucide React 0.471.0** for icons
- **React Icons 5.3.0** for additional icons
- **Next Themes 0.4.6** for dark/light theme support
- **Tailwind Merge 2.5.4** and **Class Variance Authority 0.7.0** for utility management

### State Management & Utils

- **Zustand 5.0.8** for global state management
- **SWR 2.2.5** for data fetching
- **React Hot Toast 2.4.1** and **Sonner 2.0.7** for notifications
- **UUID 11.1.0** for unique ID generation
- **React Select 5.8.1** for enhanced select components

## Project Structure

```
chatgpt-production/
├── public/                          # Static assets
│   ├── logo.png                     # App logo
│   ├── chat.png                     # Chat icon
│   └── browserconfig.xml            # Browser configuration
├── src/
│   ├── app/                         # Next.js App Router
│   │   ├── globals.css              # Global styles
│   │   ├── layout.tsx               # Root layout with providers
│   │   ├── loading.tsx              # Loading UI
│   │   ├── not-found.tsx            # 404 page
│   │   ├── (app)/                   # Main app group
│   │   │   ├── layout.tsx           # App layout with sidebar
│   │   │   ├── page.tsx             # Homepage with chat input
│   │   │   └── chat/[id]/           # Dynamic chat routes
│   │   ├── (auth)/                  # Authentication group
│   │   │   ├── layout.tsx           # Auth layout
│   │   │   ├── signin/              # Sign-in page
│   │   │   └── signup/              # Sign-up page
│   │   ├── api/                     # API routes
│   │   │   ├── [...nextauth]/       # NextAuth configuration
│   │   │   ├── admin/               # Admin APIs
│   │   │   ├── askchat/             # Chat API endpoint
│   │   │   ├── stripe/              # Stripe webhook handlers
│   │   │   └── [other-apis]/        # Various API endpoints
│   │   ├── upgrade/                 # Subscription upgrade page
│   │   └── test-subscription/       # Subscription testing page
│   ├── components/                  # React components
│   │   ├── Chat.tsx                 # Main chat interface
│   │   ├── ChatInput.tsx            # Chat input component
│   │   ├── Message.tsx              # Message display component
│   │   ├── SideBar.tsx              # Navigation sidebar
│   │   ├── Header.tsx               # App header
│   │   ├── AdminDashboard.tsx       # Admin panel
│   │   ├── PricingModal.tsx         # Subscription pricing
│   │   ├── SettingsModal.tsx        # User settings
│   │   ├── theming/                 # Theme components
│   │   └── ui/                      # Reusable UI components
│   ├── contexts/                    # React contexts
│   │   ├── AuthContext.tsx          # Authentication context
│   │   ├── ThemeContext.tsx         # Theme context
│   │   └── SidebarContext.tsx       # Sidebar state context
│   ├── stores/                      # Zustand stores
│   │   └── chatStore.ts             # Global chat state
│   ├── lib/                         # Utility libraries
│   │   ├── chatgpt.ts               # OpenAI configuration
│   │   ├── stripe.ts                # Stripe configuration
│   │   ├── utils.ts                 # General utilities
│   │   └── seoConfig.ts             # SEO configuration
│   └── hooks/                       # Custom React hooks
├── auth.ts                          # NextAuth configuration
├── firebase.ts                      # Firebase configuration
├── firabaseAdmin.ts                 # Firebase Admin setup
├── middleware.ts                    # Next.js middleware
├── type.ts                          # TypeScript type definitions
└── components.json                  # shadcn/ui configuration
```

## Core Features to Implement

### 1. Authentication System

- **OAuth Integration**: Google and GitHub sign-in using NextAuth.js
- **Session Management**: Persistent user sessions with JWT tokens
- **User Roles**: Support for admin and regular user roles
- **Protected Routes**: Middleware for route protection

### 2. Chat Functionality

- **Real-time Chat**: Firebase Firestore for real-time messaging
- **Multiple Chat Sessions**: Create, manage, and switch between different chats
- **Message History**: Persistent chat history per user
- **AI Responses**: Integration with OpenAI GPT models
- **Typing Indicators**: Visual feedback during AI response generation
- **Model Selection**: Choose between different GPT models (GPT-3.5, GPT-4, etc.)

### 3. User Interface

- **Responsive Design**: Mobile-first responsive layout
- **Dark/Light Theme**: System preference with manual toggle
- **Sidebar Navigation**: Collapsible sidebar with chat history
- **Modern UI**: Clean, ChatGPT-inspired interface
- **Animations**: Smooth transitions using Framer Motion
- **Toast Notifications**: User feedback with react-hot-toast

### 4. Subscription System

- **Stripe Integration**: Payment processing for premium features
- **Subscription Tiers**: Free and Plus user tiers
- **Feature Gates**: Restrict premium features to Plus users
- **Billing Management**: Subscription status tracking and updates
- **Webhook Handling**: Stripe webhook processing for subscription events

### 5. Admin Features

- **User Management**: Admin dashboard for user administration
- **Usage Analytics**: Track user engagement and usage patterns
- **Content Moderation**: Tools for managing user content
- **System Configuration**: Admin settings and configuration

### 6. Advanced Features

- **File Upload**: Support for document and image uploads
- **PDF Generation**: Convert chats to PDF format
- **Image Generation**: AI-powered image creation
- **SEO Optimization**: Comprehensive SEO setup with structured data
- **Performance Optimization**: Code splitting, lazy loading, and caching

## Environment Variables Setup

Create a `.env.local` file with the following variables:

```env
# Base URL
AUTH_URL=http://localhost:3000/

# NextAuth Configuration
AUTH_SECRET="your-secret-key-here"
AUTH_GOOGLE_ID=your-google-oauth-client-id
AUTH_GOOGLE_SECRET=your-google-oauth-secret
AUTH_GITHUB_ID=your-github-oauth-app-id
AUTH_GITHUB_SECRET=your-github-oauth-secret

# OpenAI API
OPENAI_API_KEY=your-openai-api-key

# Firebase Configuration
NEXT_PUBLIC_FIREBASE_API_KEY=your-firebase-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-firebase-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id

# Firebase Admin (Server-side)
FIREBASE_SERVICE_ACCOUNT_KEY=your-service-account-json-key

# Stripe Configuration
STRIPE_SECRET_KEY=your-stripe-secret-key
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your-stripe-publishable-key
STRIPE_WEBHOOK_SECRET=your-stripe-webhook-secret
STRIPE_CHATGPT_PLUS_PRICE_ID=your-plus-subscription-price-id
```

## Implementation Guide

### Step 1: Project Setup

1. Create Next.js project with TypeScript
2. Install all dependencies from package.json
3. Configure Tailwind CSS with custom theme
4. Set up ESLint and TypeScript configuration
5. Configure PostCSS for Tailwind processing

### Step 2: Authentication Setup

1. Configure NextAuth.js with Google and GitHub providers
2. Set up Firebase Authentication
3. Create authentication pages (sign-in, sign-up)
4. Implement middleware for protected routes
5. Create AuthContext for global auth state

### Step 3: Database Configuration

1. Set up Firebase Firestore with proper security rules
2. Create collections: users, chats, messages
3. Implement Firebase Admin for server-side operations
4. Set up real-time listeners for chat updates

### Step 4: Core Chat Implementation

1. Create chat store with Zustand for state management
2. Implement chat UI components (Chat, Message, ChatInput)
3. Set up OpenAI API integration for chat responses
4. Add support for multiple chat sessions
5. Implement real-time message synchronization

### Step 5: UI Development

1. Create responsive layout with sidebar navigation
2. Implement theme switching (dark/light mode)
3. Add loading states and error handling
4. Create modal components for various features
5. Add animations and transitions

### Step 6: Subscription System

1. Set up Stripe configuration
2. Create subscription components and pricing modal
3. Implement webhook handlers for subscription events
4. Add subscription status tracking
5. Implement feature gates for premium users

### Step 7: Advanced Features

1. Add file upload functionality with Firebase Storage
2. Implement PDF generation for chat exports
3. Add image generation capabilities
4. Create admin dashboard for user management
5. Implement SEO optimization and structured data

### Step 8: Testing & Deployment

1. Add error boundaries and comprehensive error handling
2. Implement proper loading states throughout the app
3. Test all authentication flows and subscription processes
4. Optimize performance with lazy loading and code splitting
5. Deploy to Vercel with proper environment variable configuration

## Key Implementation Details

### User State Management (Zustand Store)

```typescript
interface User {
  _id: string;
  name: string;
  email: string;
  avatar: string;
  role: "user" | "admin";
  isPlusUser?: boolean;
  subscriptionStatus?:
    | "free"
    | "active"
    | "canceled"
    | "past_due"
    | "unpaid"
    | "incomplete";
  subscriptionId?: string;
  subscriptionExpiresAt?: number;
}
```

### Message Structure

```typescript
interface Message {
  text: string;
  createdAt: Number;
  user: {
    _id: string;
    name: string;
    avatar: string;
  };
}
```

### Firebase Firestore Structure

```
users/
  {userEmail}/
    chats/
      {chatId}/
        messages/
          {messageId}
```

### API Endpoints

- `/api/askchat` - Main chat API for OpenAI integration
- `/api/admin/*` - Admin management APIs
- `/api/stripe/*` - Stripe webhook and subscription APIs
- `/api/check-model-access` - Feature gate validation
- `/api/upload-image` - File upload handling

## SEO & Performance Requirements

- Comprehensive meta tags and Open Graph data
- Structured data for search engines
- Lazy loading for components and images
- Code splitting for optimal bundle sizes
- Service worker for caching (optional)
- Performance monitoring and analytics

## Security Considerations

- Input validation and sanitization
- Rate limiting for API endpoints
- CORS configuration
- Content Security Policy headers
- Secure token handling
- Protected admin routes
- Firebase security rules

## Deployment Configuration

- Configure for Vercel deployment
- Set up environment variables in production
- Configure domain and SSL
- Set up monitoring and analytics
- Configure Stripe webhooks for production
- Set up Firebase production environment

This prompt provides a complete blueprint for building a production-ready ChatGPT clone. Follow the implementation guide step by step, ensuring each feature is properly tested before moving to the next phase. The resulting application should be a fully functional, scalable, and secure chat platform with premium subscription features.
