# ADNL Tunnel

Anonymous mode routes all ADNL traffic through a multi-hop encrypted tunnel using TON DHT for relay discovery. The tunnel is managed by `tonutils-proxy` with the `adnl-tunnel` component handling circuit construction and re-routing.

## Enabling Anonymous Mode

Toggle in Settings > General > Anonymous mode. Changing this setting triggers a full proxy restart (no hot-reload).

## Direct vs Anonymous Mode

| Aspect | Direct | Anonymous |
|--------|--------|-----------|
| Tunnel sections | 0 | 2 |
| Hop count | 0 (direct to destination) | 3 (you, relay1, relay2, destination) |
| Startup time | Near-instant | ~10-15 seconds (DHT + circuit build) |
| IP privacy | Exit node sees source IP | Source IP hidden behind relay chain |
| Status bar | "Connected" | "Garlic Routing (3-hop)" |

`BlockHTTP: true` is enforced in both modes. Cleartext HTTP is always blocked.

## How It Works

### Relay Discovery

With `NodesPoolConfigPath` left empty, relay nodes are discovered automatically via the TON DHT. No static pool file is needed. The proxy builds a 2-section circuit, creating a 3-hop path through the network.

### Tunnel Route

The proxy emits the circuit route on stdout:

```
route="we -> KEY1 -> KEY2 -> KEY1 -> we"
```

The browser parses this and extracts relay keys. When at least 2 relays are active, the status bar shows "Garlic Routing (3-hop)".

### Circuit Management

The `adnl-tunnel` binary handles circuit construction and maintenance internally. When a circuit stalls, it re-routes autonomously. The Electron process does not manage the tunnel directly, it only reads status from proxy stdout.

## Startup Sequence

| Step | Status bar message | Proxy log trigger |
|------|-------------------|-------------------|
| 0 | Starting proxy... | always |
| 1 | Fetching TON network config... | `fetching ton network config` |
| 2 | Connecting to TON DHT... | `initializing adnl tunnel` or `initializing dht` |
| 2 | Building tunnel route... | `configuring route` |
| 3 | Tunnel connected! | `tunnel is ready` or `tunnel updated` |
| 4 | Ready! | proxy reports ready |

The proxy status transitions: `stopped` > `starting` > `syncing` > `connected`.

The WebSocket bridge starts only after the proxy is ready, to avoid DHT contention.

## Configuration

The proxy config is stored at `<userData>/proxy/config.json` (chmod 0600 on Linux/macOS).

| Field | Anonymous | Direct |
|-------|-----------|--------|
| `TunnelConfig.TunnelSectionsNum` | 2 | 0 |
| `TunnelConfig.TunnelThreads` | CPU count | CPU count |
| `TunnelConfig.NodesPoolConfigPath` | `""` (DHT auto) | `""` |
| `TunnelConfig.PaymentsEnabled` | false | false |
| `BlockHTTP` | true | true |

`ADNLKey` and `TunnelServerKey` are 32 random bytes generated once at first config creation.

## Timeouts and Retries

| Setting | Default | Range |
|---------|---------|-------|
| Connection timeout | 30s | 5-120s |
| Sync check interval | 3000ms | 500-60000ms |
| Max start retries | 3 | - |
| Retry delay | 2000ms | - |
| Force-kill timeout | 5000ms | - |

## What the Tunnel Protects

- **IP privacy**: destination sites and relays cannot see the source IP
- **Traffic analysis resistance**: multi-hop encryption prevents any single relay from seeing both source and destination
- **Censorship resistance**: traffic appears as standard ADNL, relays are discovered dynamically via DHT

## What the Tunnel Does Not Protect

- Application-layer fingerprinting (handled separately by anti-fingerprinting features)
- On-chain transaction privacy (wallet address is public on the TON blockchain)
- Compromised relay nodes colluding to correlate traffic (standard limitation of onion/garlic routing)
