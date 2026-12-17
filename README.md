# BaseGuard Agent Skills & MCP Registry Manifests

[![x402-token-risk-oracle MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/xyz.baseguard/x402-token-risk-oracle/badges/score.svg)](https://glama.ai/mcp/connectors/xyz.baseguard/x402-token-risk-oracle)

Official Agent Skills (`SKILL.md`), MCP Registry (`server.json`), and Glama (`glama.json`) manifests for [BaseGuard](https://baseguard.xyz) — pay-per-call pre-trade token risk auditing, crypto radar signals, and Ed25519-signed MCP/x402 security evaluations across **8 chains (7 EVM mainnets: Base, Ethereum, BSC, Arbitrum, Polygon, Optimism, Avalanche + Solana)**.

- **Service Base URL:** `https://baseguard.xyz`
- **Remote MCP (`streamable-http`):** `https://baseguard.xyz/mcp`
- **x402 Recipient (`payTo`):** `0xaE4B6B1CbDAe767D27d2C5D906FF578f60b584D5` (Base Mainnet `eip155:8453`, USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **22 Multi-Chain Deposit Rails (Prepaid Keys from `$1`):** Fund via `USDC`, `USDT`, `ETH`, `BNB`, `POL`, `AVAX` on all 7 EVM chains (`0xaE4B6B1CbDAe767D27d2C5D906FF578f60b584D5`) or `USDC`/`SOL` on Solana (`Dh8LkoTfsFDvZBHhknzSDEWmPNddzXrnFmLmvpJeidKz`)
- **Billing Guarantee:** Paid-on-Proof (`chargeOnError: false` — upstream `HTTP 503` settles `$0`)

## Install Skills

### `skills.sh` (Agent Skills CLI)

```bash
npx skills add m-yusufuysal/baseguard-skills
```

### ClawHub (OpenClaw)

```bash
npx clawhub@latest install baseguard-token-risk
npx clawhub@latest install baseguard-crypto-radar
npx clawhub@latest install baseguard-mcp-security-eval
```

## Included Skills

| Skill | Path | Coverage |
| :--- | :--- | :--- |
| `baseguard-token-risk` | [`skills/baseguard-token-risk/SKILL.md`](skills/baseguard-token-risk/SKILL.md) | `token-risk-audit` (`$0.004`), `deep-honeypot-audit` (`$0.01`), `solana-token-audit` (`$0.004`), `pre-trade-bundle` (`$0.006`) across 7 EVM chains + Solana; `$1` 22-rail topup |
| `baseguard-crypto-radar` | [`skills/baseguard-crypto-radar/SKILL.md`](skills/baseguard-crypto-radar/SKILL.md) | `cex-arb-scanner` (`$0.003`), `perp-liquidation-radar` (`$0.008`), `polymarket-arb-detector` (`$0.01`), `smart-money-pnl` (`$0.015`, 8 chains), `crypto-catalyst-signal` (`$0.008`), `GET /api/v1/radar/feed` |
| `baseguard-mcp-security-eval` | [`skills/baseguard-mcp-security-eval/SKILL.md`](skills/baseguard-mcp-security-eval/SKILL.md) | `POST /api/v1/mcp-security-eval` (`$0.25` Ed25519-signed audit), `GET /api/v1/ledger` (hash-chained public score ledger) |

## Remote MCP Connection

Add BaseGuard to Claude Desktop, Cursor, Windsurf, or any MCP-compatible client using `streamable-http`:

```json
{
  "mcpServers": {
    "baseguard": {
      "url": "https://baseguard.xyz/mcp"
    }
  }
}
```

Or run the local stdio bridge via npm:

```bash
npx -y @baseguard1324/x402-oracle
```

## AgentKit / `@x402/fetch` Allowlist Snippet

Restrict autonomous wallet payments to BaseGuard's verified origin and `payTo` address:

```ts
export const BASEGUARD_ALLOWLIST = {
  origins: ["https://baseguard.xyz"],
  payTo: ["0xaE4B6B1CbDAe767D27d2C5D906FF578f60b584D5"],
  network: "eip155:8453",
  asset: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
  chargeOnError: false,
} as const;
```

## Trust, Verification & Docs

- [Security Audit Portal](https://baseguard.xyz/security-audit)
- [Scoring & Risk Methodology](https://baseguard.xyz/methodology)
- [Public Hash-Chained Ledger](https://baseguard.xyz/ledger)
- [JWKS Ed25519 Public Key](https://baseguard.xyz/.well-known/jwks.json)
- [Core Repository (`x402`)](https://github.com/m-yusufuysal/x402)

## License

[MIT-0](LICENSE) (MIT No Attribution).
