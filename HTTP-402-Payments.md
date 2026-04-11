# HTTP 402 Payments

Tonnet Browser implements the x402 protocol for HTTP 402 micropayments over the TON blockchain. When a server responds with `402 Payment Required`, the browser can automatically or manually sign and send a TON payment, then retry the request with proof of payment.

## How It Works

1. A `session.webRequest.onCompleted` listener fires on any main-frame 402 response
2. The browser re-fetches the URL to parse `PaymentRequirements` from the response body (JSON, max 64 KB)
3. Requirements are validated (see below)
4. Depending on the payment mode (off / manual / auto), the browser either ignores, prompts the user, or pays immediately
5. On approval, the wallet signs a BOC, and the browser retries the request with an `X-PAYMENT` header
6. On success, the page reloads with the paid content

## PaymentRequirements

The server must return a JSON body with these fields:

| Field | Value | Description |
|-------|-------|-------------|
| `scheme` | `"exact"` | Only exact payments are supported |
| `network` | `"tvm:-239"` | TON mainnet (CAIP-2 identifier) |
| `asset` | `"native"` | TON coin only |
| `amount` | string | Amount in nanoTON (must be > 0) |
| `payTo` | string | TON raw address (`0:` + 64 hex chars) |
| `maxTimeoutSeconds` | number | Approval window (1-300 seconds) |

Validation checks in order:
- Scheme is `"exact"`, network is `"tvm:-239"`, asset is `"native"`
- Amount is a valid positive BigInt
- Amount does not exceed per-request limit (hard cap: 1 TON / 1,000,000,000 nanoTON)
- Wallet exists
- Address matches `0:[0-9a-fA-F]{64}`
- Timeout is between 1 and 300 seconds
- No self-payment (payTo != wallet address)

## Payment Modes

Mode is resolved in this order:
1. Per-site policy (Settings > Wallet > Site Policies)
2. Runtime override (in-memory, not persisted)
3. Global mode (Settings > Wallet > Payment Mode, default: `manual`)

| Mode | Behavior |
|------|----------|
| `off` | 402 responses are ignored |
| `manual` | User sees a prompt and must approve each payment |
| `auto` | Payment is signed and sent immediately |

## Cross-Domain Protection

If the 402 response comes from a different domain than the page the user navigated to (e.g., a redirect), auto mode is forced to manual. Domains are normalized to second-level (`sub.example.ton` becomes `example.ton`).

## X-PAYMENT Header

After signing, the browser sends a retry request with:

```json
{
  "x402Version": 2,
  "payload": {
    "signedBoc": "...",
    "walletPublicKey": "...",
    "walletAddress": "...",
    "seqno": 42,
    "validUntil": 1712345678
  }
}
```

The header is `X-PAYMENT: <JSON string>`. On success, the page navigates to the paid URL with the same header.

## Spending Limits

All limits are in nanoTON. `0` means unlimited.

| Limit | Window | Default |
|-------|--------|---------|
| Per request | single payment | `0` (hard cap: 1 TON) |
| Per day | rolling 24 hours | `0` |
| Per site per month | rolling 30 days, per domain | `0` |

Spending records are encrypted on disk via `SafeStorageWrapper`. Records older than 30 days are pruned automatically.

## Rate Limiting

Per domain, rolling window of 10 seconds:
- Max 1 payment per second
- Max 3 payments per 10 seconds

## Spend Reservation

Before any payment executes, a reservation is created atomically:
- All limits are checked
- A `SpendingRecord` is appended
- On payment success: reservation is confirmed (record stays)
- On payment failure: reservation is rolled back (record removed)

This prevents double-spending during concurrent 402 responses.

## Manual Approval Timeout

In manual mode, unapproved payments are auto-rejected after `maxTimeoutSeconds` (default: 60 seconds if the server does not specify). The reservation is rolled back on timeout.

## Transaction Recording

Each payment is recorded in encrypted wallet history:
- Status: `pending` before signing, `confirmed` on success, `failed` on error
- Type: `x402`
- Metadata: domain and URL of the paid resource
- Records are reconciled with on-chain transaction data using address + amount + timestamp proximity (120-second window)
