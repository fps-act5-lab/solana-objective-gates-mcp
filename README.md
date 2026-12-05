# Solana Objective Market & Structure Gates (MCP & REST)
[![Solana Objective Market & Structure Gates MCP connector](https://glama.ai/mcp/connectors/io.github.fps-act5-lab/solana-objective-gates/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.fps-act5-lab/solana-objective-gates)

Free, zero-auth, read-only **Streamable HTTP MCP (`2025-06-18`)** server and **REST JSON Telemetry API** for objective Solana SPL / Token-2022 structural risk checks, DEX liquidity and flow anomaly detection, and cross-exchange market timing context.

- **Human-Readable Docs**: https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/docs
- **Remote MCP Endpoint**: `https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/mcp`
- **MCP Discovery Metadata**: https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/.well-known/mcp.json
- **OpenAPI 3.1 Spec**: https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/openapi.json
- **llms.txt**: https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/llms.txt

> **Disclaimer (As-Is)**: As-Is objective market & on-chain structure telemetry only. Not investment, financial, or trading advice; contains no buy/sell recommendation.
>
> **Privacy (Zero PII)**: Zero PII collected. No personal names, emails, or raw IP addresses are stored.

---

## Why This Server?

- **Full 5-Gate Report, 100% Free & Unlimited**: No API key, no signup, no daily quota, and no truncated preview tier.
- **Dynamic DEX Order-Flow Anomaly Detection (Gate 3)**: Computes 5m/1h buy-sell ratios, panic dumps, USD 30 micro-volume bot trade size, and 24h wash turnover alongside static Token-2022/LP/Sybil flags.
- **Machine-Readable MCP Contracts**: Every tool ships with `outputSchema`, `structuredContent`, and `readOnlyHint: true`.
- **3-Tier DEX Fallback & Honest Upstream Status**: Automatically fails over across DexScreener -> Jupiter Lite -> GeckoTerminal and marks upstream rate limits as `UPSTREAM_UNAVAILABLE` rather than mislabeling `COLLAPSED`.
- **JST Drought Timing & JPY Basis (Gate 4)**: Reports JST liquidity drought hours, Fear & Greed, global spot prices, and bitbank JPY parity basis (bps).

---

## Quick Start (Remote MCP & REST)

### Claude Code (1-Line CLI)

```bash
claude mcp add --transport http solana-objective-gates https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/mcp
```

### Cursor / Claude Desktop (`mcpServers` JSON)

Connect directly to the hosted stateless Streamable HTTP endpoint (no local install, no API key required):

```json
{
  "mcpServers": {
    "solana-objective-gates": {
      "url": "https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/mcp"
    }
  }
}
```

### Quick `curl` Handshake Check

```bash
curl -sS -X POST https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

### Python `urllib` Example (Custom `User-Agent`)

```python
import json, urllib.request

req = urllib.request.Request(
    "https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/v1/gates/composite/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263",
    headers={"User-Agent": "my-agent/1.0"},
)
with urllib.request.urlopen(req, timeout=15) as r:
    print(json.loads(r.read())["triggered_flags"])
```

---

## Sample Composite JSON Output

```json
{
  "mint": "DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263",
  "snapshot": {
    "dex_source": "dexscreener",
    "liquidity_usd": 213280.65,
    "liquidity_status": "REPORTED"
  },
  "structure": {
    "structural_risk_band": "LOW",
    "sybil_dispersion_flag": false
  },
  "flow": {
    "buy_sell_ratio_m5": 1.42,
    "micro_volume_bot_flag": false,
    "wash_turnover_flag": false
  },
  "timing": {
    "jst_hour": 19,
    "is_jst_liquidity_drought": false,
    "spot_price_source": "kraken",
    "implied_btc_usdjpy": 159.79
  },
  "triggered_flags": []
}
```

---

## Available MCP Tools (5 Read-Only Gates)

All tools return structured JSON (`structuredContent` + `outputSchema`) with `readOnlyHint: true`.

| Tool Name | Objective Gate Description |
| :--- | :--- |
| `normalize_token_snapshot` | **Gate 1**: Normalize Solana DEX + RugCheck feeds into unified SOL-denominated metrics and strict liquidity status (`REPORTED` / `BONDING_CURVE_UNREPORTED` / `COLLAPSED` / `UPSTREAM_UNAVAILABLE`). |
| `check_token_structure` | **Gate 2**: Inspect Solana SPL / Token-2022 structural flags, authority risk, LP lock %, Top10 concentration, Sybil dispersion, and liquidity collapse. |
| `detect_flow_anomaly` | **Gate 3**: Compute objective 5m / 1h order flow ratios, panic selling flags, average trade size (`$30` micro-bot threshold), and 24h turnover-to-liquidity ratio. |
| `evaluate_market_timing` | **Gate 4**: Report JST liquidity drought window, optional Solana pool age stage, Fear & Greed index, global spot prices, and bitbank JPY parity basis (bps). |
| `get_composite_gate_report` | **Gate 5**: Execute all 4 objective gates in one consolidated structured report for AI agents and research pipelines. |

---

## Live REST Endpoints (Click to Test)

Example token (`BONK`: `DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263`):

- `GET` https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/v1/gates/composite/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263
- `GET` https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/v1/gates/normalize/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263
- `GET` https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/v1/gates/structure/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263
- `GET` https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/v1/gates/flow/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263
- `GET` https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/v1/gates/timing
- `GET` https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/terms
- `GET` https://fps-rebirth-act5-gates.fps-act5-lab.workers.dev/health

> **Note for Python `urllib` clients**: Pass a custom `User-Agent` header (e.g., `User-Agent: my-agent/1.0`) to avoid Cloudflare default bot filtering.

---

## 概要（日本語）

Solana トークン（SPL / Token-2022）の構造リスク、DEX 流動性・約定フロー異常、および国内外市場タイミング（JST 流動性枯渇時間帯・Fear & Greed・JPY乖離）を、認証不要・完全無料で返す読み取り専用リモート MCP サーバー ＆ REST API です。

- 本サービスは現状有姿（As-Is）の客観的テレメトリ計算のみを提供し、売買推奨・投資助言は一切行いません。
- 氏名・メールアドレス・生IPアドレス等の個人情報は一切保存しません。
