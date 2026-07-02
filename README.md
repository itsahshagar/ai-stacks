# AI Platform Monorepo

A unified development environment combining multiple AI and automation platforms into a single monorepo structure.

## 📦 Packages

### Workflow & Automation
- **[packages/n8n](./packages/n8n)** - Fair-code workflow automation platform with native AI capabilities. Combine visual building with custom code, self-host or cloud, 400+ integrations.
- **[packages/supabase](./packages/supabase)** - The Postgres development platform. Supabase gives you a dedicated Postgres database to build your web, mobile, and AI applications.

### AI & Spreadsheet Tools
- **[packages/quadratic](./packages/quadratic)** - Spreadsheet with AI, Code, Connections.
- **[packages/gemini-cli](./packages/gemini-cli)** - An open-source AI agent that brings the power of Gemini directly into your terminal.
- **[packages/goo-ai-agents](./packages/goo-ai-agents)** - A collection of sample agents built with Agent Development (ADK).

### UI & Chat
- **[packages/ai-chatbot](./packages/ai-chatbot)** - AI-powered chatbot application.
- **[packages/genkit-ui](./packages/genkit-ui)** - UI components for Genkit integration.

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ or equivalent runtime for your language
- Git

### Installation

```bash
git clone https://github.com/itsahshagar/ai-stacks.git
cd ai-stacks
npm install
```

### Development

Each package has its own workspace configuration. To develop a specific package:

```bash
cd packages/[package-name]
# Follow the package's individual README for setup
```

## 📋 Project Structure

```
ai-stacks/
├── packages/
│   ├── n8n/                # TypeScript - Workflow Automation (90.4% TS)
│   ├── supabase/           # TypeScript/MDX - Postgres Platform (67.6% TS)
│   ├── quadratic/          # Rust/TypeScript - Spreadsheet (50.8% Rust)
│   ├── gemini-cli/         # TypeScript - CLI Agent (95.3% TS)
│   ├── goo-ai-agents/      # Python/TypeScript - AI Agents (87.4% Python)
│   ├── ai-chatbot/         # TypeScript - Chatbot (96.6% TS)
│   └── genkit-ui/          # TypeScript - UI Components
├── tools/                  # Shared tools and utilities
├── docs/                   # Monorepo documentation
├── .github/                # GitHub Actions and workflows
├── package.json            # Root workspace configuration
└── README.md               # This file
```

## 🔧 Technology Stack

- **Languages**: TypeScript, Python, Rust, JavaScript, Vue, SCSS, MDX
- **Frameworks**: Various (see individual package READMEs)
- **Package Manager**: npm workspaces / language-specific managers
- **CI/CD**: GitHub Actions

## 📦 Package Details

| Package | Language | Purpose | Repo |
|---------|----------|---------|------|
| n8n | TypeScript (90.4%) | Workflow automation with AI | github.com/itsahshagar/n8n |
| supabase | TypeScript (67.6%) | Postgres development platform | github.com/itsahshagar/supabase |
| quadratic | Rust (50.8%) | AI-powered spreadsheet | github.com/itsahshagar/quadratic |
| gemini-cli | TypeScript (95.3%) | Gemini AI terminal agent | github.com/itsahshagar/gemini-cli |
| goo-ai-agents | Python (87.4%) | Google AI agent samples | github.com/itsahshagar/goo-ai-agents |
| ai-chatbot | TypeScript (96.6%) | AI chatbot application | github.com/itsahshagar/ai-chatbot |
| genkit-ui | TypeScript | Genkit UI components | github.com/itsahshagar/genkit-ui |

## 📖 Documentation

- [Monorepo Guide](./docs/MONOREPO_GUIDE.md) - General monorepo structure and conventions
- [Contributing Guide](./CONTRIBUTING.md) - How to contribute to this monorepo
- [Development Setup](./docs/DEVELOPMENT.md) - Detailed development environment setup
- [Package Architecture](./docs/ARCHITECTURE.md) - Detailed architecture of packages

## 🤝 Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📝 License

This monorepo contains multiple projects with different licenses:
- n8n: Other
- supabase: Apache 2.0
- quadratic: Other
- gemini-cli: Apache 2.0
- goo-ai-agents: Apache 2.0
- ai-chatbot: Other
- genkit-ui: Unlicensed

Please refer to individual package licenses for usage terms.

## 👥 Author

Created by [@itsahshagar](https://github.com/itsahshagar)

## 📞 Support

For support, documentation, and issues related to individual packages:
- **n8n**: https://n8n.io
- **Supabase**: https://supabase.com
- **Quadratic**: https://QuadraticHQ.com
- **Gemini CLI**: https://google.github.io/gemini-cli/
- **Google AI Agents**: https://google.github.io/adk-docs/

---

**Last Updated**: July 2, 2026
