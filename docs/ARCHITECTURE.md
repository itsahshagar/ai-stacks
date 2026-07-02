# Architecture Overview

This document describes the architecture and organization of the AI Stacks monorepo.

## System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│           AI Stacks Monorepo Root                                │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │         Shared Infrastructure                           │   │
│  │ - CI/CD Workflows (.github/workflows/)                 │   │
│  │ - Common Dependencies                                   │   │
│  │ - Documentation                                         │   │
│  │ - Tools & Scripts                                      │   │
│  └──────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────┤
│                  Packages                                        │
├────────────────┬────────────────┬────────────────┬────────────────┤
│   n8n          │  supabase      │  quadratic     │ gemini-cli     │
│ (TypeScript)   │(TS/MDX)        │ (Rust/TS)      │(TypeScript)    │
├────────────────┼────────────────┼────────────────┼────────────────┤
│ goo-ai-agents  │ ai-chatbot     │ genkit-ui      │                │
│ (Python/TS)    │(TypeScript)    │ (TS)           │                │
└────────────────┴────────────────┴────────────────┴────────────────┘
```

## Package Categories

### 1. Workflow & Automation Layer

**n8n** - Workflow Automation Platform
- Orchestrates workflows with visual builder
- 400+ integrations
- Self-hosted or cloud deployment
- Native AI capabilities

### 2. Data & Backend Layer

**Supabase** - Postgres Development Platform
- Real-time database
- Authentication
- Vector embeddings for AI
- Serverless functions

### 3. AI & Intelligence Layer

**Gemini CLI** - Terminal AI Agent
- Direct Gemini API access
- CLI-based interaction
- Lightweight and focused

**Google AI Agents** - Agent Framework
- Sample implementations
- Agent development kit
- Multi-agent coordination

**Quadratic** - AI-Powered Spreadsheet
- Code execution in cells
- AI assistance
- Data analysis

### 4. UI & Frontend Layer

**AI Chatbot** - Chat Interface
- User-facing chat application
- AI-powered responses
- Conversation management

**Genkit UI** - Component Library
- Reusable UI components
- Genkit integration
- Consistent design system

## Technology Stack by Layer

### Frontend Layer
- **TypeScript**: Primary language for UI packages
- **Vue/React**: UI frameworks (where applicable)
- **SCSS**: Styling

### Backend Layer
- **TypeScript**: n8n, Supabase (core)
- **Python**: Google AI Agents

### Systems Layer
- **Rust**: Quadratic core (performance-critical)

## Data Flow Architecture

```
┌─────────────────────┐
│  User Input         │
└──────────┬──────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────┐
│   UI Layer                                                   │
│ (ai-chatbot, genkit-ui)                                      │
└──────────┬──────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────┐
│  Orchestration Layer                                         │
│ (n8n workflows)                                              │
└──────────┬──────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────┐
│  AI Intelligence Layer                                       │
│ (Gemini CLI, AI Agents,                                      │
│  Quadratic computation)                                      │
└──────────┬──────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────┐
│  Data Layer                                                  │
│ (Supabase - Postgres)                                        │
└──────────────────────────────────────────────────────────────┘
```

## Workspace Dependencies

```
ai-chatbot
    ↓
  genkit-ui
    ↓
  n8n
    ↓
  supabase ← → quadratic
    ↓
  gemini-cli, goo-ai-agents
```

## Communication Patterns

### Synchronous Communication
- REST APIs
- Direct function calls (within same package)
- Query interfaces (database)

### Asynchronous Communication
- Message queues (via n8n)
- Event streams (via Supabase)
- Scheduled workflows (via n8n)

## Scalability Considerations

### Horizontal Scaling
- **Supabase**: Database replication
- **n8n**: Distributed workers

### Vertical Scaling
- **Quadratic**: Rust backend for computation
- **Supabase**: Connection pooling

## Security Architecture

### Authentication
- Handled by Supabase (OAuth, JWT)
- Per-service API keys
- Environment-based secrets

### Authorization
- Role-based access control (RBAC)
- Workflow-level permissions (n8n)
- Database row-level security (Supabase)

### Data Protection
- Encryption in transit (HTTPS)
- Encryption at rest (Supabase)

## Monitoring & Observability

### Logging
- Centralized in each service
- Correlated via request IDs
- Structured logging (JSON)

### Metrics
- Performance metrics per service
- API response times (n8n, Supabase)

### Tracing
- Request tracing across services
- Error tracking and reporting
- Performance profiling

## Development Workflow Integration

```
Local Development
    ↓
Feature Branch
    ↓
Pull Request
    ↓
CI/CD Validation
  ├─ Lint
  ├─ Test
  ├─ Build
  └─ Type Check
    ↓
Review & Approval
    ↓
Merge to Main
    ↓
Production Deployment
```

## Future Architecture Enhancements

1. **Micro-frontend architecture** for better UI modularity
2. **Service mesh** for improved service communication
3. **Event sourcing** for audit and replay capabilities
4. **GraphQL layer** for unified data access
5. **Machine learning pipeline** integration

## References

- Individual package documentation
- [MONOREPO_GUIDE.md](./MONOREPO_GUIDE.md)
- [DEVELOPMENT.md](./DEVELOPMENT.md)
