# Monorepo Guide

This document explains the structure and conventions used in the AI Stacks monorepo.

## Overview

The AI Stacks monorepo uses npm workspaces to manage multiple packages in a single repository. This allows for:

- **Atomic commits** across multiple packages
- **Shared CI/CD** configuration
- **Centralized dependency management**
- **Unified development experience**

## Directory Structure

```
ai-stacks/
├── packages/
│   ├── n8n/
│   ├── supabase/
│   ├── quadratic/
│   ├── gemini-cli/
│   ├── goo-ai-agents/
│   ├── ai-chatbot/
│   └── genkit-ui/
├── tools/
│   └── [shared utilities and scripts]
├── docs/
│   ├── MONOREPO_GUIDE.md (this file)
│   ├── DEVELOPMENT.md
│   └── ARCHITECTURE.md
├── .github/
│   └── workflows/
│       └── [GitHub Actions workflows]
├── package.json
├── .gitignore
├── README.md
└── CONTRIBUTING.md
```

## Packages

### Core Packages

#### 1. n8n
- **Type**: Workflow Automation Platform
- **Language**: TypeScript (90.4%)
- **Size**: ~155 MB
- **Description**: Fair-code workflow automation platform with native AI capabilities
- **Homepage**: https://n8n.io

#### 2. supabase
- **Type**: Database & Backend Platform
- **Language**: TypeScript (67.6%), MDX (28.2%)
- **Size**: ~2.3 GB
- **Description**: Postgres development platform for web, mobile, and AI applications
- **Homepage**: https://supabase.com

#### 3. quadratic
- **Type**: Spreadsheet Application
- **Language**: Rust (50.8%), TypeScript (47.2%)
- **Size**: ~1.1 GB
- **Description**: AI-powered spreadsheet with code and connections
- **Homepage**: https://QuadraticHQ.com

#### 4. gemini-cli
- **Type**: CLI Agent
- **Language**: TypeScript (95.3%)
- **Size**: ~7 MB
- **Description**: Terminal-based AI agent powered by Google Gemini
- **Default Branch**: main

#### 5. goo-ai-agents
- **Type**: AI Agent Samples
- **Language**: Python (87.4%), TypeScript (5%)
- **Size**: ~25 MB
- **Description**: Collection of sample agents built with Google Agent Development Kit
- **Homepage**: https://google.github.io/adk-docs/

#### 6. ai-chatbot
- **Type**: Chat Application
- **Language**: TypeScript (96.6%)
- **Size**: ~456 KB
- **Description**: AI-powered chatbot application
- **Privacy**: Private repository

#### 7. genkit-ui
- **Type**: UI Components
- **Language**: TypeScript
- **Size**: ~74 KB
- **Description**: UI components for Genkit integration
- **Privacy**: Private repository

## Working with Workspaces

### Install All Dependencies

```bash
npm install
```

This installs dependencies for all packages and links them together.

### Install Dependencies for a Specific Package

```bash
cd packages/n8n
npm install
```

### Run Scripts in a Specific Package

```bash
npm --workspace=packages/n8n run build
# or
cd packages/n8n && npm run build
```

### Run Scripts in All Packages

```bash
npm run build --workspaces
```

## Git Workflow

### Creating a Branch

```bash
git checkout -b feature/package-name/feature-description
```

Example: `feature/n8n/add-custom-nodes`

### Committing Changes

Use the format: `<scope>: <description>`

```bash
git commit -m "feat(n8n): add custom node support"
git commit -m "fix(supabase): resolve connection issue"
git commit -m "docs(ai-chatbot): update README"
```

### Creating Pull Requests

1. Push your branch to your fork
2. Create a PR with a clear title and description
3. Reference any related issues
4. Ensure CI passes

## CI/CD

GitHub Actions workflows are configured in `.github/workflows/`:

- **lint**: Runs linting across all packages
- **test**: Runs tests across all packages
- **build**: Builds all packages

## Dependencies

### Shared Dependencies

Root-level `package.json` includes shared dev dependencies:

- TypeScript
- Linting tools
- Testing frameworks

### Package-Specific Dependencies

Each package has its own `package.json` with specific dependencies.

## Performance Considerations

- **Install time**: Initial `npm install` may take time due to the size of packages (especially supabase ~2.3 GB and quadratic ~1.1 GB)
- **Disk space**: Ensure you have at least 5 GB of free space
- **Build time**: Building all packages can take several minutes

## Troubleshooting

### Dependencies Not Linked

```bash
npm install
npm run build --workspaces
```

### Port Conflicts During Development

Each package may use different ports. Check individual package documentation.

### Branch Conflicts

When pulling changes, ensure all workspaces are up to date:

```bash
git pull origin main
npm install
```

## Best Practices

1. **Always commit to feature branches** - Never commit directly to `main`
2. **Link issues in PRs** - Use "Closes #123" format
3. **Keep commits atomic** - One feature/fix per commit
4. **Test before pushing** - Run `npm run test` locally
5. **Update documentation** - Keep READMEs current
6. **Follow conventions** - Use consistent naming and code style

## Resources

- [npm workspaces documentation](https://docs.npmjs.com/cli/v8/using-npm/workspaces)
- [Individual package READMEs](../packages/)
- [Architecture guide](./ARCHITECTURE.md)
- [Development setup](./DEVELOPMENT.md)
