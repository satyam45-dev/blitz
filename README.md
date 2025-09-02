# ⚡ Blitz - AI-Powered Code Generation Platform

**Blitz** is a revolutionary AI-powered platform that transforms natural language descriptions into fully functional web applications. Think of it as "Figma for developers" - but instead of just designing, you describe what you want to build, and Blitz generates working React applications with real code.

## 🎯 What Makes Blitz Unique

Blitz bridges the gap between idea and implementation by:
- Converting natural language prompts into functional React/Next.js applications
- Providing real-time code execution in secure sandboxes
- Offering both visual preview and source code access
- Supporting iterative development through conversational AI

## 🏗️ Architecture Overview

### Core Tech Stack
- **Frontend**: Next.js 15 with App Router, React 19, TypeScript
- **Styling**: Tailwind CSS 4, Shadcn/ui components
- **Authentication**: Clerk (sign-in/sign-up with social providers)
- **Database**: PostgreSQL with Prisma ORM
- **API Layer**: tRPC for type-safe APIs
- **AI Integration**: Inngest with OpenAI/Gemini agents
- **Code Execution**: E2B sandboxes for secure code execution
- **State Management**: TanStack Query (React Query)

### Key Features
- **Project-based Organization**: Each project contains multiple iterations/fragments
- **Real-time Chat Interface**: Conversational AI for iterative development
- **Live Code Preview**: Instant visualization of generated applications
- **Code Editor**: View and understand the generated source code
- **Template Library**: Pre-built prompts for common app types
- **Secure Execution**: Isolated sandbox environments

## 📁 Project Structure

```
📦 blitz/
├── prisma/                  # Database schema and migrations
│   ├── schema.prisma        # User, Project, Message, Fragment models
│   └── migrations/          # Database migration files
├── sandbox-templates/       # E2B Docker configurations
│   └── nextjs/             # Next.js sandbox template
├── src/
│   ├── app/                # Next.js App Router
│   │   ├── (home)/         # Landing page with project creation
│   │   ├── projects/       # Dynamic project viewer
│   │   ├── sign-in/        # Authentication pages
│   │   ├── sign-up/        
│   │   └── api/            # API routes (tRPC, Inngest)
│   ├── components/         # Reusable UI components
│   │   ├── ui/             # Shadcn/ui components
│   │   ├── file-explorer.tsx
│   │   └── code-view/      # Code syntax highlighting
│   ├── modules/            # Feature-based modules
│   │   ├── home/           # Landing page logic
│   │   ├── projects/       # Project management
│   │   ├── messages/       # Chat functionality
│   │   └── api-key/        # LLM API key management
│   ├── trpc/               # Type-safe API layer
│   ├── inngest/            # AI agent functions
│   ├── lib/                # Utilities and database
│   └── hooks/              # Custom React hooks
└── public/                 # Static assets
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- PostgreSQL database
- Clerk account for authentication
- E2B account for code execution
- OpenAI/Gemini API keys

### Environment Variables
```bash
# Database
DATABASE_URL="postgresql://..."

# Authentication (Clerk)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=""
CLERK_SECRET_KEY=""

# AI Services
OPENAI_API_KEY=""
ANTHROPIC_API_KEY=""

# Code Execution (E2B)
E2B_API_KEY=""

# Background Jobs (Inngest)
INNGEST_EVENT_KEY=""
INNGEST_SIGNING_KEY=""
```

### Installation & Setup

1. **Clone and Install**
   ```bash
   git clone <repository>
   cd blitz
   npm install
   ```

2. **Database Setup**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

3. **Start Development Server**
   ```bash
   npm run dev
   ```

4. **Start Inngest Dev Server** (separate terminal)
   ```bash
   npx inngest-cli@latest dev
   ```

## 🧠 How It Works

### 1. Project Creation Flow
```mermaid
graph LR
    A[User Input] --> B[Create Project]
    B --> C[Generate AI Prompt]
    C --> D[Inngest Agent]
    D --> E[Code Generation]
    E --> F[E2B Sandbox]
    F --> G[Live Preview]
```

### 2. AI Agent Architecture
- **Inngest Functions**: Handle background AI processing
- **Tool Integration**: File creation, terminal commands, package installation
- **Iterative Development**: Each message creates new fragments
- **State Management**: Maintains conversation context and project state


## 🔧 Key Components

### Frontend Architecture
- **Modular Design**: Feature-based folder structure
- **Type Safety**: Full TypeScript integration with tRPC
- **Responsive UI**: Mobile-first design with Tailwind CSS
- **Real-time Updates**: Optimistic updates with React Query
- **Error Boundaries**: Graceful error handling

### Backend Services
- **tRPC Routers**: Type-safe API endpoints
- **Prisma Client**: Type-safe database operations  
- **Clerk Integration**: Secure authentication middleware
- **Inngest Functions**: Async AI processing pipeline

### AI Integration
- **Multi-Model Support**: OpenAI GPT and Google Gemini
- **Agent Framework**: Structured tool usage and state management
- **Sandbox Execution**: Secure code execution with E2B
- **Conversation Memory**: Maintains context across interactions

## 🎨 User Experience

### Landing Page
- Clean, modern design with project templates
- Quick start prompts for common app types
- Authentication integration with social login

### Project Interface
- **Split Layout**: Chat on left, preview/code on right
- **Real-time Chat**: Conversational interface for iterations
- **Live Preview**: Instant visualization in iframe
- **Code Explorer**: Browse generated files and structure
- **Fragment Management**: Navigate between different versions

## 🔒 Security & Performance

- **Sandbox Isolation**: Code execution in secure E2B containers
- **Authentication**: Clerk-based user management
- **Database Security**: Prisma with row-level security
- **Type Safety**: End-to-end TypeScript coverage
- **Error Handling**: Comprehensive error boundaries
- **Performance**: Optimized builds with Next.js 15

## 🚀 Deployment

This application is designed for deployment on Vercel with:
- Automatic deployments from Git
- Environment variable management
- Serverless functions for API routes
- PostgreSQL database (Neon, Supabase, etc.)

## 🧩 Extensibility

The modular architecture supports:
- New AI models and providers
- Additional sandbox templates
- Custom UI components
- Extended tool capabilities
- Third-party integrations

---

**Blitz represents the future of development tools** - where natural language becomes the primary interface for creating software, democratizing app development while maintaining professional-grade code quality.
