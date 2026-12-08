# GPU token revenue calculator

A one-page calculator for anyone thinking about renting NVIDIA GPUs and selling open-model inference by the token.

**Live page: https://siddhant1999.github.io/gpu-token-revenue/**

Pick a GPU (B300, GB300 NVL72, B200, GB200 NVL72, H200 or H100), a GPU count and what a GPU-hour costs you. The page then:

- sizes every open-weight model served on OpenRouter against that hardware and shows which ones fit;
- prices each model at provider rates and ranks them by what they would earn, as a single model or as the best mix across the GPUs;
- estimates the share of each model's traffic you would win from your price and speed, with cautious, typical and strong settings;
- lists published GPU rental prices by contract length (spot, on demand, 1, 2, 3 and 4 to 5 years), sized to the order, and reruns the answer at each;
- estimates what each inference provider on OpenRouter serves and earns, as a benchmark.

## Sources, method and research

Everything is a snapshot taken on 8 December 2026. The page fetches nothing live.

- [Sources, method and research notes](https://siddhant1999.github.io/gpu-token-revenue/research.html): where every number comes from, how the share of traffic is estimated and how well that estimate predicts, results, findings and limits. The same text as Markdown: [llms-full.txt](https://siddhant1999.github.io/gpu-token-revenue/llms-full.txt).
- [Every rental price with its source](https://siddhant1999.github.io/gpu-token-revenue/rental-prices.html) and [every model](https://siddhant1999.github.io/gpu-token-revenue/models.html), as plain HTML tables.
- [Data dictionary](data/README.md) and [source list](data/sources.json).
- [llms.txt](https://siddhant1999.github.io/gpu-token-revenue/llms.txt) for AI agents.

## Data

| File | What it holds | Source |
|---|---|---|
| `data/models.json` | Open-weight models with per-provider list prices, token traffic, cache-hit rates, speed, uptime and routing weights | Source: OpenRouter (openrouter.ai), as of 8 December 2026; model sizes from Hugging Face |
| `data/bench.json` | Throughput benchmark points per model and GPU | InferenceX by SemiAnalysis (inferencex.semianalysis.com), open source under Apache 2.0 |
| `data/quotes.json` | Published GPU rental prices, one row per offer, each with a link to where it is published | SAVRN AI index price tables (savrn.com), © SAVRN, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); provider pricing pages and price APIs; Impossible Cloud's public offers feed; broker rates from gpurentals.ai and ferried.ai |
| `data/meta.json` | Snapshot times, GPU definitions, the fitted scaling law and the fitted share model | Derived |

Changes made to the SAVRN rows: they were merged with direct reads of provider pages, normalised to US dollars per GPU-hour, tagged by contract length and order size, and filtered (stale, superseded and estimated rows are kept but left out of the summary, each with its reason).

OpenRouter's per-provider traffic, realized prices and speeds were read by script from its public model pages. They are not part of the datasets OpenRouter publishes under CC BY 4.0, and its terms of service restrict copying site content with scripts; read them before reusing `data/models.json`.

## Read this before relying on a number

- Revenue is what the GPUs would earn at one day's token prices and traffic. Token prices on popular open models have fallen quickly.
- The share of traffic a new provider wins is the least certain input. The estimate is within a factor of two about 45% of the time when tested on real providers; the page shows the range from a cautious to a strong share.
- Provider earnings are estimates from one day of token counts and realized prices, good to roughly ±40%.
- Throughput comes from benchmarks where they exist and from a fitted scaling law elsewhere; the page says which for every model.
- Rental prices are published prices only. Most capacity for a year or longer is sold by quote.
- The code, data collection, fitted models and notes were produced by Claude, an AI model made by Anthropic, for the owner of this repository. The numbers have not been independently audited.
- This is not financial advice, and the project is not affiliated with OpenRouter, SemiAnalysis, SAVRN, NVIDIA or any provider listed.
