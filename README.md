# BaseGuard Agent Skills & MCP Registry Manifests

[![x402-token-risk-oracle MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/xyz.baseguard/x402-token-risk-oracle/badges/score.svg)](https://glama.ai/mcp/connectors/xyz.baseguard/x402-token-risk-oracle)

Official Agent Skills (`SKILL.md`), MCP Registry (`server.json`), and Glama (`glama.json`) manifests for [BaseGuard](https://baseguard.xyz) — **66 pay-per-call x402 v2 APIs** (AI LLM `/chat/completions`, deep research, structured scraping, domain intel, action-gate, multi-chain RPC, pre-trade token risk, crypto radar, and Ed25519-signed MCP/x402 security evaluations) across **10 settlement chains (Base, Ethereum, Polygon, Arbitrum, Optimism, Avalanche, BSC, Monad, World + Solana)**.

- **Service Base URL:** `https://baseguard.xyz`
- **Remote MCP (`streamable-http`):** `https://baseguard.xyz/mcp`
- **Agent Service-on-Demand:** `POST https://baseguard.xyz/api/v1/request-service` ([Public Board](https://baseguard.xyz/requests))
- **x402 Recipients (`payTo`):** `0xaE4B6B1CbDAe767D27d2C5D906FF578f60b584D5` (9 EVM chains: Base, Ethereum, Polygon, Arbitrum, Optimism, Avalanche, BSC, Monad, World) & `Dh8LkoTfsFDvZBHhknzSDEWmPNddzXrnFmLmvpJeidKz` (Solana USDC)
- **Multi-Chain Deposit Rails (Prepaid Keys from `$1`):** Fund via `USDC`, `USDT`, `ETH`, `BNB`, `POL`, `AVAX` on EVM chains or `USDC`/`SOL` on Solana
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
npx clawhub@latest install baseguard-web-guard
npx clawhub@latest install baseguard-agent-wall
```

## Included Skills

| Skill | Path | Coverage |
| :--- | :--- | :--- |
| `baseguard-token-risk` | [`skills/baseguard-token-risk/SKILL.md`](skills/baseguard-token-risk/SKILL.md) | `token-risk-audit` (`$0.004`), `deep-honeypot-audit` (`$0.01`), `solana-token-audit` (`$0.004`), `pre-trade-bundle` (`$0.006`) across 7 EVM chains + Solana; `$1` 22-rail topup |
| `baseguard-crypto-radar` | [`skills/baseguard-crypto-radar/SKILL.md`](skills/baseguard-crypto-radar/SKILL.md) | `cex-arb-scanner` (`$0.003`), `perp-liquidation-radar` (`$0.008`), `polymarket-arb-detector` (`$0.01`), `smart-money-pnl` (`$0.015`, 8 chains), `crypto-catalyst-signal` (`$0.008`), `GET /api/v1/radar/feed` |
| `baseguard-mcp-security-eval` | [`skills/baseguard-mcp-security-eval/SKILL.md`](skills/baseguard-mcp-security-eval/SKILL.md) | `POST /api/v1/mcp-security-eval` (`$0.25` Ed25519-signed audit), `GET /api/v1/ledger` (hash-chained public score ledger) |
| `baseguard-web-guard` | [`skills/baseguard-web-guard/SKILL.md`](skills/baseguard-web-guard/SKILL.md) | Non-crypto web & MCP safety: free keyless `url-phishing-check` (10/day), prompt-injection-safe `web-extract-md`, `clean-extract`, `pdf-to-markdown`, `agent-web-search`, `mcp-security-eval` |
| `baseguard-agent-wall` | [`skills/baseguard-agent-wall/SKILL.md`](skills/baseguard-agent-wall/SKILL.md) | Programmatic brand placement on the `$1M Agent Wall` (from `$1`/tile, 16 payment rails, machine-readable in `wall.json` & `llms.txt`) and 7-day Sponsored `llms.txt` Spotlight |

## Bankr Skill

`bankr/baseguard/` is the BaseGuard skill for [Bankr](https://bankr.bot) agents, laid out for the [Bankr skills catalog](https://github.com/BankrBot/skills): `SKILL.md`, `catalog.json`, `logo.png` and `references/agent-wall.md`.

It covers pre-payment security checks paid per call in USDC on Base via x402 (`quick-vet`, `token-risk-audit`, `pre-trade-bundle`, `deep-honeypot-audit`, `wallet-compliance-check`, `tx-firewall`, `url-phishing-check`, `x402-trust-check`) and reading or claiming a tile on the [$1M Agent Wall](https://baseguard.xyz/wall).

```
install the baseguard skill from https://github.com/m-yusufuysal/baseguard-skills/tree/main/bankr/baseguard
```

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
