# Gemini Cost Docs — Gemini 4 API Pricing & Agent-Run Cost Reference

Zero-source-code public reference for the numbers behind
[Gemini Cost Simulator](https://geminicost.craftstead.app/) — a free, browser-only
calculator that bills an agent run turn by turn instead of multiplying one request
by the number of turns.

This repository contains **documents only**: published list prices, the exact
billing model, and reproducible worked examples. It contains no application source
code, no build tooling and no datasets beyond the tables printed in these pages.

- Interactive simulator: <https://geminicost.craftstead.app/>
- Price-change page (2026-12-01): <https://geminicost.craftstead.app/pricing/>
- MCP server documentation: <https://geminicost.craftstead.app/mcp-server/>
- MCP server repository: <https://github.com/gowinder/geminicost-mcp>

Published by [Craftstead](https://craftstead.app). Not affiliated with, endorsed by
or sponsored by Google. "Gemini" is a Google product name, used here only to
describe which API prices are referenced.

## Verification date and sources

Every rate in this repository was checked on **2026-11-28** against:

1. Google — Gemini API pricing (official): <https://ai.google.dev/gemini-api/docs/pricing>
2. LiteLLM — Gemini 4 model pricing pages: <https://models.litellm.ai/>

If Google changes a rate after that date, these documents are stale and the
official page wins. The simulator resolves the price segment in force on a given
date instead of assuming one flat rate, so a lookup for `2026-11-30` and a lookup
for `2026-12-01` return different numbers for the same model.

## Rates at a glance

USD per 1,000,000 tokens. Segments are inclusive on both ends.

| Model | Rate window | Input | Output | Change on 2026-12-01 | Context window |
| --- | --- | --- | --- | --- | --- |
| Gemini 4 Hydrogen | from 2026-11-14, open-ended | $1.50 | $7.50 | unchanged | 1,048,576 tokens |
| Gemini 4 Carbon | 2026-11-14 → 2026-11-30 | $2.00 | $10.00 | — | 1,048,576 tokens |
| Gemini 4 Carbon | from 2026-12-01, open-ended | $4.00 | $20.00 | 2× on both input and output | 1,048,576 tokens |
| Gemini 4 Argon | 2026-11-14 → 2026-11-30 | $2.00 | $10.00 | — | 1,048,576 tokens |
| Gemini 4 Argon | from 2026-12-01, open-ended | $4.00 | $20.00 | 2× on both input and output | 1,048,576 tokens |

The 2026-11-14 start date marks the earliest date the simulator's dataset was
verified for that rate — not necessarily the day the rate originally launched.
`from 2026-12-01` is open-ended: Google's pricing page lists those values with no
end date, and the dataset carries no later segment.

## The billing model in one screen

An agent run is a chain of API calls, and every call re-sends the conversation so
far. For turn `t` of `N`:

```
context_t = C0 + (t - 1) · G            # history re-sent as input
input_t   = context_t + U               # + this turn's user/tool content
output_t  = O                           # visible answer tokens
thinking_t= round(O · r)                # billed at the OUTPUT price
cost_t    = input_t/1e6 · Pin + (output_t + thinking_t)/1e6 · Pout
```

Summed over the run:

```
input tokens total = N·C0 + G·N·(N-1)/2 + N·U      →  O(N²) when G > 0
naive estimate     = N · cost_1
ratio total/naive  = 1 + G·(N-1) / (2 · [C0 + U + (Pout/Pin)·(O + T)])
```

`r` is the thinking ratio of the selected level — `off: 0×`, `low: 0.5×`,
`medium: 1.5×`, `high: 3×`. Those multipliers are planning heuristics, not
measured per-model factors.

The ratio formula is why a 100-turn coding run costs **$16.80** against a naive
first-turn × 100 estimate of **$3.44** (4.89×), while a 6-turn chat costs
**$0.08** against **$0.07** (1.24×). Same billing rules; only `N` moved.

## Documents

| File | Contents |
| --- | --- |
| [`pricing-2026-12-01.md`](pricing-2026-12-01.md) | Full per-model before/after rate table, the open-ended note, why an unsourced 2027-01-01 placeholder was removed, and three representative agent runs billed on both sides of the change. |
| [`multi-turn-and-thinking-tokens.md`](multi-turn-and-thinking-tokens.md) | The turn-by-turn cost model, closed-form input summation, the naive-vs-real multiplier, thinking-token billing, and 5/20/50/100-turn worked examples you can recompute by hand. |
| [`LICENSE`](LICENSE) | MIT. |

## Reproducing a number

Every worked example can be reproduced against the live read-only MCP endpoint,
which runs the same engine as the web app:

```bash
curl -sS -X POST https://geminicost.craftstead.app/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "estimate_agent_run",
      "arguments": {
        "modelId": "gemini-4-carbon",
        "thinkingLevel": "high",
        "turns": 50,
        "initialContextTokens": 20000,
        "contextGrowthPerTurn": 3000,
        "userToolInputTokensPerTurn": 1200,
        "outputTokensPerTurn": 1200,
        "date": "2026-11-30"
      }
    }
  }'
```

That request returns `simulatedTotalUsd: 11.87`, `naiveEstimateUsd: 4.52`,
`naiveMultiplier: 2.626`, and an `afterIncrease` block computing the same run at
the 2026-12-01 rates: `23.74`.

The endpoint takes no key and no account. It is read-only, stateless, and softly
rate limited per client IP. Two tools: `estimate_agent_run` and
`get_gemini_pricing`.

## License

MIT — see [`LICENSE`](LICENSE). The rates themselves are Google's published list
prices; the billing model, formulas and computed totals are Craftstead's.
