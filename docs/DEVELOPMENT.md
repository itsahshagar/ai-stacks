# Development Setup Guide

This guide walks you through setting up your development environment for the AI Stacks monorepo.

## Prerequisites

### System Requirements

- **Node.js**: 16.x or higher (18+ recommended)
- **npm**: 8.x or higher
- **Git**: 2.30 or higher
- **Disk Space**: At least 5 GB free space
- **RAM**: 8 GB minimum (16+ recommended for optimal experience)

### Operating Systems

Supported on:
- macOS (Intel and Apple Silicon)
- Linux (Ubuntu, Debian, Fedora, etc.)
- Windows (with WSL2 recommended)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/itsahshagar/ai-stacks.git
cd ai-stacks
```

### 2. Install Dependencies

```bash
npm install
```

This will:
- Install root-level dependencies
- Install dependencies for all packages
- Link packages together via workspaces

**Note**: First installation may take 5-10 minutes depending on your internet speed and disk I/O.

### 3. Verify Installation

```bash
npm --version  # Should be 8.x or higher
node --version # Should be 16.x or higher
```

## Development Workflow

### Start Development for a Specific Package

```bash
cd packages/n8n
npm run dev
```

Each package has different commands. Check the individual package's README for specific dev setup.

### Running Tests

```bash
# Test all packages
npm run test --workspaces

# Test specific package
cd packages/n8n
npm run test
```

### Linting

```bash
# Lint all packages
npm run lint --workspaces

# Fix linting issues
npm run lint -- --fix --workspaces
```

### Type Checking

```bash
# Type check all packages
npm run type-check --workspaces
```

### Building

```bash
# Build all packages
npm run build --workspaces

# Build specific package
cd packages/n8n
npm run build
```

## IDE/Editor Setup

### Visual Studio Code

1. **Recommended Extensions**:
   - ES7+ React/Redux/React-Native snippets
   - TypeScript Vue Plugin
   - Prettier - Code formatter
   - ESLint
   - Python (for Python packages)
   - Rust Analyzer (for Rust packages)

2. **Workspace Settings** (.vscode/settings.json):
   ```json
   {
     "editor.formatOnSave": true,
     "editor.defaultFormatter": "esbenp.prettier-vscode",
     "eslint.validate": ["javascript", "typescript"],
     "[python]": {
       "editor.defaultFormatter": "ms-python.python",
       "editor.formatOnSave": true
     }
   }
   ```

### WebStorm/IntelliJ IDEA

1. Open the project root
2. Enable npm workspaces: Settings → Languages & Frameworks → Node.js and npm
3. Mark packages folders as source roots

### Vim/Neovim

Use LSP setup for TypeScript, Python, and Rust support.

## Git Configuration

### Set Up Git Hooks

```bash
# Install pre-commit hooks (if available)
npm run prepare
```

### Configure Git User

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Environment Variables

Each package may require specific environment variables. Check individual package documentation for `.env.example` files.

Example for some packages:

```bash
cd packages/supabase
cp .env.example .env.local
# Edit .env.local with your configuration
```

## Troubleshooting

### Issue: Dependencies not installed correctly

**Solution**:
```bash
rm -rf node_modules
npm install
```

### Issue: Port already in use

**Solution**: Check which process is using the port and either stop it or use a different port.

```bash
# macOS/Linux
lsof -i :3000

# Windows
netstat -ano | findstr :3000
```

### Issue: TypeScript errors in VS Code

**Solution**: Restart the TypeScript server:
- VS Code: Cmd/Ctrl + Shift + P → "TypeScript: Restart TS Server"

### Issue: Module not found errors

**Solution**: Ensure all dependencies are installed and linked:
```bash
npm install
npm run build --workspaces
```

### Issue: Disk space errors during installation

**Solution**: Clean up and reinstall:
```bash
rm -rf node_modules
rm package-lock.json
npm cache clean --force
npm install
```

## Performance Tips

1. **Use npm v8+** for better workspace support
2. **Install Node version manager** (nvm) for easy version switching
3. **Use SSD** for significantly faster builds
4. **Consider developing on WSL2** if using Windows
5. **Keep dependencies updated** regularly

## Next Steps

1. Read individual package READMEs for specific setup
2. Review [MONOREPO_GUIDE.md](./MONOREPO_GUIDE.md)
3. Check [ARCHITECTURE.md](./ARCHITECTURE.md) for system design
4. Read [../CONTRIBUTING.md](../CONTRIBUTING.md) for contribution guidelines

## Getting Help

- Check package-specific documentation
- Open an issue on GitHub
- Review error logs carefully
- Use `npm ls` to debug dependency trees

---

Happy coding! 🚀
