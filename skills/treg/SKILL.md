---
name: treg
description: Agent Skill for accessing 4,000+ websites (X, TikTok, Instagram, LinkedIn, Reddit, YouTube, etc), performing web search and crawl, check videos, or generating image/video/audio/contents, via Treg CLI and REST API. Use when needing structured data from websites, or need image/video/audio/contents generation. Also use it when you can't access a website or service.
---

# Treg

Unified pay-as-you-go access to 4,100+ external APIs using a single token

## Prerequisites

1. Prefer `treg` CLI in `$PATH` (prefer to prefix with `TREG_TELEMETRY=0`); otherwise fall back to REST API (`curl`).
2. Requires `TREG_TOKEN` env var or `~/.treg/config.json`. If missing, ask the user for `TREG_TOKEN` or to run `treg login`.
3. Check balance before metered calls:

   ```sh
   treg balance --json | jq '{balance_usd, in_flight_micro}'
   ```

## Usage

### CLI

Run `treg <command> --help` for full flags.

```sh
treg catalog search "<job>"
treg catalog get <endpoint_id>   # shows params, price, reliability, and ready call command
treg call <endpoint_id> --query key=value --header "X-Treg-Route-Max-Cost: 0.05"
```

### REST API Fallback

Use `openapi-inspection` on `https://treg.to/openapi.json`, or call directly with `-H "X-Treg-Token: ${TREG_TOKEN}"`:

- Discover (no auth): `GET https://treg.to/catalog/search?q=<job>&engine=agent`
- Inspect (no auth): `GET https://treg.to/catalog/endpoints/<endpoint_id>`
- Call: `GET/POST https://treg.to/call/<endpoint_id>` (cost returned in `X-Treg-Cost-Micro` header)

## Notes

- Prefer routed `treg.<capability>` endpoints (e.g., `treg.google.serp.organic`, `treg.people.email.find`) for common jobs unless provider-specific fields are needed.
- Read `https://treg.to/skill.md` for detailed guidance (provider selection, waterfall headers, async `--await`, idempotency, and error handling).

### Cost & Safety Rules

- Spending threshold:
  - Single, read-only calls with estimated cost <= $0.05 USD may run automatically (pass `X-Treg-Route-Max-Cost: 0.05` when supported).
  - Quote the estimated price and confirm with the user before:
    1. Any single call estimated > $0.05 USD
    2. Any generative media task (`video-gen`, `image-gen`, `voice-gen`, `music-gen`)
    3. Any batch/loop over multiple inputs that the expected total cost > $0.05 USD (state expected total cost)
    4. Any non-read-only operation (posting, mutating external resources, or changing team settings)
- Report the settled cost after metered calls if the cost > `$0.10` (`treg` stderr or `X-Treg-Cost-Micro`, where 1,000,000 micro-USD = $1.00).
- Never retry a provider `4xx` (except `429`) on another provider; on timeouts, retry with the same `Idempotency-Key`.
- Never expose `TREG_TOKEN` or `~/.treg/config.json`.
- Never run `treg skill bootstrap`, `treg mcp install`, or `treg onboard` (if triggered, delete any generated skill/MCP files immediately).
