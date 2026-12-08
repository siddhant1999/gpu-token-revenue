# Data dictionary

Field definitions for the data files behind the [GPU token revenue calculator](https://siddhant1999.github.io/gpu-token-revenue/). Where the data comes from: [sources](https://siddhant1999.github.io/gpu-token-revenue/research.html#sources), also as [sources.json](sources.json).

Snapshot: token prices 2026-12-08T10:03Z, traffic for the UTC day up to 2026-12-08T10:03Z, benchmarks 2025-10-29 to 2026-12-08, GPU rental prices 2026-12-08. Prices are US dollars. Token prices are per million tokens. GPU prices are per GPU-hour.

## models.json

An array with one object per open-weight model, busiest first. Source: OpenRouter (openrouter.ai), as of 8 December 2026; sizes from Hugging Face or as marked.

| Field | Meaning |
|---|---|
| `id` | OpenRouter model id, `author/slug`. Page: `https://openrouter.ai/{id}` |
| `name`, `author` | Display name; the part of the id before the slash |
| `hf` | Hugging Face repository OpenRouter links to |
| `nohf` | true when the Hugging Face record could not be read (gated or not published). Such models are shown and left out of the plan |
| `total`, `active` | Parameters in billions: all, and those used per token (equal for dense models) |
| `psrc` | Where the size comes from: `hf-dense` = Hugging Face safetensors parameter count (dense model: every parameter is active); `manual` = entered by hand from the model card or, where no card states it, from press reports; `name` = parsed from the Hugging Face repository name (for example 480B-A35B); `desc` = parsed from the model description OpenRouter publishes; `config` = estimated from the layer and expert sizes in the Hugging Face config.json; `name-dense` = parsed from the model name and treated as dense |
| `dense` | true when active is at least 98% of total |
| `E` | Parameters in billions used for memory sizing: the larger of `total` and the Hugging Face count |
| `nat` | Size of the published weights in GB, from parameter counts by data type |
| `ctx`, `created` | Context length in tokens; Unix time the model was listed |
| `vol` | Tokens per day across all endpoints, scaled from the UTC day so far, including endpoints outside the paid price list |
| `wIn`, `wOut`, `wHit` | Traffic-weighted effective input price, output price and cache-hit rate, as OpenRouter reports them for the model |
| `spd` | Median speed in tokens per second per request, weighted by traffic across endpoints |
| `sref` | Median speed across healthy standard-tier endpoints, unweighted: the reference speed in the share model |
| `bench` | InferenceX model keys used for this model, in order of preference |
| `proxy` | true when the benchmark is of a same-architecture checkpoint, not this model |
| `eps` | Array of provider endpoints, below |

Each entry of `eps`:

| Field | Meaning |
|---|---|
| `p`, `n`, `tag` | Provider slug, provider name, endpoint tag (slug plus variant, for example `deepinfra/turbo`) |
| `tier` | Service tier: `std`, `priority` or `flex` |
| `q` | Quantization as listed (`fp4`, `fp8`, `bf16`, …, or `unknown`) |
| `i`, `o`, `c` | List price per million tokens: input, output, cached input (null when no cache price) |
| `st` | Status from the API: 0 is healthy, negative is degraded or down |
| `up` | Uptime over the last day, percent |
| `tok` | Tokens per day served by this endpoint, scaled from the UTC day so far |
| `ei`, `eo`, `hit` | Effective input and output price actually paid, and cache-hit rate, where the endpoint had traffic |
| `spd`, `lat` | Median throughput in tokens per second and median latency in seconds over the last 30 minutes |
| `w` | Routing weight in the share model (healthy standard-tier endpoints only). Recompute as exp(bp·ln(P) + bs·ln(spd/sref) + ba·[author-run] + bd·min(10, 100 − up) + fe[p]) with the constants in meta.json share, where P = (1 − f)·ei + f·eo, f = 1/(9 + 130·wHit³), using list prices at the cache-hit rate where ei or eo is missing |
| `ext` | 1 for a price taken from the provider's own price list, not from OpenRouter (no traffic data) |

## bench.json

An array of groups of benchmark operating points. Source: SemiAnalysis InferenceX.

| Field | Meaning |
|---|---|
| `k` | InferenceX model key (labels in meta.json `benchLabel`) |
| `c` | GPU: `h100`, `h200`, `b200`, `gb200`, `b300`, `gb300` |
| `w` | Traffic shape: `a` agentic coding traces, `c` chat with 8k tokens in and 1k out |
| `d`, `n` | Date of the latest run in the group; number of runs before pruning |
| `pts` | Kept points, each `[speed per user in tokens/s, input tokens/s per GPU, output tokens/s per GPU, cache-hit rate, GPUs per replica, precision bits (4, 8 or 16), median time to first token in s, concurrent sessions, engine index into meta.json fw]` |

## quotes.json

GPU rental prices. `rows` is an array with one published offer per entry; `terms` lists the contract buckets; `pages` gives the SAVRN page per GPU; `counts` and `defaults` are summaries.

| Field | Meaning |
|---|---|
| `c` | GPU key, as above |
| `p`, `o` | Provider and offer name |
| `k` | Kind of seller: `neo` GPU cloud, `hyp` hyperscaler, `mkt` peer-to-peer marketplace, `brk` broker, `deal` a contract disclosed in a filing |
| `t` | Contract bucket: `spot`, `od` on demand, `mo` weeks to 6 months, `1y`, `2y`, `3y`, `5y` (4 to 5 years), `res` reserved with no published length, `q` on request |
| `tl`, `m` | Contract as published; commitment in months |
| `u`, `u2` | US dollars per GPU-hour; upper end where a range is published. null when sold on request |
| `pub` | The price as published, before dividing by GPU count |
| `cond`, `av` | Conditions; availability as last reported |
| `min`, `lot`, `mq`, `sizes` | Smallest order in GPUs; block size where sold in blocks; 1 when the size was not stated; other sizes at the same price |
| `d` | Date last seen (ISO; month only where that is all the source gives) |
| `url` | The page the row was read from |
| `via` | How it was read: `feed` provider feed, `check` provider page read a second time, `page` provider page, `savrn` SAVRN table, `tracker` another tracker |
| `f` | Flags: `stale` not seen lately, `gone` no longer on the page, `chg` tracker saw a different price, `sup` superseded by a newer read, `est` an estimate, `inf` managed inference, `pcie` PCIe card, `floor` a "from" price, `out` sold out, `unv` unverified, `trk` reported only by another tracker, `old` read from an old page copy, `disc` list price times a published term discount, `trkdisc` a tracker's own discount arithmetic, `sv` serverless, `ff` form factor not confirmed |
| `use`, `why` | 1 when the row feeds the typical price; otherwise the reason it does not |

## meta.json

| Field | Meaning |
|---|---|
| `generated`, `pricesAt`, `trafficAt` | When the files were built, when prices were read, when traffic was read (UTC) |
| `dayFrac` | Fraction of the UTC day elapsed at `trafficAt`; token counts were divided by it |
| `benchOldest`, `benchLatest` | Date range of the benchmark runs kept |
| `chips` | GPUs: key, name, memory per GPU in GB (`vram`), whether it is an NVL72 rack, default order size, typical published on-demand price |
| `est` | Scaling law per traffic shape (`a`, `c`): output tokens/s per GPU = inter[gpu] × active^slope × E^tslope; `ratio` input per output token; `hit` cache-hit rate; `sigma` typical error factor; `n`, `models` points and models fitted |
| `fp8Factor` | Throughput at FP8 relative to FP4, median of measured pairs |
| `ttftMax` | Runs with a slower median time to first token are dropped |
| `headroom` | Default share of GPU memory kept free |
| `share` | Share model: `bp` price, `bs` speed, `ba` author-run, `bd` downtime coefficients; `fe` provider effects and `fe0` their median; `k` standing multipliers (`lo`, `mid`, `hi`); `smin`, `smax` the speed range credited; `lam` ridge penalty; `models`, `endpoints` fitted; `tested`, `err`, `errFlat3`, `errEqual` the out-of-sample test (median error factor, share within ×2 and ×3); `ci` 90% intervals; `authorCloud` author-to-provider pairings |
| `counts`, `quotes` | Row counts |
| `fw`, `benchLabel` | Engine names and benchmark labels |

## sources.json

One entry per source: `id`, `name`, `publisher`, `url`, `what`, `method`, `retrieved`, `used_in`, `terms`, and `hosts` or `pages` where there are several.

