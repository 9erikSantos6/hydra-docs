# Developer Guide

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Environment Setup](#environment-setup)
4. [Project Structure](#project-structure)
5. [Development](#development)
6. [Build and Deploy](#build-and-deploy)
7. [Testing](#testing)
8. [Contributing](#contributing)

## Overview

Hydra Launcher is an open-source gaming platform built with:
- **Frontend**: Electron + React + TypeScript
- **Backend**: Node.js (processo principal do Electron)
- **RPC Python**: Flask + libtorrent para downloads

### Main Technologies

- **Electron 37.7.1**: Desktop application framework
- **React 18.2.0**: UI library
- **TypeScript 5.3.3**: Typed language
- **Redux Toolkit**: State management
- **Python 3.x**: RPC service for downloads
- **libtorrent**: Torrent downloads
- **aria2**: HTTP downloads

## Architecture

### Process Structure

```
┌─────────────────────────────────────┐
│     Main Process                    │
│  - Window management                │
│  - IPC handlers                     │
│  - System services                  │
│  - API integration                  │
└──────────────┬──────────────────────┘
               │
               ├──────────────────────┐
               │                      │
┌──────────────▼──────────┐  ┌───────▼──────────┐
│  Renderer Process       │  │  Python RPC      │
│  - React Interface      │  │  - Downloads     │
│  - Redux Store          │  │  - Torrents      │
│  - UI Components        │  │  - HTTP via aria2│
└─────────────────────────┘  └──────────────────┘
```

### Data Flow

1. **Renderer → Main**: Via IPC (Inter-Process Communication)
2. **Main → Python RPC**: Via HTTP (Flask API)
3. **Main → Renderer**: Via IPC events
4. **Main → API Externa**: Via axios (Hydra API)

## Environment Setup

### Prerequisites

- Node.js >= 18.x
- Yarn >= 1.19.1
- Python 3.x
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/hydralauncher/hydra.git
cd hydra

# Install Node.js dependencies
yarn install

# Install Python dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit the .env file with your settings
```

### Environment Variables

Create a `.env` file based on `.env.example`:

```env
MAIN_VITE_API_URL=https://api.hydralauncher.gg
MAIN_VITE_AUTH_URL=https://auth.hydralauncher.gg
MAIN_VITE_WS_URL=wss://ws.hydralauncher.gg
MAIN_VITE_NIMBUS_API_URL=https://nimbus.hydralauncher.gg
RENDERER_VITE_REAL_DEBRID_REFERRAL_ID=seu_id
RENDERER_VITE_TORBOX_REFERRAL_CODE=seu_codigo
MAIN_VITE_LAUNCHER_SUBDOMAIN=launcher
```

## Project Structure

```
hydra/
├── src/
│   ├── main/              # Electron main process
│   │   ├── events/        # IPC handlers
│   │   ├── services/      # Services (downloads, API, etc)
│   │   ├── helpers/       # Helper functions
│   │   └── level/         # LevelDB database
│   ├── renderer/          # React interface
│   │   └── src/
│   │       ├── components/  # Reusable components
│   │       ├── pages/       # Application pages
│   │       ├── features/    # Redux slices
│   │       └── hooks/       # Custom hooks
│   ├── preload/           # Preload script (bridge)
│   ├── shared/            # Shared code
│   ├── types/             # TypeScript definitions
│   └── locales/           # i18n translations
├── python_rpc/            # Python service for downloads
├── binaries/              # Executables (7z, aria2)
├── resources/             # Static assets
└── docs/                  # Documentation
```

### Main Directories

#### `/src/main`
Contains Electron main process logic:
- **events/**: IPC communication handlers
- **services/**: Business logic (downloads, authentication, etc)
- **level/**: Data persistence with LevelDB

#### `/src/renderer`
React user interface:
- **components/**: Reusable UI components
- **pages/**: Complete application pages
- **features/**: Redux slices for state management

#### `/python_rpc`
Python service to manage downloads:
- **main.py**: Flask API
- **torrent_downloader.py**: Torrent manager
- **http_downloader.py**: HTTP download manager

## Development

### Available Commands

```bash
# Development (hot reload)
yarn dev

# Production build
yarn build

# Type checking
yarn typecheck

# Linting
yarn lint

# Code formatting
yarn format

# Platform-specific build
yarn build:win    # Windows
yarn build:mac    # macOS
yarn build:linux  # Linux
```

### Local Development

1. **Start development mode**:
```bash
yarn dev
```

2. **Electron will open automatically** with hot reload enabled

3. **Logs**: Check the terminal console and Electron DevTools

### IPC Events Structure

IPC events follow this pattern:

```typescript
// Main process (handler)
import { registerEvent } from "./register-event";

const myEvent = async (src, param1, param2) => {
  // Logic here
  return result;
};

registerEvent("my-event", myEvent);

// Renderer process (call)
const result = await window.electron.invoke("my-event", param1, param2);
```

### Adding New Events

1. Create file in `src/main/events/[category]/`
2. Implement handler function
3. Register with `registerEvent`
4. Export in category's `index.ts`
5. Use in renderer via `window.electron.invoke`

### Working with LevelDB

```typescript
import { db, levelKeys } from "@main/level";

// Save data
await db.put(levelKeys.userPreferences, data, {
  valueEncoding: "json"
});

// Read data
const data = await db.get(levelKeys.userPreferences, {
  valueEncoding: "json"
});

// Use sublevels
import { gamesSublevel } from "@main/level/sublevels/games";
await gamesSublevel.put(key, value);
```

### Python RPC

The Python service is started automatically by the main process:

```typescript
// src/main/services/python-rpc.ts
PythonRPC.start(port, password, downloadPayload);
```

#### Available Endpoints

- `GET /status`: Current download status
- `GET /seed-status`: Seeding status
- `POST /action`: Control downloads (start, pause, cancel)
- `POST /profile-image`: Process profile images
- `GET /process-list`: List system processes

## Build and Deploy

### Build Local

```bash
# Full build
yarn build

# Build without packaging
yarn build:unpack
```

### Electron Builder Configuration

See `electron-builder.yml` for build settings:
- Application icons
- Included/excluded files
- Installer settings
- Code signing

### CI/CD

The project uses GitHub Actions:
- `.github/workflows/build.yml`: Automated build
- `.github/workflows/release.yml`: Release publishing
- `.github/workflows/lint.yml`: Code verification

## Testing

### Test Structure

```bash
# Run tests
yarn test

# Tests with coverage
yarn test:coverage
```

### Best Practices

1. Test IPC handlers in isolation
2. Mock external services
3. Test React components with React Testing Library
4. Test business logic in services

## Contributing

### Workflow

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'feat: add new feature'`
4. Push to branch: `git push origin feature/my-feature`
5. Open a Pull Request

### Code Conventions

- **Commits**: Follow [Conventional Commits](https://www.conventionalcommits.org/)
- **TypeScript**: Use explicit types
- **Formatting**: Prettier (run `yarn format`)
- **Linting**: ESLint (run `yarn lint`)

### Conventional Commits

```
feat: new feature
fix: bug fix
docs: documentation
style: formatting
refactor: refactoring
test: tests
chore: maintenance tasks
```

### Code Review

All PRs go through:
1. Automated checks (CI)
2. Code review
3. Functionality tests
4. Maintainer approval

## Additional Resources

- [Developer Guide](./developer-guide.md)
- [Architecture](./architecture.md)

## Support

- GitHub Issues: [hydralauncher/hydra/issues](https://github.com/hydralauncher/hydra/issues)
- Documentation: [docs.hydralauncher.gg](https://docs.hydralauncher.gg)
