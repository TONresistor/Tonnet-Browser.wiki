# Architecture

## Overview

Tonnet Browser is an Electron application that orchestrates four Go binaries to provide decentralized browsing, wallet, and storage functionality over the TON Network.

```mermaid
graph LR
    A[Electron UI] -->|HTTP| B[tonutils-proxy]
    A -->|WebSocket| C[tonutils-bridge]
    A -->|HTTP API| D[tonutils-storage]
    B -->|ADNL/RLDP| E[TON Network]
    C -->|ADNL| E
    D -->|ADNL| E
    B -.->|optional| F[adnl-tunnel]
    F -->|multi-hop| E
```

## Components

### Electron UI

React 19 + TypeScript frontend with Tailwind CSS v4 and Zustand state management. Handles tabs, navigation, bookmarks, history, wallet UI, and settings. Communicates with native binaries via HTTP, WebSocket, and CLI.

### tonutils-proxy

HTTP proxy listening on `127.0.0.1:<proxyPort>` (default 8080). Resolves `.ton` domains via TON DNS, fetches content over RLDP/ADNL. In anonymous mode, routes traffic through adnl-tunnel for multi-hop garlic routing.

### tonutils-bridge

WebSocket JSON-RPC bridge on `127.0.0.1:<wsPort>` (default 8081). Connects directly to the TON blockchain via liteservers. Provides namespaces: `lite` (blockchain queries), `wallet` (seqno sync), `subscribe` (real-time balance/tx), `dns` (domain resolution), plus 9 optional namespaces.

### tonutils-storage

TON Storage daemon with HTTP API on `127.0.0.1:<storagePort>` (default 5555). Manages bag downloads, seeding, and file browsing over the TON P2P network. Ephemeral Basic Auth credentials per session.

### adnl-tunnel

Optional multi-hop tunnel relay. When anonymous mode is enabled, the proxy routes all ADNL traffic through a 2-section encrypted circuit discovered via TON DHT. Provides garlic routing for censorship resistance and IP privacy.

## Security Model

- **Process isolation**: all renderers run sandboxed with `contextIsolation: true`, `nodeIntegration: false`
- **IPC hardening**: origin verification on all privileged handlers, rate limiting, channel segregation
- **SSRF protection**: loopback blocking, scheme allowlist, path traversal guards
- **DNS leak prevention**: host resolver locked to proxy, DNS prefetch disabled
- **Anti-fingerprinting**: generic UA, Accept-Language normalization, Client Hints stripping, ETag removal
- **Per-domain isolation**: separate Electron session per domain, cookie auto-delete, referrer stripping
- **Encrypted storage**: history and wallet keys encrypted via OS keychain (safeStorage)
