# Settings

Access settings via the gear icon or navigate to `ton://settings`.

## General

| Setting | Description |
|---------|-------------|
| Homepage | Choose between Start Page or TON Storage |
| Restore tabs | Reopen previous tabs on startup |
| Anonymous mode | Route all traffic through multi-hop garlic routing |
| Auto-connect | Connect to TON Network automatically on launch |
| Language | 10 languages: EN, RU, ZH, ES, ID, TH, DE, FR, PT, KO |
| Clear on exit | Wipe all browsing data when closing the browser |

## Network

| Setting | Description |
|---------|-------------|
| Proxy port | HTTP proxy port (default 8080, range 1024-65535) |
| Storage port | TON Storage API port (default 5555, range 1024-65535) |
| Connection timeout | Proxy startup timeout (default 30s, range 5-120s) |
| Sync interval | DHT sync check interval (default 3000ms, range 500-60000ms) |

## Storage

| Setting | Description |
|---------|-------------|
| Download path | Directory for downloaded bags |
| Update interval | Polling interval for bag status (default 2000ms, range 500-30000ms) |

## Appearance

| Setting | Description |
|---------|-------------|
| Themes | 2 built-in (Resistance Dog, Utya Duck) + custom theme editor |
| Zoom | Default zoom level with configurable min/max bounds |
| Bookmarks bar | Show/hide the bookmarks toolbar |
| Status bar | Show/hide the bottom status bar |
| Tab orientation | Horizontal (top) or vertical (sidebar) |

## Privacy

| Setting | Description |
|---------|-------------|
| Clear browsing data | Clear cache, cookies, local storage on demand |
| Clear on exit | Auto-wipe all data when closing the browser |
| Disable cache | Force `Cache-Control: no-cache` on all requests |
| First-party isolation | Separate Electron session per domain |
| Cookie auto-delete | Remove cookies after configurable inactivity period (default 30 min) |

## Content Filtering

| Setting | Description |
|---------|-------------|
| Block ads | Advertisement resources and banners |
| Block trackers | Tracking scripts, analytics, pixels |
| Block miners | Cryptocurrency mining scripts |
| Block malware | Malicious scripts and executables |
| Block annoyances | Intrusive overlays and popups |
| Whitelist | Per-domain bypass list |

## History

| Setting | Description |
|---------|-------------|
| History mode | Live (RAM only, cleared on exit) or Persistent (encrypted on disk via OS keychain) |
| Maximum entries | Limit stored history entries (default 1000) |

## Wallet

| Setting | Description |
|---------|-------------|
| Payment mode | Off / Manual / Auto for HTTP 402 micropayments |
| Spending limits | Per request, per day, per site per month |
| Per-site policies | Override payment mode and limits per domain |
| Auto-lock | Lock wallet after idle timeout (default 5 min) |

## Bridge

| Setting | Description |
|---------|-------------|
| Default policy | Ask or Deny for bridge RPC requests |
| Namespaces | Enable/disable optional bridge namespaces (adnl, overlay, dht, jetton, nft, sbt, payment, network) |
| Permissions | Per-domain grant management (deny/session/always) |

## Shortcuts

Keyboard shortcuts reference. See also `Ctrl/Cmd+T` (new tab), `Ctrl/Cmd+W` (close tab), `Ctrl/Cmd+L` (focus URL bar), `F12` (DevTools).

## Advanced

| Setting | Description |
|---------|-------------|
| Proxy verbosity | Silent, Errors only, Normal, Verbose |
| Storage verbosity | Silent, Errors only, Normal, Verbose |
| Sync test domain | Domain used for connectivity check (default `tonnet-sync-check.ton`) |
| Reset settings | Restore all settings to defaults |
