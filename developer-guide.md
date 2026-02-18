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
- **Backend**: Node.js (Electron main process)
- **RPC Python**: Flask + libtorrent for downloads

### Main Technologies

- Electron 37.7.1
- React 18.2.0
- TypeScript 5.3.3
- Redux Toolkit
- Python 3.x
- libtorrent
- aria2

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
4. **Main → External API**: Via axios (Hydra API)

## Environment Setup

### Prerequisites

- Node.js >= 18.x
- Yarn >= 1.19.1
- Python 3.x
- Git

### Installation

```bash
git clone https://github.com/hydralauncher/hydra.git
cd hydra
yarn install
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` with your configuration:

```env
MAIN_VITE_API_URL=https://api.hydralauncher.gg
MAIN_VITE_AUTH_URL=https://auth.hydralauncher.gg
MAIN_VITE_WS_URL=wss://ws.hydralauncher.gg
MAIN_VITE_NIMBUS_API_URL=https://nimbus.hydralauncher.gg
RENDERER_VITE_REAL_DEBRID_REFERRAL_ID=your_id
RENDERER_VITE_TORBOX_REFERRAL_CODE=your_code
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

- **`/src/main`** - Electron main process (IPC handlers, services, LevelDB)
- **`/src/renderer`** - React UI (components, pages, Redux slices)
- **`/python_rpc`** - Python download service (Flask API, torrent/HTTP managers)

## Development

### Available Commands

```bash
yarn dev          # Development with hot reload
yarn build        # Production build
yarn typecheck    # Type checking
yarn lint         # Linting
yarn format       # Code formatting

yarn build:win    # Windows build
yarn build:mac    # macOS build
yarn build:linux  # Linux build
```

### Local Development

```bash
yarn dev
```

Electron opens automatically with hot reload enabled. Check terminal and DevTools for logs.

### IPC Events Structure

```typescript
// Main process
import { registerEvent } from "./register-event";

const myEvent = async (src, param1, param2) => {
  return result;
};

registerEvent("my-event", myEvent);

// Renderer process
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
import { gamesSublevel } from "@main/level/sublevels/games";

await db.put(levelKeys.userPreferences, data, { valueEncoding: "json" });
const data = await db.get(levelKeys.userPreferences, { valueEncoding: "json" });

await gamesSublevel.put(key, value);
```

### Python RPC

Started automatically by the main process. Available endpoints:

- `GET /status` - Current download status
- `GET /seed-status` - Seeding status
- `POST /action` - Control downloads (start, pause, cancel)
- `POST /profile-image` - Process profile images
- `GET /process-list` - List system processes

## Build and Deploy

```bash
yarn build         # Full build
yarn build:unpack  # Build without packaging
```

See `electron-builder.yml` for build configuration.

### CI/CD

- `.github/workflows/build.yml` - Automated build
- `.github/workflows/release.yml` - Release publishing
- `.github/workflows/lint.yml` - Code verification

## Testing

```bash
yarn test           # Run tests
yarn test:coverage  # Tests with coverage
```

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit: `git commit -m 'feat: add new feature'`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

### Conventions

- Follow [Conventional Commits](https://www.conventionalcommits.org/)
- Use explicit TypeScript types
- Run `yarn format` and `yarn lint` before committing

## Additional Resources

- [Developer Guide](./developer-guide.md)
- [Architecture](./architecture.md)

## Support

- GitHub Issues: [hydralauncher/hydra/issues](https://github.com/hydralauncher/hydra/issues)
- Documentation: [docs.hydralauncher.gg](https://docs.hydralauncher.gg)
