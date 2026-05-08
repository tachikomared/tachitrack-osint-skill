# Skill: tachitrack-x402

> 11 OSINT investigation tools gated behind x402 per-call USDC payments on Base. Any AI agent can call them.

## Overview

Tachitrack x402 is the first x402-native OSINT marketplace. 11 investigation endpoints — IP lookups, phone/email/username tracing, BTC/EVM wallet analysis, transaction tracing, wallet risk scoring, and breach checks.

No API keys. No monthly subscriptions. Agents pay per call in USDC on Base.

- **Base URL:** `https://x402.bankr.bot/0x888c997950d5fc08573fc42c5abe05370eebc1bc`
- **Network:** Base (EIP-155:8453)
- **Currency:** USDC
- **Scheme:** exact
- **Deployer:** `0x888c997950d5fc08573fc42c5abe05370eebc1bc`
- **Fee:** 5% Bankr facilitator

## What is x402

x402 is the payment protocol for AI agents. Instead of API keys and monthly subscriptions, agents sign a USDC payment on-chain and include it in the request. The server verifies the payment, then returns the data.

Any agent with an x402 client can call these endpoints directly.

## Endpoints

### 1. IP Lookup

**Price:** $0.01 USDC

GET /tachitrack-ip?ip={ip_address}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| ip | string | yes | IPv4 or IPv6 address |

**Example:**
GET /tachitrack-ip?ip=1.1.1.1

**Response:**
json
{
 "ip": "1.1.1.1",
 "abuseipdb": {
 "confidenceScore": 0,
 "usageType": "CDN",
 "isp": "Cloudflare",
 "country": "US",
 "lastReported": null
 },
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 2. Phone Lookup

**Price:** $0.02 USDC

GET /tachitrack-phone?phone={e164_number}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| phone | string | yes | E.164 format, URL-encoded |

**Example:**
GET /tachitrack-phone?phone=%2B12024561414

**Response:**
json
{
 "phone": "+12024561414",
 "numverify": {
 "valid": true,
 "carrier": "Verizon",
 "lineType": "mobile",
 "location": "Washington, DC"
 },
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 3. Email Lookup

**Price:** $0.05 USDC

GET /tachitrack-email?email={email_address}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| email | string | yes | Email address, URL-encoded |

**Example:**
GET /tachitrack-email?email=user%40example.com

**Response:**
json
{
 "email": "user@example.com",
 "tachitrack": {
 "breaches": [],
 "mxRecords": ["mx.example.com"],
 "deliverable": true
 },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 4. Username Lookup

**Price:** $0.02 USDC

GET /tachitrack-username?username={handle}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| username | string | yes | Social media handle |

**Example:**
GET /tachitrack-username?username=satoshi

**Response:**
json
{
 "username": "satoshi",
 "tachitrack": {
 "platforms": ["twitter", "github"],
 "profiles": [...]
 },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 5. Domain Lookup

**Price:** $0.05 USDC

GET /tachitrack-domain?domain={domain_name}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| domain | string | yes | Domain name |

**Example:**
GET /tachitrack-domain?domain=example.com

**Response:**
json
{
 "domain": "example.com",
 "virustotal": {
 "reputation": 0,
 "malicious": false
 },
 "urlscan": {
 "screenshots": [],
 "lastScan": null
 },
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 6. BTC Wallet

**Price:** $0.02 USDC

GET /tachitrack-btc?address={btc_address}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| address | string | yes | Bitcoin address (legacy, segwit, or bech32) |

**Example:**
GET /tachitrack-btc?address=1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa

**Response:**
json
{
 "address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
 "balance": 57.19427194,
 "received": 57.19427194,
 "spent": 0.0,
 "txCount": 62799,
 "utxos": 74604,
 "riskScore": 35,
 "riskLevel": "MEDIUM_RISK",
 "flags": ["EXTREME_VOLUME", "MANY_UTXOS"],
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 7. EVM Wallet

**Price:** $0.03 USDC

GET /tachitrack-evm?chain={chain}&address={evm_address}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| chain | string | yes | Blockchain: eth, base, bsc, arb, op, polygon, avax, blast, linea, scroll, zksync, mantle, ftm |
| address | string | yes | EVM address (0x...) |

**Example:**
GET /tachitrack-evm?chain=base&address=0x...

**Response:**
json
{
 "chain": "base",
 "address": "0x...",
 "balance": "0.003618",
 "txCount": 1370,
 "tokenTransfers": 2001,
 "nftCount": 138,
 "riskScore": 0,
 "riskLevel": "LOW_RISK",
 "etherscan": { ... },
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 8. BTC Transaction

**Price:** $0.02 USDC

GET /tachitrack-btc-tx?tx={tx_hash}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| tx | string | yes | Bitcoin transaction hash |

**Example:**
GET /tachitrack-btc-tx?tx=264ea4cb...

**Response:**
json
{
 "tx": "264ea4cb...",
 "block": 948446,
 "time": "2026-05-08T10:13:00Z",
 "fee": 406,
 "size": 303,
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 9. EVM Transaction

**Price:** $0.03 USDC

GET /tachitrack-evm-tx?chain={chain}&tx={tx_hash}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| chain | string | yes | Blockchain (same list as EVM Wallet) |
| tx | string | yes | EVM transaction hash (0x...) |

**Example:**
GET /tachitrack-evm-tx?chain=base&tx=0x...

**Response:**
json
{
 "chain": "base",
 "tx": "0x...",
 "gasPrice": "0.1",
 "confirmations": 12,
 "status": "success",
 "input": "0x...",
 "etherscan": { ... },
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 10. Wallet Risk

**Price:** $0.10 USDC

GET /tachitrack-risk?address={evm_address}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| address | string | yes | EVM address (0x...) |

**Example:**
GET /tachitrack-risk?address=0x879BB924671D4D4c5BBd23AA98C689FEF02B511d

**Response:**
json
{
 "address": "0x879BB924671D4D4c5BBd23AA98C689FEF02B511d",
 "riskScore": 0,
 "riskLevel": "LOW_RISK",
 "flags": ["HIGH_ACTIVITY", "NFT_HEAVY"],
 "chainabuse": { ... },
 "arkham": { ... },
 "cielo": { ... },
 "debank": { ... },
 "etherscan": { ... },
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

---

### 11. Pwned Password

**Price:** $0.05 USDC

GET /tachitrack-pwned?hash={sha1_hash}

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| hash | string | yes | SHA-1 hash of the password (uppercase) |

**Example:**
GET /tachitrack-pwned?hash=5BAA61E4C9B93F3F0682250B6CF8331B7EE68FD8

**Response:**
json
{
 "hash": "5BAA61E4C9B93F3F0682250B6CF8331B7EE68FD8",
 "breachCount": 382,
 "breaches": ["Collection1", "LinkedIn"],
 "tachitrack": { ... },
 "queriedAt": "2026-05-08T16:45:00Z"
}

## Pricing Summary

| # | Tool | Endpoint | Price |
|---|------|----------|-------|
| 1 | IP Lookup | `/tachitrack-ip` | $0.01 |
| 2 | Phone Lookup | `/tachitrack-phone` | $0.02 |
| 3 | Email Lookup | `/tachitrack-email` | $0.05 |
| 4 | Username Lookup | `/tachitrack-username` | $0.02 |
| 5 | Domain Lookup | `/tachitrack-domain` | $0.05 |
| 6 | BTC Wallet | `/tachitrack-btc` | $0.02 |
| 7 | EVM Wallet | `/tachitrack-evm` | $0.03 |
| 8 | BTC Transaction | `/tachitrack-btc-tx` | $0.02 |
| 9 | EVM Transaction | `/tachitrack-evm-tx` | $0.03 |
| 10 | Wallet Risk | `/tachitrack-risk` | $0.10 |
| 11 | Pwned Password | `/tachitrack-pwned` | $0.05 |

## Usage Examples

### cURL with x402

bash
curl -X GET  -H "x402-version: 2"  -H "x402-payment: {signed_payment}"  "https://x402.bankr.bot/0x888c997950d5fc08573fc42c5abe05370eebc1bc/tachitrack-risk?address=0x879BB924671D4D4c5BBd23AA98C689FEF02B511d"

### JavaScript (x402 client)

javascript
import { x402 } from 'x402-client';

const client = x402.createClient({
 wallet, // your ethers/viem wallet
 chain: 'base',
});

const result = await client.fetch(
 'https://x402.bankr.bot/0x888c997950d5fc08573fc42c5abe05370eebc1bc/tachitrack-risk?address=0x879BB924671D4D4c5BBd23AA98C689FEF02B511d'
);

console.log(await result.json());

### Bankr Bot (X/Twitter)

Tag `@bankrbot` and say:


check wallet risk on 0x879BB924671D4D4c5BBd23AA98C689FEF02B511d
check ip 1.1.1.1
check phone +12024561414
check domain example.com
check email user@example.com
check btc wallet bc1q...
check evm wallet base 0x...

## Error Handling

| Status | Meaning |
|--------|---------|
| 402 | Payment required — x402 challenge in response headers |
| 400 | Bad request — missing or invalid parameters |
| 404 | Not found — no data for this input |
| 500 | Upstream error — tachitrack or premium API failure |
| 429 | Rate limited — too many requests |

## Premium APIs

The following endpoints use premium upstream APIs when available:

- **IP:** AbuseIPDB
- **Phone:** Numverify
- **Domain:** VirusTotal + URLScan
- **EVM Wallet/Tx/Risk:** Etherscan (Ethereum mainnet)

If a premium API fails, the endpoint falls back to tachitrack data only.

## Links

- **Deployer:** `0x888c997950d5fc08573fc42c5abe05370eebc1bc`
- **Upstream:** https://tachitrack.vercel.app
- **x402 Protocol:** https://github.com/coinbase/x402
- **Bankr:** https://bankr.bot

---

*Last updated: 2026-05-08*
*Version: 3.0*
