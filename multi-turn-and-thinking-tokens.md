# Multi-Turn Context Growth and Thinking-Token Billing

The exact cost model behind [Gemini Cost Simulator](https://geminicost.craftstead.app/),
written out so the numbers can be recomputed without the app. Rates are the ones
verified 2026-11-28 (see [`pricing-2026-12-01.md`](pricing-2026-12-01.md)).

## 1. What one turn is

An agent run is a chain of independent API calls. Each call re-sends the whole
conversation so far, so the entire history is billed as **input** on every turn.

| Symbol | Meaning |
| --- | --- |
| `N` | number of turns |
| `C0` | initial context tokens (system prompt + first user message) |
| `G` | net new history added **after** a completed turn (assistant output kept, tool results retained) |
| `U` | new user/tool content for the **current** turn |
| `O` | visible output tokens per turn |
| `r` | thinking ratio: `off 0`, `low 0.5`, `medium 1.5`, `high 3` |
| `T` | thinking tokens per turn, `round(O · r)` |
| `Pin`, `Pout` | USD per 1,000,000 input / output tokens |

Because `G` is history that only exists after turn 1 completes, it first applies
to turn 2. That is why turn `t` bills `C0 + (t-1)·G`, not `C0 + t·G`. Getting this
off by one turn is the most common way a hand-built estimate drifts from the real
bill.

Per turn:

```
context_t  = C0 + (t - 1) · G
input_t    = context_t + U
cost_t     = (input_t / 1e6) · Pin + ((O + T) / 1e6) · Pout
```

## 2. Closed form: the run is quadratic in turn count

Summing `context_t` over `t = 1 … N` is an arithmetic series:

```
Σ context_t = N·C0 + G · N(N-1)/2
Σ input_t   = N·C0 + G · N(N-1)/2 + N·U
Σ cost      = (Pin/1e6)·[N·C0 + G·N(N-1)/2 + N·U] + N·(Pout/1e6)·(O + T)
```

The `G · N(N-1)/2` term is the entire story. As `N` grows, the quadratic term
`(G/2)·N²` dominates and the linear terms become noise:

```
N·G·(N-1)/2  ≈  (G/2)·N²        for large N
```

Doubling the number of turns roughly **quadruples** the input half of the bill.
For the 50-turn research configuration below, going from 50 to 100 turns moves
input tokens from 4,735,000 to 16,970,000 — 3.58×, converging on 4× as `N` grows.

## 3. Naive estimate and the multiplier

The naive estimate is `N × cost_1` — the first turn's bill multiplied by the
number of turns. It is what you get if you assume every turn re-sends what turn 1
re-sent, which is what a single-request price calculation implicitly does.

```
naive    = N · cost_1
cost_1   = (Pin/1e6)(C0 + U) + (Pout/1e6)(O + T)
```

Ratio of the real total to the naive estimate, after cancelling `N`:

```
total/naive = 1 + G·(N-1) / ( 2 · [ C0 + U + (Pout/Pin)·(O + T) ] )
```

Read the denominator as "the size of one naive turn, measured in input-token
equivalents", and the numerator as "the extra context the last turn carries".
Nothing in the ratio depends on the absolute price level — only on the
`Pout/Pin` ratio. That is why the multiplier is identical before and after the
2026-12-01 change (Carbon goes from 2/10 to 4/20; the ratio stays 5).

Worked check for the 50-turn research run: `G·(N-1) = 3000·49 = 147,000`;
denominator `2·[20000 + 1200 + 5·(1200+3600)] = 2·[21200 + 24000] = 90,400`;
ratio `1 + 147000/90400 = 2.626` — the endpoint returns `2.626`.

The multiplier is a property of the workload, not of the vendor:

| Run | `G` | `N` | `Pout/Pin` | Real ÷ naive |
| --- | --- | --- | --- | --- |
| 6-turn chat | 700 | 6 | 5 (Hydrogen) | 1.24× |
| 20-turn coding | 1,800 | 20 | 5 (Hydrogen) | 1.75× |
| 50-turn research | 3,000 | 50 | 5 (Carbon) | 2.63× |
| 100-turn coding | 1,800 | 100 | 5 (Hydrogen) | 4.89× |
| 100-turn research | 3,000 | 100 | 5 (Carbon) | 4.29× |

## 4. Thinking tokens

Thinking tokens are billed at the **output** price, on top of the visible answer
tokens. The simulator models them as a multiple of visible output:

| Level | Ratio `r` | Thinking tokens per 1,200-token answer |
| --- | --- | --- |
| `off` | 0× | 0 |
| `low` | 0.5× | 600 |
| `medium` | 1.5× | 1,800 |
| `high` | 3× | 3,600 |

**These multipliers are planning heuristics, not measured per-model factors.**
They exist so a run can be budgeted before it is executed; they are not a claim
about how many reasoning tokens any specific Gemini 4 model emits for a given
prompt. Treat the level as a knob you tune against your own telemetry, not as a
vendor-published conversion.

The amplification is quiet because thinking tokens never appear in the visible
answer. On the 50-turn research run at `$2.00 / $10.00`:

| Thinking level | Thinking tokens | Thinking cost | Run total | Thinking share of total |
| --- | --- | --- | --- | --- |
| `off` | 0 | $0.00 | $10.07 | 0% |
| `low` | 30,000 | $0.30 | $10.37 | 2.9% |
| `medium` | 90,000 | $0.90 | $10.97 | 8.2% |
| `high` | 180,000 | $1.80 | $11.87 | 15.2% |

At `high`, thinking is 3.6% of all billed tokens (180,000 of 4,975,000) but 15.2%
of the money, because it is priced at 5× the input rate. After 2026-12-01 that
share is unchanged while the absolute number doubles: $3.60 of $23.74.

## 5. Worked examples: 5 / 20 / 50 / 100 turns

Scenario fixed at `C0 = 20000`, `G = 3000`, `U = 1200`, `O = 1200`, thinking
`high` (3,600 tokens/turn), i.e. the simulator's deep-research preset with the turn
count varied. Output + thinking is constant per turn: 4,800 tokens → `$0.048`
before the change, `$0.096` after.

| Turns | Input tokens billed | Input cost (pre) | Output+thinking cost (pre) | **Total (pre)** | Naive (pre) | Real ÷ naive |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | 136,000 | $0.2720 | $0.2400 | **$0.5120** | $0.4520 | 1.13× |
| 20 | 994,000 | $1.9880 | $0.9600 | **$2.9480** | $1.8080 | 1.63× |
| 50 | 4,735,000 | $9.4700 | $2.4000 | **$11.8700** | $4.5200 | 2.63× |
| 100 | 16,970,000 | $33.9400 | $4.8000 | **$38.7400** | $9.0400 | 4.29× |

Same four runs at the 2026-12-01 Carbon rates (`$4.00 / $20.00`) — note that every
column except the ratio exactly doubles:

| Turns | Input tokens billed | Input cost (post) | Output+thinking cost (post) | **Total (post)** | Naive (post) | Real ÷ naive |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | 136,000 | $0.5440 | $0.4800 | **$1.0240** | $0.9040 | 1.13× |
| 20 | 994,000 | $3.9760 | $1.9200 | **$5.8960** | $3.6160 | 1.63× |
| 50 | 4,735,000 | $18.9400 | $4.8000 | **$23.7400** | $9.0400 | 2.63× |
| 100 | 16,970,000 | $67.8800 | $9.6000 | **$77.4800** | $18.0800 | 4.29× |

Recompute any cell by hand from §2, or by summing `N·C0 + G·N(N-1)/2 + N·U`:

- `N=20`: `20·20000 + 3000·20·19/2 + 20·1200 = 400,000 + 570,000 + 24,000 = 994,000`
- `N=50`: `1,000,000 + 3,675,000 + 60,000 = 4,735,000`
- `N=100`: `2,000,000 + 14,850,000 + 120,000 = 16,970,000`

## 6. Where the money actually sits inside one run

50-turn research run at `$2.00 / $10.00`:

| Turn | Context re-sent | Input billed | Turn cost | Cumulative |
| --- | --- | --- | --- | --- |
| 1 | 20,000 | 21,200 | $0.0904 | $0.09 |
| 10 | 47,000 | 48,200 | $0.1444 | $1.17 |
| 25 | 92,000 | 93,200 | $0.2344 | $4.06 |
| 50 | 167,000 | 168,200 | $0.3844 | $11.87 |

The last turn bills 4.25× the first. The context window is 1,048,576 tokens, and
this configuration's billed input crosses it at turn 344
(`20000 + 343·3000 + 1200 = 1,050,200`) — the simulator raises a warning from that
turn onward but keeps simulating what was asked for.

## 7. Reproducing it against the live endpoint

`https://geminicost.craftstead.app/mcp` is a read-only, keyless MCP endpoint
(Streamable HTTP, JSON-RPC POST) running the same engine as the web app.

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
        "turns": 100,
        "initialContextTokens": 20000,
        "contextGrowthPerTurn": 3000,
        "userToolInputTokensPerTurn": 1200,
        "outputTokensPerTurn": 1200,
        "date": "2026-12-01"
      }
    }
  }'
```

Returns `simulatedTotalUsd: 77.48`, `naiveEstimateUsd: 18.08`,
`naiveMultiplier: 4.285`, `inputTokens: 16970000`, `outputTokens: 120000`,
`thinkingTokens: 360000`.

Two tools are exposed:

| Tool | Purpose |
| --- | --- |
| `estimate_agent_run` | Full turn-by-turn simulation for one model and one date, plus an `afterIncrease` block that re-prices the same run at the next recorded segment. |
| `get_gemini_pricing` | The rate segment in force for one model on one date. |

A second content block on every successful call carries the source line so a model
quoting the result also quotes the site. Client configuration for Claude Desktop,
Claude Code, Cursor and VS Code is on
<https://geminicost.craftstead.app/mcp-server/>; the standalone server repository is
<https://github.com/gowinder/geminicost-mcp>.
