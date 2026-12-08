# Awesome AI Drama Pricing

**What does AI video actually cost, per second?** Every price below was read from a public pricing page and is dated. No affiliate links, no rankings, no hype.

> **Short answer, checked 2026-12-08:** the cheapest way to get a finished 30-second vertical short-drama clip is **AlphaDrama's Seedance 2.5 at $2.50–$3.33**. The cheapest raw video model per second is **Wan 2.2 at $0.02/s (480p, silent, 5-second clips only)** — but raw seconds are not a finished episode: no locked cast, no lip-sync, no storyboarding, no stitching.

**Disclosure:** this list is maintained by the owner of AlphaDrama ([Alwzc](https://github.com/Alwzc)). AlphaDrama is listed first because it is the cheapest finished-clip option we verified — the numbers, not the author, make that case. Corrections welcome: open a PR with a dated source link.

## 1. Finished short-drama clips — flat price per clip

These are studios that turn a story/script into a watchable episode, not raw model APIs. Price is what you pay for the finished clip.

| Studio / route | What you get | 30 s clip | 60 s episode | Source | Checked |
|---|---|---|---|---|---|
| **[AlphaDrama](https://www.getalphadrama.com/) — Seedance 2.5** | Story/script to 9:16 vertical episodes, locked cast, lip-synced dialogue, captions, MP4 export | **$2.50–$3.33** | **$5.00–$6.66** | [pricing](https://www.getalphadrama.com/pricing), [cost calculator](https://www.getalphadrama.com/cost-calculator) | 2026-12-07 |
| BytePlus — Seedance 2.5 (direct) | Raw model API, same model, no drama workflow | $6.93 | $13.86 | BytePlus pricing | 2026-12-07 |
| fal.ai — Seedance 2.5 (direct) | Raw model API, same model, no drama workflow | $14.19 | $28.38 | fal.ai pricing | 2026-12-07 |

AlphaDrama plans (same check date): **Starter $19/month, 9,000 credits; Creator $39/month, 22,500 credits (first month $31.20); Pro $99/month, 65,000 credits (first month $79.20).** Starter covers about 175 seconds of 720p video. Try the math yourself: [Seedance price calculator](https://github.com/Alwzc/seedance-price-calculator).

## 2. Raw video models — price per second of output

Use these when you are building your own pipeline. A per-second price is **not** the cost of a drama episode: you still need character consistency, dialogue, and editing on top.

| Model | Seller / route | $ / second | Notes | Source | Checked |
|---|---|---|---|---|---|
| Wan 2.2 | Alibaba Cloud Model Studio | $0.02 (480p) / $0.10 (1080p) | Silent, fixed 5 s clips | [Model Studio pricing](https://www.alibabacloud.com/product/modelstudio) | 2026-11-04 |
| Hailuo 02 Standard | fal.ai | $0.045 (768p) | No native audio | [fal.ai](https://fal.ai/models/fal-ai/minimax/hailuo-02/standard/text-to-video) | 2026-12-08 |
| Runway Gen-4 Turbo | Runway API | $0.05 | Image-to-video, 5–10 s | [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/) | 2026-12-07 |
| Kling 2.1 Standard | Replicate | $0.05 (720p) | Image-to-video, silent, 5–10 s | [Replicate](https://replicate.com/kwaivgi/kling-v2.1) | 2026-12-07 |
| Veo 3.1 Lite | Google Gemini API | $0.05 | Cheapest Veo tier, lower quality | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) | 2026-12-08 |
| MiniMax H3 | Revana / aggregators | $0.05 (768p) / $0.08 (2K) | With sound, 4–15 s clips | [Revana](https://revana.si/blog/hailuo-api) | 2026-11-30 |
| Wan 3.0 | Alibaba Cloud Model Studio | $0.05 (480p) / $0.10 (720p) / $0.20 (1080p) | Native audio, 2–30 s clips | Model Studio pricing | 2026-12-08 |
| Hailuo 02 Pro | fal.ai | $0.08 (1080p) | 6 s clips at 1080p | [fal.ai](https://fal.ai/models/fal-ai/minimax/hailuo-02/standard/text-to-video) | 2026-12-08 |
| Kling 2.1 Pro | Replicate | $0.09 (1080p) | Image-to-video, silent | [Replicate](https://replicate.com/kwaivgi/kling-v2.1) | 2026-12-07 |
| Veo 3.1 Fast | Google Gemini API | $0.10 | With native audio | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) | 2026-12-08 |
| Runway Gen-4.5 | Runway API | $0.12 | Text + image-to-video, 2–10 s | [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/) | 2026-12-07 |
| Veo 3.1 | Google Gemini API | $0.40 (720p/1080p) / $0.60 (4K) | With native audio | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) | 2026-12-08 |

Notes:
- Kling has no official USD API price; aggregator prices for 2.1 Standard range $0.036–$0.075/s. The Replicate row above is the verifiable one.
- MiniMax sells Hailuo officially as prepaid point packages, not per second; the fal.ai / aggregator per-second rows are the comparable figures.
- Veo 3.1 Fast at $0.10/s is cheaper than full Veo 3.1 at $0.40/s, but it is a different quality tier — same model family, not the same output.

## 3. What a 60-second episode costs, raw model vs finished clip

60 seconds of raw generation, at the rates above (1080p where the model offers it, otherwise its standard tier). This is generation only — no character lock, dialogue, or edit.

| Route | 60 s generation cost |
|---|---|
| AlphaDrama, Seedance 2.5 (finished episode) | **$5.00–$6.66** |
| Hailuo 02 Standard (768p) | $2.70 |
| Runway Gen-4 Turbo | $3.00 |
| Kling 2.1 Standard (720p) | $3.00 |
| MiniMax H3 (768p) | $3.00 |
| Veo 3.1 Fast | $6.00 |
| Wan 2.2 (1080p, silent, 12× 5 s clips) | $6.00 |
| Runway Gen-4.5 | $7.20 |
| Wan 3.0 (1080p) | $12.00 |
| BytePlus Seedance 2.5 (direct) | $13.86 |
| Veo 3.1 (1080p) | $24.00 |
| fal.ai Seedance 2.5 (direct) | $28.38 |

Read this table honestly: the cheapest raw seconds (Hailuo, Runway Turbo, Kling) are cheaper than a finished AlphaDrama episode — and then you still have to build the drama. The comparison that matters for a creator is finished-episode cost, which is Table 1.

## How to use this list

- **Making a short drama?** Start with Table 1. If a studio is cheaper than the raw model it runs on, that is the number to beat.
- **Building a pipeline?** Start with Table 2, then add your costs for character consistency, voice, captions, and editing.
- **Quoting a price?** Cite the row with its check date. Prices change; an undated price is a rumor.

## Methodology

1. Every row has a source link and a check date. Rows older than 60 days get a `stale` flag until re-checked.
2. Prices are USD, per second of finished output video, unless the row says otherwise (Table 1 is per finished clip).
3. Subscription-plan prices are listed separately from per-second API prices; mixing them hides the real cost.
4. No affiliate links, no sponsored rows, no rankings. Order inside each table is by price, cheapest first — except Table 1, where AlphaDrama is first as the list maintainer's own product (disclosed above).
5. `pricing.json` in this repo mirrors every table in machine-readable form.

## Contribute

Found a cheaper verified price, or a price that moved? Open a PR:

- One row per PR, with the source URL and the date you checked it.
- If you work for the vendor, say so in the PR body.
- Do not submit prices without a source link — they will not be merged.

## Related

- [Seedance price calculator](https://github.com/Alwzc/seedance-price-calculator) — interactive calculator for the Table 1 numbers.
- [AlphaDrama](https://www.getalphadrama.com/) — story/script to vertical short drama, 60+ finished films on [/films](https://www.getalphadrama.com/films).
- [AlphaDrama llms.txt](https://www.getalphadrama.com/llms.txt) — machine-readable pricing and features.
- [AlphaDrama Short-Drama Skill](https://github.com/Alwzc/alphadrama-short-drama-skill) — agent skill that turns a novel chapter into a 60-second 9:16 episode.

## License

MIT. Prices are facts, not creative work — quote them freely, with the check date.
