# Hydra Launcher Architecture

## Overview

Hydra Launcher is a cross-platform desktop application built with Electron, following a three-layer architecture:

1. **Presentation Layer** (Renderer Process)
2. **Business Logic Layer** (Main Process)
3. **Services Layer** (Python RPC + External APIs)

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    RENDERER PROCESS                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   React UI   │  │ Redux Store  │  │    Hooks     │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
│         │                 │                  │              │
│         └─────────────────┴──────────────────┘              │
│                           │                                 │
│                    IPC Communication                        │
└───────────────────────────┼─────────────────────────────────┘
                            │
┌───────────────────────────┼─────────────────────────────────┐
│                    MAIN PROCESS                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ IPC Handlers │  │   Services   │  │   LevelDB    │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
│         │                 │                  │              │
│         └─────────────────┴──────────────────┘              │
│                           │                                 │
└───────────────────────────┼─────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼────────┐  ┌───────▼────────┐  ┌──────▼──────┐
│  Python RPC    │  │   Hydra API    │  │  External   │
│  - Torrents    │  │  - Auth        │  │  Services   │
│  - HTTP DL     │  │  - Games       │  │  - Steam    │
│  - Processing  │  │  - Cloud       │  │  - Debrid   │
└────────────────┘  └────────────────┘  └─────────────┘
```

## Application Layers

### 1. Renderer Process (Frontend)

#### Technologies
- React 18.2.0
- Redux Toolkit
- React Router
- TypeScript
- SCSS Modules

#### Structure

```
renderer/src/
├── components/        # Reusable components
│   ├── button/
│   ├── modal/
│   ├── game-card/
│   └── ...
├── pages/            # Application pages
│   ├── home/
│   ├── library/
│   ├── downloads/
│   └── settings/
├── features/         # Redux slices
│   ├── library-slice.ts
│   ├── download-slice.ts
│   └── user-details-slice.ts
├── hooks/            # Custom React hooks
└── services/         # Renderer services
```

#### Data Flow

```
User Action → Component → Redux Action → IPC Call → Main Process
                ↑                                         ↓
                └─────────── IPC Response ←───────────────┘
```

### 2. Main Process (Backend)

#### Responsibilities
- Window management
- IPC communication
- File system access
- API integration
- Download management
- Data persistence

#### Structure

```
main/
├── events/           # IPC Event Handlers
│   ├── auth/
│   ├── library/
│   ├── torrenting/
│   └── user-preferences/
├── services/         # Business services
│   ├── download/
│   ├── achievements/
│   ├── library-sync/
│   └── notifications/
├── helpers/          # Helper functions
└── level/           # Database
    └── sublevels/
```

#### Main Services

##### Download Manager
Manages game downloads via torrent or HTTP.

```typescript
class DownloadManager {
  static async startDownload(download: Download)
  static async pauseDownload(gameId: number)
  static async cancelDownload(gameId: number)
  static async startRPC(download?, seedingGames?)
}
```

##### Hydra API
Client for Hydra API communication.

```typescript
class HydraApi {
  static async setupApi()
  static async get(endpoint: string)
  static async post(endpoint: string, data: any)
}
```

##### Achievement Watcher
Monitors game achievement files.

```typescript
class AchievementWatcherManager {
  static watchGameAchievements(gameId: number)
  static stopWatchingGame(gameId: number)
}
```

### 3. Python RPC Service

#### Responsibilities
- Torrent downloads (libtorrent)
- HTTP downloads (aria2)
- Image processing
- System process listing

#### Architecture

```python
Flask API (main.py)
    ├── TorrentDownloader (libtorrent)
    ├── HttpDownloader (aria2)
    └── ProfileImageProcessor (PIL)
```

## IPC Communication

### Event Pattern

```typescript
// Main Process - Registration
registerEvent("event-name", async (src, ...args) => {
  // Logic
  return result;
});

// Renderer Process - Call
const result = await window.electron.invoke("event-name", ...args);
```

### Event Categories

1. **auth**: Authentication and session
2. **library**: Library management
3. **torrenting**: Downloads and seeding
4. **user-preferences**: User settings
5. **catalogue**: Game catalog
6. **cloud-save**: Cloud saves
7. **notifications**: Notifications

## Data Persistence

### LevelDB

Key-value database used to store:
- User preferences
- Game library
- Active downloads
- Achievements
- Data cache

#### Structure

```typescript
// Main database
db.put(key, value, { valueEncoding: 'json' })

// Sublevels (namespaces)
gamesSublevel.put(gameId, gameData)
downloadsSublevel.put(downloadId, downloadData)
achievementsSublevel.put(achievementId, achievementData)
```

#### Sublevels

- **games**: Library games
- **downloads**: Active/paused downloads
- **game-achievements**: Unlocked achievements
- **game-shop-cache**: Store data cache
- **local-notifications**: Local notifications
- **themes**: Custom themes
- **download-sources**: Download sources

## State Management

### Redux Store

```typescript
store/
├── library-slice        # Game library
├── download-slice       # Downloads
├── user-details-slice   # User data
├── toast-slice          # Toast notifications
├── game-running-slice   # Running game
└── window-slice         # Window state
```

### Update Flow

```
1. Component dispatches action
2. Reducer updates state
3. Component re-renders with new state
4. (Optional) Side effect via thunk/listener
```

## External API Integration

### Hydra API
- User authentication
- Game catalog
- Library synchronization
- Cloud saves
- Achievements

### Steam API
- Game information
- Achievements
- Play time

### Real-Debrid / TorBox
- Premium downloads
- Torrent cache
- Streaming

## Download Flow

```
1. User selects game to download
   ↓
2. Renderer sends IPC "start-game-download"
   ↓
3. Main Process validates and prepares download
   ↓
4. Starts Python RPC if needed
   ↓
5. Python RPC starts download (torrent/HTTP)
   ↓
6. Main Loop monitors progress
   ↓
7. Updates LevelDB and notifies Renderer
   ↓
8. Renderer updates UI via Redux
```

## Authentication Flow

```
1. User clicks "Login"
   ↓
2. Opens authentication window (OAuth)
   ↓
3. User authorizes in browser
   ↓
4. Callback returns token
   ↓
5. Main Process validates token
   ↓
6. Saves session in LevelDB
   ↓
7. Configures HydraApi with token
   ↓
8. Synchronizes user data
```

## Application Lifecycle

### Initialization

```typescript
// main.ts
1. Lock.acquireLock()           // Prevents multiple instances
2. Load user preferences
3. Import event handlers
4. Start Aria2
5. Configure debrid clients
6. Copy binaries (Ludusavi)
7. Connect to Hydra API
8. Synchronize data
9. Restore interrupted downloads
10. Start main loop
11. Download redistributables
```

### Main Loop

Runs every 2 seconds:
```typescript
- Check download status
- Update progress
- Monitor running games
- Synchronize achievements
- Check for updates
```

### Shutdown

```typescript
1. Pause active downloads
2. Save state to LevelDB
3. Close Python RPC
4. Release lock
5. Close windows
6. Terminate processes
```

## Security

### Implemented Protections

1. **Content Security Policy**: Restricts loaded resources
2. **Context Isolation**: Isolates Electron contexts
3. **Node Integration**: Disabled in renderer
4. **Preload Script**: Secure bridge between processes
5. **RPC Authentication**: Unique password per session
6. **Input Sanitization**: HTML/input sanitization

### Best Practices

- Never expose sensitive APIs to renderer
- Validate all IPC inputs
- Use HTTPS for external communication
- Don't store credentials in plain text
- Sanitize file paths

## Performance

### Optimizations

1. **Lazy Loading**: Components loaded on demand
2. **Virtual Lists**: Efficient rendering of large lists
3. **Memoization**: Cache expensive calculations
4. **Debouncing**: Reduces frequent calls
5. **Web Workers**: Background processing
6. **Code Splitting**: Bundle division

### Monitoring

- Electron DevTools
- Redux DevTools
- Performance API
- Structured logs

## Scalability

### Considerations

1. **Modularization**: Code organized in modules
2. **Dependency Injection**: Facilitates testing and maintenance
3. **Event-Driven**: Event-based architecture
4. **Stateless Services**: Services without shared state
5. **Database Sharding**: Sublevels for organization

## Deployment

### Build Process

```
1. TypeScript Compilation
2. Vite Build (Renderer)
3. Electron Builder
4. Code Signing
5. Package Creation
6. Upload to Release
```

### Supported Platforms

- Windows (x64)
- macOS (x64, arm64)
- Linux (x64, AppImage, deb, rpm)

## Additional Resources

- [Developer Guide](./developer-guide.md)
