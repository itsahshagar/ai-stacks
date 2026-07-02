# Contributing to AI Stacks Monorepo

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the AI Stacks monorepo.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Submitting Changes](#submitting-changes)
- [Reporting Issues](#reporting-issues)
- [Package-Specific Guidelines](#package-specific-guidelines)

## Code of Conduct

This project adheres to a code of conduct. By participating, you are expected to uphold this code.

## Getting Started

1. **Fork the repository**
   ```bash
   git clone https://github.com/itsahshagar/ai-stacks.git
   cd ai-stacks
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Workflow

### Working with Workspaces

To work on a specific package:

```bash
cd packages/[package-name]
npm install
npm run dev
```

### Running Tests

```bash
# Test all packages
npm run test

# Test a specific package
cd packages/[package-name]
npm run test
```

### Linting and Type Checking

```bash
# Lint all packages
npm run lint

# Type check all packages
npm run type-check
```

## Submitting Changes

1. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: description of your changes"
   ```

2. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

3. **Create a Pull Request**
   - Provide a clear description of the changes
   - Link any related issues
   - Include screenshots or examples if applicable

### Commit Message Guidelines

Use conventional commit format:

- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation
- `style:` for code style changes
- `refactor:` for code refactoring
- `test:` for test additions
- `chore:` for maintenance tasks

Example:
```
feat(n8n): add new workflow trigger type
fix(supabase): resolve connection timeout issue
```

## Reporting Issues

When reporting issues, please include:

- A clear title and description
- Steps to reproduce the issue
- Expected behavior vs. actual behavior
- Environment information (OS, Node version, etc.)
- Screenshots or error logs if applicable
- Which package is affected

## Package-Specific Guidelines

Each package may have its own contribution guidelines. Please check the individual package's README and CONTRIBUTING files:

- [n8n Contributing](./packages/n8n/CONTRIBUTING.md)
- [Supabase Contributing](./packages/supabase/CONTRIBUTING.md)
- [Quadratic Contributing](./packages/quadratic/CONTRIBUTING.md)
- [Gemini CLI Contributing](./packages/gemini-cli/CONTRIBUTING.md)
- [Google AI Agents Contributing](./packages/goo-ai-agents/CONTRIBUTING.md)
- [AI Chatbot Contributing](./packages/ai-chatbot/CONTRIBUTING.md)
- [Genkit UI Contributing](./packages/genkit-ui/CONTRIBUTING.md)

## Questions?

Feel free to open an issue or discussion for any questions about contributing.

Thank you for contributing! 🙏
