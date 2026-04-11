# Usage

## Connect to the TON Network

1. Launch Tonnet Browser
2. Click **"Connect to TON Network"**
3. Wait for sync to complete (status bar shows "Connected to TON Network")
4. Enter a `.ton` address in the URL bar (e.g., `foundation.ton`)
5. Browse the decentralized web

If **Auto-connect** is enabled in settings, the browser connects automatically on launch.

## Browsing

- Type a `.ton`, `.t.me`, or `.adnl` address in the URL bar
- Bare input without a dot automatically appends `.ton` (e.g., `example` becomes `example.ton`)
- The lock icon indicates a secure `tonsite://` connection
- Use the star icon in the address bar to bookmark the current page

## TON Storage

1. Navigate to `ton://storage` or click the Storage icon
2. Click **"Add Bag"**
3. Paste a 64-character hex bag ID
4. Monitor download progress in real-time
5. Browse bag contents via the file browser

You can also access TON Storage bags directly from the URL bar using the `.bag` format.

## Wallet

1. Open the wallet panel from the sidebar
2. Create a new wallet or import an existing 24-word mnemonic
3. Send and receive TON
4. HTTP 402 micropayments are handled automatically (configurable: off/manual/auto)

## Anonymous Mode (Garlic Routing)

Enable **Anonymous mode** in General settings to route all ADNL traffic through multi-hop encrypted tunnels. The status bar shows "Garlic Routing (3-hop)" when active.

## DNS Lookup

Navigate to `ton://dns` to resolve `.ton` domains. The lookup returns:

- Wallet address
- Site ADNL address
- Storage presence
- NFT address and collection
- Owner and expiry date
- Text records

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd+T` | New tab |
| `Ctrl/Cmd+W` | Close tab |
| `Ctrl/Cmd+Shift+T` | Reopen last closed tab |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous tab |
| `Ctrl/Cmd+1-9` | Go to tab by number |
| `Ctrl/Cmd+H` | Open history |
| `Ctrl/Cmd+L` | Focus address bar |
| `Ctrl/Cmd+R` / `F5` | Reload |
| `Alt+Left` / `Alt+Right` | Back / Forward |
| `Escape` | Stop loading |
| `Ctrl/Cmd++` / `Ctrl/Cmd+-` / `Ctrl/Cmd+0` | Zoom in / out / reset |
| `F12` | Toggle DevTools |
