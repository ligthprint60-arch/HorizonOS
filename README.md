# Horizon Web OS

A complete web-based operating system built with TypeScript, featuring:

- **Quantum Kernel** - Core system controller with process management
- **Aegis Security** - Capability-based access control system
- **Veritas FS** - Virtual filesystem with OPFS integration
- **Helios UI** - Graphics framework with Canvas2D/WebGPU compositor
- **Cygnus AI** - Local AI assistant with context awareness

## Architecture

```
Quantum Kernel (Core)
├── Process Manager (Web Workers)
├── IPC Router (Message passing)
├── Virtual Memory Objects (SharedArrayBuffer)
└── Aegis Security (Capabilities)

Veritas FS (Filesystem)
├── OPFS Driver
└── Virtual File System

Helios UI (Graphics)
├── Compositor (Canvas/WebGPU)
├── Window Manager
└── System UI (StatusBar, Launcher, LockScreen)

User-Space Services
├── Device Manager
├── Network Service
└── Cygnus AI

Horizon SDK
└── App Development Interface
```

## Getting Started

```bash
npm install
npm run dev
```

## Project Structure

- `src/core/` - System kernel and core services
- `src/fs/` - Filesystem implementation
- `src/ui/` - Graphics and user interface
- `src/services/` - System daemons
- `src/sdk/` - Developer API
- `src/apps/` - Built-in applications

## License

MIT
