# Tonnet Browser

**Browse the TON Network, privately.**

[![Release](https://img.shields.io/github/v/release/TONresistor/Tonnet-Browser?style=flat-square&color=0088CC)](https://github.com/TONresistor/Tonnet-Browser/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](https://github.com/TONresistor/Tonnet-Browser/blob/main/LICENSE)

---

Tonnet Browser is a native desktop browser built for the TON Network. It resolves `.ton`, `.t.me` and `.adnl` domains through decentralized TON DNS and delivers content over RLDP directly from the network. All traffic goes through ADNL, either peer-to-peer or via multi-hop tunnels.

A WebSocket bridge connects directly to the TON blockchain, removing any dependency on centralized APIs. Anti-fingerprinting, per-domain isolation, and built-in TON Storage are included out of the box. No telemetry, no tracking, fully open source.

We believe the internet should be free, uncensored, and owned by its users. The TON Network makes decentralized infrastructure possible. Tonnet Browser makes it accessible.

> **New here?** Start with the [Installation](Installation) guide.

---

## Getting Started

- **[Installation](Installation)** - Download and install on Windows, macOS, or Linux
- **[Settings](Settings)** - Configure privacy, network, wallet, appearance, and more

---

## Reference

- **[Internal Pages](Internal-Pages)** - All `ton://` routes: start, storage, settings, history, bookmarks, wallet, DNS
- **[Settings](Settings)** - Full settings reference by category
- **[HTTP 402 Payments](HTTP-402-Payments)** - x402 micropayment protocol, spending limits, payment flow
- **[Bridge API](Bridge-API)** - WebSocket JSON-RPC namespaces, permissions, dApp integration
- **[Wallet](Wallet)** - Key storage, encryption, auto-lock, send/receive, mnemonic management
- **[ADNL Tunnel](ADNL-Tunnel)** - Garlic routing, relay discovery, direct vs anonymous mode
- **[Architecture](Architecture)** - How the proxy, bridge, storage daemon, and ADNL tunnel connect

---

## Development

- **[Building from Source](Building)** - Clone, build Go binaries, run in dev mode
- **[Architecture](Architecture)** - Component overview, security model, Mermaid diagram

---

## Community

- **Website**: [tonnet.resistance.dog](https://tonnet.resistance.dog)
- **Community**: [@ResistanceForum](https://t.me/ResistanceForum)
- **Channel**: [@ResistanceTools](https://t.me/ResistanceTools)
- **Issues**: [Report bugs or request features](https://github.com/TONresistor/Tonnet-Browser/issues)

---

## Philosophy

Tonnet Browser exists because access to information should not depend on centralized gatekeepers. The TON Network provides the infrastructure for a censorship-resistant, decentralized web. Tonnet is the window into that network.

No third-party proxies. No centralized APIs. No data collection. Every connection is direct, every session is isolated, every piece of traffic is yours alone.

Built by [Digital Resistance](https://tonnet.resistance.dog). Open source, MIT licensed.
