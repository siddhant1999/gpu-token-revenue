# GPU token revenue calculator

A one-page calculator for anyone thinking about renting NVIDIA GPUs and selling open-model inference by the token.

**Live page: https://siddhant1999.github.io/gpu-token-revenue/**

Pick a GPU (B300, GB300 NVL72, B200, GB200 NVL72, H200 or H100), a GPU count and what a GPU-hour costs you. The page then:

- sizes every open-weight model served on OpenRouter against that hardware and shows which ones fit;
- prices each model at today's provider rates and ranks them by what they would earn, as a single model or as the best mix across the GPUs;
- lists published GPU rental prices by contract length (spot, on demand, 1, 2, 3 and 4 to 5 years), sized to the order, and reruns the answer at each;
- estimates what each inference provider on OpenRouter serves and earns, as a benchmark.

## Data

Everything is a snapshot taken on 8 December 2026. The page fetches nothing live; it reads the four files in `data/`.

| File | What it holds | Source |
|---|---|---|
| `data/models.json` | Open-weight models with per-provider list prices, token traffic, cache-hit rates and speed | Source: OpenRouter (openrouter.ai), as of 8 December 2026 |
| `data/bench.json` | Throughput benchmark points per model and GPU | InferenceX by SemiAnalysis (inferencex.semianalysis.com) |
| `data/quotes.json` | Published GPU rental prices, one row per offer, each with a link to where it is published | SAVRN AI index price tables (savrn.com), © SAVRN, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); provider pricing pages and price APIs; Impossible Cloud's public offers feed; broker rates from gpurentals.ai and ferried.ai |
| `data/meta.json` | Snapshot dates, GPU definitions and fitted constants | Derived |

Changes made to the SAVRN rows: they were merged with direct reads of provider pages, normalised to US dollars per GPU-hour, tagged by contract length and order size, and filtered (stale, superseded and estimated rows are kept but left out of the summary, each with its reason).

## Read this before relying on a number

- Revenue is what the GPUs would earn at today's token prices and traffic. Token prices on popular open models have fallen quickly.
- Provider earnings are estimates from one day of token counts and list prices, good to roughly ±40%.
- Throughput comes from benchmarks where they exist and from a fitted scaling law elsewhere; the page says which for every model.
- Rental prices are published prices only. Most capacity for a year or longer is sold by quote.
- This is not financial advice, and the project is not affiliated with OpenRouter, SemiAnalysis, SAVRN or any provider listed.
