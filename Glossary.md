# Glossary

Technical terms used throughout the Tonnet Browser wiki, in alphabetical order.

## ADNL
Abstract Datagram Network Layer. TON's low-level peer-to-peer protocol, running over UDP. Every node on the network is addressed by a 32-byte ADNL public key. The browser speaks ADNL via `tonutils-proxy` to resolve domains and fetch content.

## BoC
Bag of Cells. TON's binary serialization format for any on-chain data (messages, contract state, transactions). Wallet payloads are BoC before broadcast.

## Bridge
In Tonnet, the WebSocket JSON-RPC server (`tonutils-bridge`) that connects the browser to the TON blockchain. Exposes namespaces (`lite`, `wallet`, `subscribe`, `dns`, etc.) for dApps and the browser's internal wallet. See [Bridge API](Bridge-API).

## Circuit
In anonymous mode, the chain of ADNL relays your traffic passes through. Tonnet uses 2 relay sections = 3-hop path (you → relay1 → relay2 → destination).

## DHT
Distributed Hash Table. TON's decentralized key-value store used to discover peers (ADNL addresses → IP) and resolve `.ton` domains. Tonnet queries the DHT to find tunnel relays in anonymous mode.

## Garlic routing
Multi-hop encrypted routing where each hop unwraps one layer of encryption to reveal the next hop, but cannot see source or destination. Similar to Tor's onion routing. Used by Tonnet's [ADNL Tunnel](ADNL-Tunnel) in anonymous mode.

## Jetton
TON's fungible token standard (analogous to ERC-20 on Ethereum). The `jetton` bridge namespace exposes read APIs for jetton wallets and metadata.

## Liteserver
A TON network node that serves blockchain queries (`runGetMethod`, `getAccountState`, `sendMessage`, etc.) over ADNL. The bridge connects to liteservers to answer blockchain requests.

## Mnemonic
The 24-word BIP39-style seed phrase from which the wallet's Ed25519 keypair is derived. Stored encrypted via OS keychain. See [Wallet](Wallet).

## NFT
Non-Fungible Token. TON's NFT standard (TEP-62). The `nft` bridge namespace exposes read APIs for NFT items and collections.

## RLDP
Reliable Large Datagram Protocol. TON's application-layer protocol on top of ADNL, used for transferring arbitrary-sized payloads (HTML pages, JSON, files) between peers. `.ton` sites are served over RLDP.

## SBT
Soul-Bound Token. Non-transferable NFTs on TON. Exposed via the `sbt` bridge namespace.

## Seqno
Sequence number. Monotonically increasing counter per wallet contract used to prevent replay attacks. Every transaction increments the seqno. See [Wallet → Send Flow](Wallet#send-flow).

## SENC marker
4-byte ASCII prefix (`SENC`) prepended to encrypted wallet and history files by Tonnet's `SafeStorageWrapper`. Allows the read path to detect encrypted vs legacy plaintext format.

## TON DNS
TON Network's domain name service. Maps human-readable names (`foundation.ton`) to ADNL addresses. Queries are resolved via liteserver RPC, not DNS-over-UDP. `.t.me` and `.adnl` are also TON-native formats.

## Tonsite
A website served over the TON Network via RLDP. Resolved via TON DNS, hosted by the domain owner's ADNL node (or storage bag). No clearnet involved.

## Tunnel
The multi-hop encrypted path used in anonymous mode. Built via `adnl-tunnel`, discovered via TON DHT. See [ADNL Tunnel](ADNL-Tunnel).

## W5 / v5r1
Wallet contract version 5, revision 1. The current standard TON wallet contract used by Tonnet. Supports batched transfers, subscriptions, and extension plugins.

## x402
An HTTP 402 micropayment protocol for TON. Servers respond with `402 Payment Required` + a JSON payload describing the payment; the browser signs and retries with an `X-PAYMENT` header. See [HTTP 402 Payments](HTTP-402-Payments).

## .adnl
TON-native domain suffix. `<base32-encoded-adnl-address>.adnl` resolves directly to the node, bypassing TON DNS. Used internally as the routing target after any `.ton` / `.t.me` / `.eth` / `.sol` resolution.

## .bag
Storage bag domain. A bag is a collection of files distributed via TON Storage. `<bag-id>.bag` resolves to the bag's content.

## .ton / .t.me / .eth / .sol
Domain suffixes Tonnet resolves:
- `.ton` — TON DNS native
- `.t.me` — Telegram Wallet alias format
- `.eth` — Ethereum Name Service (ENS), requires `resolveEth` enabled in Settings
- `.sol` — Solana Name Service (SNS), requires `resolveSol` enabled in Settings
